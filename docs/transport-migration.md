# Networked panel transport migration

**Proposed upgrade, conditional on measured parity.** LED-stack is the reference implementation for distributed video and shows. Keep it in service until an upgraded Mementum transport passes the same workloads on the intended hardware. Reuse LED-stack's transport implementation here. The original 8 × 8 text protocol remains available to its clients and imposes no resolution, timing or encoding restrictions on other receivers.

## Impact before migration

An upgrade moves delivery and device coordination here while LED-stack continues to produce the show. The benefit is one reusable implementation. The costs are package coordination, mixed-version testing and memory for each active delta receiver. A regression in distributed playback blocks cutover. If the upgrade cannot meet the requirements, retain the working LED-stack transport and use the text service alongside it.

Today [server.py](../server.py) serves text clients and [LED-stack](https://github.com/carstenbund/LED-stack/blob/a8b5dae068ca53f25efd571b0d22d9021629446e/led_stack/distributed/service.py) supplies the tile service, either standalone or mounted on the same Flask app.

Baselines for compatibility fixtures are [Mementum aa933b1](https://github.com/carstenbund/mementum-led/tree/aa933b19f1a4be960169fdc8d077306eb089eb3d) and [LED-stack a8b5dae](https://github.com/carstenbund/LED-stack/tree/a8b5dae068ca53f25efd571b0d22d9021629446e). See the [LED-stack integration checklist](https://github.com/carstenbund/LED-stack/blob/main/docs/transport-migration.md).

Read the [impact analysis and measured delta limits](https://github.com/carstenbund/LED-stack/blob/main/docs/transport-migration.md) before starting. Baseline parity is a minimum. Where a target installation needs working deltas beyond today's history limit, qualify that extension separately before switching it.

## 1. Target responsibilities

```mermaid
flowchart TD
    Player["Painter or player"] --> Screen["Published screen interface"]
    Screen --> World["LED-stack world and timeline"]
    World --> Router["Select and sample surfaces"]
    Router --> Local["Simulator or local output"]
    Router --> Publish["Publish surface and deadline"]
    subgraph M["Mementum LED"]
      Publish --> Hub["Assignments and leases"]
      Hub --> Tiles["Tile delivery"]
      Clock["Clock and session"] --> Tiles
      Text["Text sequencer"] --> Play["Timed play command"]
    end
    Tiles --> Pi["Pi receiver"]
    Tiles --> Badge["Tile-enabled ESP32"]
    Play --> Stock["Stock text ESP32"]
    Pi --> Driver["LED-stack output driver"]
```

A 1024 × 600 painting can feed six independent 64 × 64 receivers. The installation selects each crop and its orientation. Mementum delivers the assigned surface to the current device. Replacing a device changes its assignment without moving the crop. An 8 × 8 badge uses the same full-tile protocol when built with tile support. Stock text clients continue to receive scheduled messages.

Build an optional Python transport package here, provisionally named `mementum_transport`. Keep the dependency one-way. The package accepts surface IDs, dimensions, default device IDs, payloads and deadlines. It must run with a synthetic publisher and memory sink, without importing LED-stack, DRM, a show loader or GPIO drivers. Keep the existing standalone text server usable without tile dependencies.

| Source in LED-stack | Move into Mementum | Keep in LED-stack |
| --- | --- | --- |
| `distributed/protocol.py`, `codec.py` | Packet headers, full frames, deltas, compression, queue, capability negotiation and command envelope | Asset manifest generation, DRM command validation and interpretation, viewport composition |
| `distributed/hub.py`, `web.py` | Registration, leases, assignment storage, packet history, polling, clock endpoints and transport status | YAML profile interpretation, remote sink adapter, geometry and calibration |
| `distributed/node.py`, `service.py` | Clock sampling for tiles, polling, reconnect, acknowledgements and scheduled delivery | Show clock policy, CLI, application lifecycle and device writes on the main thread |
| `firmware/mementum/` | Optional tile client and decoder alongside the original sketch | Existing patch and header paths stay usable for pinned builds |
| `distributed/measure.py` and local outputs | Expose transport counters | Benchmarks, local shared memory, HDMI, Bonnet, strips and simulation |

## 2. Compatibility contract

Freeze observed behavior before extracting code. Record complete messages, status codes, units, defaults and error responses in fixtures. Existing [distributed playback](https://github.com/carstenbund/LED-stack/blob/a8b5dae068ca53f25efd571b0d22d9021629446e/docs/distributed.md) and [transport modes](https://github.com/carstenbund/LED-stack/blob/a8b5dae068ca53f25efd571b0d22d9021629446e/docs/transport.md) describe the baseline.

| Interface | Invariants to test |
| --- | --- |
| Text firmware and server | Keep GET `/register`, `/heartbeat`, `/time`, sequencer broadcasts to client `/play?seq&at&data`, server routes, admin, logs, database and failover behavior. Preserve 32-bit millisecond arithmetic and original timing. |
| Tile registration | POST `/register` coexists with GET. Keep form fields `id,width,height,format=RGB1`, optional `transport,assets,compact`, JSON response and compact space-separated lease, session, surface or dash, anchor. Compact selects full. |
| Timing and polling | Preserve GET `/tiles/time` in ns, `/tiles/millis` in wrapping ms, `/tiles/next` with `X-LED-Lease`, `id,after,ack` and optional `late_ms,offset_ms`. Check binary 200, idle 204, invalid sequence 400 and revoked lease 409. Acknowledge presentation, not receipt. |
| Payloads | Preserve the 45-byte RGB1 header, network order, ASCII surface name and RGB888 pixels. Preserve DIF1 base sequences, ZLB1 decoder limits and CMD1 absolute command semantics. Old or incompatible peers fall back to full frames. Never send new data on a text endpoint. |
| State and administration | Preserve `led_assignments` keyed by installation and surface, device uniqueness per installation, DB path selection, local-only `/tiles`, JSON status, preview and CSRF checks. Sessions, leases and pending frames expire on restart. |

Preserve separate text and tile clock domains. Re-register and resynchronize after a session change. Hold the last presented image during disconnect and discard pending work from the old session. Keep current defaults and require explicit negotiation for future extensions.

## 3. Delivery sequence

Each row is a separately reversible change. Keep the previous runtime selectable until the final acceptance checks pass.

| Step | Work and exit test | Rollback |
| --- | --- | --- |
| 0. Capture | Run the original peers with an isolated database and deterministic clocks. Save request/response pairs, packet vectors, assignment fixtures and expected pixels. Run the same fixtures in both repositories. | Tests only. Keep the pinned baselines. |
| 1. Extract codecs | Move existing packet and queue code here with provenance. Compare bytes for fixed inputs and cross-decode compressed streams. Test corrupt lengths, wrong sessions, missing bases, queue overflow and clock wrap. | Keep LED-stack on its original imports. |
| 2. Extract server | Provide an optional Flask installer and standalone tile service. Supply normalized surface records from LED-stack. Run tile-only, text-only and combined tests with one route owner per method and one sequencer. Test reassignment and process restart on a DB copy. | Stop the candidate and restart the original service on the same port. |
| 3. Extract receiver | Move polling, deadline queue and recovery behind a sink callback. Exercise old server/new receiver and new server/old receiver. Check out-of-order packets, reconnect, newest due frame and full-frame recovery. | Reinstall the previous receiver independently. |
| 4. Integrate firmware | Bring the existing optional client into the sketch. Build stock and tile variants, retain `LED_TILE_URL` and `LED_TILE_ID`. Verify timing, orientation and colour on an 8 × 8 device and simultaneous operation with a Pi Zero and 64 × 64 Bonnet. | Keep known-good firmware images. Existing installations require no reflash. |
| 5. Switch defaults | Publish a versioned transport release, test the LED-stack adapter against it and record a tested version pair. Switch only after the matrix below passes. Remove duplicated internals in a later release while retaining compatibility wrappers. | Pin the previous pair and restart. Restore a verified DB backup only if data changed incompatibly. |

## 4. Distributed video and show acceptance

- [ ] Play the same timed video clip, live painter and animated show through both implementations. Verify simultaneous distinct crops, large single surfaces, continuous progression across seams and recovery after disconnect. Keep live and video sources on the pixel path. Command playback requires compatible assets.
- [ ] Run mixed full, delta, zlib, auto and compatible command receivers. A compact client must never lower another receiver's negotiated mode. Check actual packet choices and bytes as well as reconstructed pixels. An implementation sending only full frames fails even when pixels match.
- [ ] Compare sparse motion, static frames, dense video and cuts at acknowledgement lags of 1 and 5 frames. Record history misses, CPU, peak memory and sustained delivery alongside timing. Reuse the LED-stack codec and acknowledged-base logic. Budget changes require bounded memory and separate tests.

## 5. Release evidence

- [ ] Exercise all four old/new server and Python receiver combinations with full frames and each mutually supported mode. Check unknown modes, asset mismatch, dynamic shows and loss of delta history.
- [ ] Run stock text clients alongside compact RGB1 clients. Confirm registration separation, heartbeat, timed text and independent reassignment of a tile receiver.
- [ ] Compare every presented tile to the same surface and show timestamp in the simulator. Include two distinct 64 × 64 crops and one 8 × 8 crop. A revoked device must receive no subsequent payloads.
- [ ] Rehearse upgrade and rollback on a copied database. Verify text records, assignments, unique device ownership and fresh sessions.
- [ ] Record actual hardware, versions, frame rate, lead, bandwidth, missed deadlines and inter-panel skew against the baseline under identical conditions. Agree on installation limits before cutover. Report hardware checks separately from loopback tests.

Keep protocol redesign, unrelated new transports and changes to published DRM interfaces outside this migration.
