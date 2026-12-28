# Live coast road — car asset

`muscle-lod1.glb` is the Muscle Car model (v1, LOD1) from tevy.dev:
https://tevy.dev/models/muscle-car (pinned file: https://tevy.dev/models/muscle-car/v1/lod1.glb)

Licence: CC0 1.0 — no attribution required. This repo exists only so the
Live coast road app can load the file through the GitHub contents API.

SHA-256: 51c027d41d8a07be99491784f1157f5f73c18f6a478cb11868c30d47b49e79ed

`muscle-plain.glb` is the same CC0 model decoded from meshopt compression to a
plain glTF binary (KHR_texture_basisu/KTX2 textures removed; PBR material
factors unchanged) so the app can load it without a WebAssembly decoder.
SHA-256: f16accbc3bac2208b56a894349527e093b2a423e006b346f02326f01de464d62

## Skill dad phases (dad-phases/)

Frozen transparent phase PNGs of the Rick Clips skill dad character (`form:dad`), rendered with the
skill's own puppets.mjs rig: `walk/A` (8 phases, side), `sit/A` Plop landed (2 phases, side), and
`drive/A` Sunday driver from act_ride.mjs with both hands re-posed onto the steering wheel via the
rig's wx/wy hand points (4 phases, side; that hand placement is new posing in the generation script,
not a named style). Sizes 533x1000 (2/3 of the 800x1500 card); see dad-phases/manifest.json for
exact moves, frozen times, faces and hand positions in card pixels. Loaded live by the Live coast
road app as card textures; no baked video.
