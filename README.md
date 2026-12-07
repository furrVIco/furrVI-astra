# FurrVI ASTRA

ASTRA is [larp](https://github.com/gamingwithhomie/larp), a VIctory fork, packaged for the FurrVI launcher.
The launcher's **ASTRA** card downloads the latest release from this repository and starts it.

## What a release holds

- `furrVI-astra-<version>.zip`: what the launcher downloads.
  - `bin\larp.exe`
  - `bin\D3D12\D3D12Core.dll`: DirectX 12 Agility SDK 1.620.2. larp gets no D3D12 device without it.
  - `bin\streamline\`: NVIDIA Streamline / DLSS and DLSS frame generation runtime.
  - `bin\fsr\`: AMD FidelityFX runtime (FidelityFX SDK v2.4.0 signed DLLs): FSR upscaling and FSR frame
    generation, which larp uses on cards without DLSS frame generation (RTX 30 and older). From v1.0.2.
  - `shader-replace\`: the replacement shaders larp's build compiles.
- `furrVI-astra-<version>-source.zip`: the complete source `larp.exe` was built from (GPL-3.0), with `furrvi-astra.patch`.

No game files are included: larp runs your own copy of the game.

## FurrVI's changes to larp

From v1.2.0 ASTRA is built on upstream larp's **main of 2026-12-07** (6b3e6c0: its F10 Controls editor, F7 first
person, the Streamline frame generation fix #590, and every fix and speed-up up to it, #142, #185 and #306 included).
`furrvi-astra.patch` (against that upstream commit) adds:

- `LARP_RT=0` turns host ray tracing off (the launcher's ASTRA Options → Ray tracing). RT is on by default.
- `LARP_PRECOMPILE=1` makes every pipeline earlier runs listed, writes them to the cache, then exits.
  This is the launcher's Tools → Pre-compile for ASTRA, and it does what larp does at a start before the menu
  takes input.
- The FurrVI mod menu (v1.0.1): a menu-patched game (`game_scarlett_master.viper`) is identified as the build it
  was patched from (`LARP_BUILD_OF=<original exe>`, or the `.exe` beside the `.viper`; at most a few pages may
  differ), and `VICTORY_LOAD_DLLS=<dll>;…` loads host DLLs and calls their `victory_on_title_mapped` export
  before title code runs (ScriptHook VI's hosted start).
- Upstream larp's PR #185 (v1.0.3): less CPU work a frame around uploads, descriptors and command lists.
  Each part can be turned off for a test: `LARP_OPT_COPY_BATCH=0`, `LARP_OPT_VIEW_MIRROR=0`, `LARP_OPT_LIST_REUSE=0`,
  `LARP_OPT_RELEASE_HELD=0`, `LARP_FAST_HEAP_TABLES=0`.
- Upstream larp's PR #306 (merged) and PR #394 (open upstream) (v1.0.4): more CPU hot-path cuts in larp's frame
  preparation (copy clustering, no per-draw allocations or markers unless `LARP_D3D12_DRED=markers`).
- Open upstream PRs (v1.1.1): #497 (no multi-second freezes when a descriptor writer is preempted), #526 (memory
  reclaim, DirectStorage head-of-line fix, audio scratch reuse, less lock contention) and #518 (the game's own TAA
  off while DLSS/FSR upscales, so the picture isn't smoothed twice; `LARP_KEEP_GAME_TAA=1` keeps it).
- v1.1.0 reverted upstream's PR #142 for blocky sun shadows; that left three of the game's lighting shaders
  refused on NVIDIA, so the sun looked overcast. v1.1.1 keeps #142, and the sun is back without blocks.
- Pipelines kept (v1.1.2): when the game closes, larp writes every compiled pipeline still queued (up to
  `LARP_BLOB_END_WAIT_S`, 300 s) instead of giving its writer 2 s, so a run closed while it compiled no longer
  loses that work. A pre-compile (`LARP_PRECOMPILE=1`) keeps its window off the screen, out of the taskbar and
  unfocused, so the launcher can run it in the background.
- Open upstream PRs (v1.1.3): #464 (targeted ray-tracing barriers, no GPU wait in the 5 s sweep), #553 (a tint
  lookup no longer spins forever on a missing key) and #595 (empty texture heaps stay mapped while the card has room,
  as a late read of a freed texture removed the GPU device).
- v1.2.0: upstream main of 2026-12-07 plus four open upstream PRs: #1860 (the shadow classifiers' UINT tile views
  opt-in, as they made sun shadows blocky on NVIDIA), #2811 (no black or flickering cars, trees and terrain on
  NVIDIA: user data is read at a row the driver cannot know), #2335 (ray-tracing counters in video memory) and #2814
  (opt-in faster ray-tracing structure builds). #526's async-queue timer gave way to upstream's own race and
  terminate fixes in that code.

## Settings the launcher sets

`LARP_RESOLUTION` (1920x1080), `LARP_UPSCALER=dlss`, `LARP_UPSCALER_SCALE` (0.667, DLSS Quality),
`LARP_FRAME_RATE` (60), `LARP_FRAME_GENERATION` (2x), `LARP_FRAME_GENERATOR=dlss`, `LARP_REFLEX=on`,
`LARP_CONTROLS=mnk`, `LARP_RT` (1), with RT on `LARP_RT_FAST_BUILD_TLAS=1` and `LARP_RT_FAST_BUILD_DYNAMIC_BLAS=1`
(launcher 1.0.57+), plus the cache, data and game folders. larp writes its output to a log in
ASTRA's folder.

## Licence

larp is GPL-3.0 (`LICENSE`). The Agility SDK, NVIDIA and AMD files are redistributed under their own licences, which
are included in the release zip.
