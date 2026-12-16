# The internet-addressable display

Concept · 16 December 2026 · [Distributed exhibition network in LED-stack](https://github.com/carstenbund/LED-stack/blob/main/docs/distributed-exhibition-network.md)

A host installs a display once. Artists can then create successive exhibitions for a geographically distributed collection of displays. Each controller receives the payload dedicated to its assigned part of the work. The display has a stable name even when its network address, controller or exhibition changes.

## I. Addressing a display

The proposed address is a logical display ID. The controller or a local gateway initiates an authenticated encrypted tunnel to a distribution service. The venue needs no public inbound listener. Through that tunnel the receiver can use the existing polling model. An artist addresses a surface through the show, without needing the venue's network details.

Example assignment, illustrative only. These are proposed records, not configuration accepted by either player.

| Record | Example | Lifetime |
|---|---|---|
| Display | AMS-01, 64 × 64 RGB, host limits and hours | Across exhibitions |
| Controller | Enrolled credential bound to AMS-01 | Until replacement or revocation |
| Assignment | Exhibition A, installation gallery-six, surface west → AMS-01 | Approved exhibition period |
| Session | Current lease, clock estimate and acknowledged frame | One connection or registration cycle |

A replacement controller gets a new credential. Revoke the old one and keep the display ID. Check dimensions and capabilities before activating the binding. A new exhibition can reuse the display with a different surface. Start a fresh delivery history at the changeover.

## II. Delivery and recovery

1. The host approves participation, schedule, brightness ceiling and offline behaviour. Resolve overlapping bookings before activation. Provide a local stop control.
2. Authenticate the controller and bind its permitted display ID to that identity. Authorize only the current assignment. Keep administration separate from receiver traffic, including through a tunnel.
3. LED-stack selects the show time and renders the assigned tile. The service delivers that tile with its presentation deadline. The remote node needs no original clip for pixel delivery. Current playlist nodes still need the playlist and segment definitions for device setup.
4. Track clock offset, round-trip time, last software presentation, missed deadlines and bytes per display. Size playout lead for the actual links. Report when a site's timing cannot meet the work's tolerance.
5. On outage, apply the agreed local policy, such as a short hold followed by blackout or an approved cached loop. On reconnect, recheck authorization, refresh timing and resume with a self-contained current frame. Skip obsolete frames. Never continue a previous exhibition beyond its authorization.

## III. What exists today

[LED-stack's distributed protocol](https://github.com/carstenbund/LED-stack/blob/main/docs/distributed.md) already documents SSH forwarding, registration, polling, leases, clock sampling and acknowledgements. Its hub persists installation assignments. Registration trusts a supplied ID. A lease does not establish identity. Keep the existing HTTP service private. A tunnel alone does not enforce per-display authorization.

Mementum's original ESP32 text swarm remains supported. A text-only client needs a compatible receiver or gateway for pixel work. Keep text cadence and 8 × 8 dimensions local to those clients. Preserve full, delta, zlib, auto and compatible command delivery. Live images and video playlists require pixel delivery. Negotiate per receiver and retain acknowledged bases within measured memory limits.

## IV. Trial before adoption

Use the same two-site score as the LED-stack rehearsal. Compare the reference hub and candidate on identical hardware and links.

| Trial | Evidence to collect |
|---|---|
| Sparse strokes and dense cuts | Reconstructed frames, payload bytes, full-frame fallbacks, missed deadlines and physical skew |
| Slow or disconnected site | Other sites continue, local fallback occurs, current image returns without stale playback |
| Controller replacement | Old identity loses access, replacement receives only its assigned surface, geometry stays fixed |
| Exhibition change | Previous content stops at the agreed boundary, new content arrives without an on-site edit |
| Mixed resolutions | Small clients retain their protocol while larger receivers maintain their agreed quality and cadence |

Set acceptable skew, recovery time and bandwidth for each work before testing. A software acknowledgement cannot prove emitted light. Verify physical output separately. Retain LED-stack as the working reference and rollback path until the [migration criteria](transport-migration.md) pass. This proposal changes no published interface.
