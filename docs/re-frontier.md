# RE frontier — C-12: Final Resistance (USA `SCUS_946.66`)

Ordered evidence chain from the authenticated C-12 image to the native/dynarec gameplay product. Paths in `where:`
lines are psx-c12's (`game/...`) or psxport's (`runtime/...`); the port consumes this repository as
`external/c12-decomp`.

## Runtime migration

### runtime.target — Authenticate the USA executable

- status: re-verified
- deps:
- evidence: The supplied USA CHD resolves through `SYSTEM.CNF` to `SCUS_946.66`.
- where: title provisioning metadata and `bootstrap.py`
- gap:
- notes: Identity only; no execution capability follows from it.

### runtime.recorded-boundary — Preserve the first reached execution fact

- status: re-verified
- deps: runtime.target
- evidence: The pre-migration path starts the executable, reaches the identified libetc VSync once,
  returns, and then refuses guest PC `0x800A7F90` because the former static dispatcher has no body.
- where: `docs/project-state.md`
- gap:
- notes: This records the discriminator, not a static implementation plan and not a claim that VSync
  policy caused the stop.

### runtime.retire-static — Remove the old execution path before replacement work

- status: re-verified
- deps: runtime.recorded-boundary
- evidence: The tracked emitter/bootstrap path and generated dispatcher are deleted; the ignored
  generated corpus and static build tree are absent.
- where: `CMakeLists.txt`
- gap:
- notes: CMake and the player launcher name the missing title field lifecycle/native presentation.
  There is no static compatibility product or interpreter-only player selector.

### runtime.lightrec — Pass the first dynamic discriminator

- status: crossed 2026-10-01
- deps: runtime.recorded-boundary, psxport per-`Core` dynarec executor
- evidence: `c12::Runtime` publishes the recorded libetc VSync entry `0x800A1758`, its negative-query
  vs-count `0x800EEB98` (zeroed by VSync setup `0x800B0DF8`, incremented by the callback dispatcher
  `0x800B0E50`), the stock libcd command entry `0x800B4CA8`, and its guest work area
  `0x800EEED0..D4`, now bound as psxport's `StockVSync` and `GuestInterruptLibcd` in
  `c12::Runtime::registerOverrides`. Three measured title facts joined it:
  the libcd `CdReadyCallback` slot `0x800EEEBC` (written by `FUN_800AC158`, read by
  `FUN_800AF7EC`/`FUN_800AF4A8`) with `GuestInterrupt` delivery and completion code 1; the RAM
  arena `0x80105E40..0x801FFFF0` its loader allocates relocatable modules in; the 2D packet pool
  `0x800E3DE4..0x801B0F9C`; and that the guest's own VRAM is the picture. The pool is ONE window
  holding both parity ordering tables (`0x801AFF98`, `0x801B0F98`, 0x10000 apart, inside the guest's
  heap) with packets descending from them, measured by walking each parity table over 3,000 turns —
  neither an array of two equal halves nor two reallocating pools, so the framework gained the
  representation that says so. On the authenticated USA image the probe runs 2,000 turns with 1,038
  typed frame boundaries, 92.5 M guest instructions, zero fallback blocks and zero faults. The read
  pump at `0x800AFB70` crosses its retry cycle and stays crossed: `CdRead: retry...` and
  `CdRead: sector error` are both absent from a 2,000-turn run. `c12_port` is now a real product
  executable: its field owner (now `c12::FrameDriver`) runs the guest to each VSync boundary and crosses
  the framework's ONE presentation fence per field, which is what the `FramePresenter::capture OVERFLOW ... > RQ_MAX`
  refusal was about — the probe never committed a fence, so every field's prims accumulated.
  1,420 presented fields, 1,326 VSync boundaries, 0 fallback, 0 faults, with the loopback control
  channel answering `shot`/`r`/`w32` against the live Core.
  Since 2026-10-28 libcd CdRead `0x800AF9D4` (sectors, buf, mode; callers `FUN_800abce4`, `FUN_8009cfd0`,
  `FUN_800ac358`) and CdReadSync `0x800AFB70` (callers `FUN_800abce4`, `FUN_8009d06c`, `FUN_800ac3d0`) are bound
  stock, so reads land when issued (issue 0006).
- where: `external/psxport` (`cd_ready_delivery.*`, `cdc_native.cpp`, `cd_override.cpp`,
  `guest_code_module.*`, `guest_packet_pool_windows.*`), `game/facts/title_facts.h`,
  `game/frame/frame_driver.*`, `game/entry/catalog.cpp`
- CLOSED as a capture artefact, not a product defect: the "alternate-raster-line loss" was measured
  only through `present_shot`, which loses alternate rows at some sink sizes on this host (512x240
  ratio 0.000, 1280x720 ratio 0.500, 512x480 ratio 1.004 on the default Vulkan driver; 512x240 on
  llvmpipe ratio 1.047). Measuring RGB only is what exposes it — the missing rows carry alpha 255,
  the present pass's clear colour. The picture's own inputs are all measured whole: the composite
  texture is non-blank in 240/240 rows of BOTH interlaced field windows (the guest alternates
  `disp.y` 0 and 256, and only the even field had ever been checked), the present pass is 1:1
  (512x240 target, 320x240 viewport, source rect 320x240, no interlace term in either shader), and
  presented row N matches composite row N rather than 2N. Per-region and whole-canvas uploads give a
  byte-identical `s_present_img` (same SHA-256), so the copy extent never mattered and the
  whole-canvas arm is reverted. Residual, unfixed, tracked as psxport issue
  `0148-present-image-loses-alternate-rows-at-some-sink-sizes`.

- notes: Do not invoke an offline translator or generated guest corpus.

### runtime.module-load — Execute the code the title's own loader reads

- status: verified 2026-10-01
- deps: runtime.lightrec
- evidence: The title is not one image. `FUN_80059108` opens `RELOCS_GT_LVB`, allocates it in its
  own arena, relocates it with `FUN_800615F4`, and calls the module entry. Measured on the
  authenticated image: 8 sectors DMA3 from LBA 14261..14268 into `0x8011F9BC..0x801239BC`, entry
  dispatched at `0x8011FA64` (blob + 0xA8). The framework refused it — `ambiguous code-image
  identity` — because no active image claimed the heap. It now does: the title declares the arena,
  and a CD transfer landing inside it establishes the residency (`guest_code_module.*`), after which
  the module executes and the title reaches its per-field loop and its drawing submissions.
- where: `runtime/psx/guest_code_module.*`, `runtime/psx/mem.cpp` DMA3 landing, `GameRuntime::guestCodeModuleWindow`
- gap: The identity is established by the first landing and covers the whole arena, so keying a
  native override on a module's content identity still needs the load's boundaries measured.
- notes: The arena's upper bound is the executable's own stack base (`0x801FFFF0`), not the guest's
  declared heap end (`0x8011FFF4`): the measured module load runs past that end.

### runtime.gameplay — Reach representative interactive gameplay

- status: first mission reached 2026-10-09 (spawn street, player moves under pad); combat and mission exit unreached
- deps: runtime.lightrec
- evidence: NEW GAME → `GRISHAM'S LOG` → briefing cutscene (`X SKIP`) → first mission, master `0x800F1B40=3`; the character moves under `hold` and under `replays/first-mission/menu-to-mission-run-right-left.pad`; recordcheck 2,462 presents, 0 mismatched at 1x 4:3. No further CD, completion or input blocker was met past the briefing: the earlier 'stops at the briefing' reading was the cutscene waiting for `X`.
- where: future title-owned driver, native overrides, and bounded gameplay scenario
- gap: Reach and drive an interactive scenario with correct input, guest state, memory,
  interrupt/timing, relevant devices, audio, rendering, and declared frame-time evidence on every
  released host architecture.
- notes: Boot, first VSync, logos, menus, attract loops, and FMV are checkpoints only. An independent
  emulator or the interpreter in a separately built test target, including diagnostics, may diagnose a
  divergence but never enters gameplay.
- notes 2026-10-02: the menu is fully driven (Start→menu, UP-X→card screen, DOWN-X→options screen;
  evidence in `docs/project-state.md`), but NEW GAME stalls at master 6→2 with `0x800F1b44=5`.
- notes 2026-10-03 (issue `0004`): the module step is DONE and the attribution it rested on is wrong.
  `RELOCS/GT.LVB` is decompiled — its post-relocation 16 KiB at `0x8011F9BC..0x801239BC` is manifest
  image `c12_gt` and analyses to 14 functions — and it contains no store to `0x800F1B40..0x800F1B50`
  at all, nor does the arena or the EXE. The wait is in the EXE: `FUN_800582cc` is a 16-instruction
  `while (*(int *)(gp + 0xB48) != 0)` spin, and `PSXPORT_WWATCH_GPR` measures `r28 = 0x800EFC10`, so
  its word IS `0x800F0758`, which rises 0→5 by `f862` and is never decremented. `FUN_800582cc` was
  wrongly ruled out before (the "pending > 0x14 gate" is not in its body; only 3 of its 4 call sites
  have it).
- notes 2026-10-03 (issue `0004`, second pass) — THE QUEUE IS RESOLVED: `gp+0xB48` is the CD
  COMMAND-QUEUE DEPTH, not a response buffer. `FUN_800572c0` enqueues (`pending++`, ring `0x800F4020`);
  `FUN_800573e4` is the pump and issues a command ONLY when `state` (`gp+0xB68`) is 1 or 2;
  `FUN_800577ac` sets `state=0` as its FIRST instruction and calls the CD seam this title already
  declares, `kCdCommandAddress = 0x800B4CA8`; the ONLY `pending--` in the executable is in the ready
  callback `FUN_80057f7c`, reached solely from `FUN_800b4760`'s `(*DAT_800eeeb8)` poll gated on
  `FUN_800b41fc() & 2`. Measured at the stall: `pending=5 read=0 write=5 state=0 status=2 open=1`.
  With `pending!=0` and `state==0` the pump issues nothing, so the callback never runs and the spin
  cannot exit — `state==0` is written only by `FUN_800577ac`'s first instruction, so the last
  dispatcher entry cleared it and the completion that should set it back to 1 or 2 never arrived.
  Next: does `FUN_800b41fc()` report bits 2/4 after psxport's instant `0x800B4CA8`. That one answer
  picks the fix, which is at the CD completion seam — never at `FUN_800582cc` or `FUN_800573e4`,
  whose forcing would mask the missing completion.

### runtime.cd-command-completion — Deliver the completion the replaced libcd body delivered

- status: crossed 2026-10-04
- deps: runtime.module-load
- evidence: The word `FUN_800582CC` waits on is this title's CD COMMAND-QUEUE DEPTH
  (`gp+0xB48` = `0x800F0758`, `gp = 0x800EFC10` measured at the store), and the guest's queue
  dispatcher `FUN_800577AC` clears its state word `0x800F0778` (`gp+0xB68`) as its FIRST
  instruction, so only a completion can move it back to 1 or 2. Measured through the product's
  control channel at the settled title screen, before any input: the queue at `0x800F4020` held
  `[0x0D, 0x02(arg 0x20000000), 0x05(arg 2), 0x0C]` with depth 4, read 0, write 4, state 0, frozen
  over 20k presented fields; NEW GAME appended `0x06` and set `0x800F1B44=5` without changing any
  of it, and master went 6->2 instead of reaching the scene.
  On the full-console reference (same USA image, SCPH-1001 firmware, no input) the same four
  commands are RETIRED: over 7,200 fields the guest's own libcd response poll `FUN_800b41fc` is
  entered 1,706 times and the guest's own queue-completion callback `FUN_80057f7c` 13 times, and the
  queue settles at depth 0 / read 3 / write 4 / state 2 — the values the port now reaches.
  The cause is a seam boundary, not a missing device: `FUN_800abd98` (`CdReadySync`, 0x800ABD98)
  issues through `FUN_800b4ca8` (`CdlSync`, 0x800B4CA8, this title's declared `cdCommandAddress`)
  and expects that body's own poll to read the controller and call the registered callbacks;
  `CdSync` (`FUN_800ac008`, 0x800AC008) instead runs `FUN_800b4760` as separate guest code, which is
  why that path always completed. The completion therefore has to be delivered at the guest's own
  command-status slot `0x800EEEB8`, which `FUN_800abd98` saves and zeroes before issuing and
  restores before the real command — so the owner re-reads the slot's CURRENT value.
  After the owner: master 6->3, the guest's `GRISHAM'S LOG` page, then a rendered mission briefing,
  and read 9 / write 10 once the briefing is continued.
- where: `game/cd/cd_command_completion.{h,cpp}`, `game/facts/title_facts.h`
  (`kCdReadySyncAddress`, `kCdCommandStatusCallbackSlotAddress`),
  `game/runtime/runtime.cpp` (`registerOverrides`)
- gap: the owner reproduces libcd's completion for the command-status response only. The
  command-acknowledge and error response types are still not delivered to the guest's own poll, so a
  command that fails reports failure only through the wrapper's own return value.
- notes: two earlier attributions are withdrawn. `PSXPORT_WWATCH` prints `Core::pc`, which for
  translated code is the BLOCK START, so its `pc=800B47E8` line never identified a storing
  instruction — a store watchpoint's PC is not an instruction-level attribution. And the
  "no store to `0x800F1B40..0x800F1B50`" scan was run against the game's `gp` only; libcd's own code
  uses `gp = 0x800F0000` (its `-0x1148(gp)` resolves to `0x800EEEB8`), so a single-gp register scan
  misses that half of the image. One Ghidra reference count is analyzer scope, not execution.

## World projection, culling and distance (main executable, image `c12`)

### camera.projection — GTE projection setup

- status: verified 2026-10-10
- deps: runtime.gameplay
- evidence: Gameplay is a 512x240 hires picture with OFX 256, OFY 120 and H 0x17C. The camera struct
  (pointer in scratchpad `0x1F800060`) holds OFX<<16 at +0x68, OFY<<16 at +0x6A, H at +0xC4 and the fog
  near/far at +0xD0/+0xD4 (0x1800/0x1FFE). `FUN_8009C830` and `FUN_8009CA4C` load it into the GTE;
  `FUN_800AF364(near, far, H)` derives DQA/DQB through `FUN_800B8380`/`FUN_800B8390`. The per-zone H
  word `0x800F920C` is interpolated into the camera by `FUN_80065890`.
- where: `game/facts/title_facts.h` (`kZoneProjectionDistanceAddress`)
- notes: the title leaves OFX, OFY and H at retail values at 16:9; the canvas gains margin columns and
  the cull below is widened. Projected coordinates are therefore identical to 4:3, so no gameplay word
  moves.

### world.frustum — View frustum corner builder

- status: verified 2026-10-10
- deps: camera.projection
- evidence: `FUN_800660D8` builds four frustum corners at `0x800F9378` (stride 8, s16 x, y, z). Each
  corner is (+-0xA0, +-0x78, H), normalized to length 4096 by `FUN_800A1F10`, then scaled by the zone
  reach (`0x800F9220`, 0x2000 in 16.16) divided by the normalized z. `FUN_800684C0` rasterizes the
  corners into the visible cells of the 64x64, 1024-unit grid (`FUN_80066234` is dead code, see world.cell-collector). The 0xA0 half width is a 320-wide
  window, so the corners are narrower than the 512-wide picture. Native owner
  `c12::rebuildViewFrustumCorners` reproduces the guest at 4:3 (override differential: match, no
  mismatch) and scales the half width by presentation/native width at 16:9.
- where: `game/render/view_frustum.{h,cpp}`
- gap: the corner table is rebuilt only when the zone changes, so a window resize between zone changes
  keeps the previous plan's corners.

### world.polygon-pass — Terrain polygon pass and its screen reject

- status: verified 2026-10-10
- deps: world.frustum
- evidence: `FUN_800657B4` calls `FUN_8006769C`, the terrain polygon pass. Per polygon it projects with
  RTPT/RTPS, rejects when all x < 0, all y < 0, none has x < 0x200 or none has y < 0x100, rejects
  average z < 4 and, past the zone far (`0x800F91E4+0x54`, the fog far, 0x1FFE), clamps the OT slot to
  `otLength-3`, shades from the `TerrainFog` tables at `0x800F9E00`, and tessellates through the tables at
  `0x800D8728..0x800D8954`. Widening the frustum corners alone did not change the picture: this fixed
  512x256 window reject is the binding cull. Patching its four `slti 0x200` immediates filled the right
  margin, which located it. `c12::drawWorldMeshPass` is a native port of the whole function; at 4:3 the
  override differential reports match with no mismatch and the 4:3 picture is unchanged, at 16:9 the
  reject extends by `widenedWindowMargin` columns per side and the margin voids are filled.
- where: `game/render/world_mesh_pass.{h,cpp}`, `game/facts/title_facts.h`
- gap: none for the margins; object, actor and effect culling is widened in world.bounds-screen-test.

### world.bounds-screen-test — Object, actor and effect culling by bounding volume

- status: verified 2026-12-10
- deps: camera.projection
- evidence: `g_BoundsTypes` (`0x801030F0`) holds one vtable per bounding type (read at run time: type 0
  `0x800EE050`, type 1 `0x800EE05C`, type 2 `0x800EDF9C` with no test); slot +4 is the screen test. Ten functions
  read the table (`--refs 0x801030F0`): `Model_Draw` (`0x800A39C8`) tests a model's bounds before drawing it and
  `Model_DrawParts` (`0x800B9468`) each part's when the model straddles an edge, and `FUN_80026540`, `FUN_800267C8`,
  `FUN_8002D7A0`, `FUN_80041980`, `FUN_80086EEC`, `FUN_800B9FF4` and `FUN_800BB37C` call the same slot, so every
  object, actor and effect visibility test is one of two functions. `Bounds_BoxScreenTest` (`0x800A9E78`, hand
  assembly, no Ghidra body) projects the box's eight corners with RTPT/RTPS and returns 2 when all land in
  `[0, camera+0x14) x [0, camera+0x16)` of the drawing camera (scratchpad `0x1F800060`), 0 when none do and 1 when
  they split; it reads no GTE flag. `Bounds_SphereScreenTest` (`0x800AA130`) projects the centre (+0x10/+0x14) with
  RTPS, returns 0 for SZ3 <= 0 or SX2/SY2 saturation (FLAG `0x6000`), takes `SquareRoot0` of the radius word (+0xC),
  scales it by H (camera+0xC4) / SZ3 unless FLAG bit 17 is set and by camera+0x84 / +0x8C for x and y, then returns
  2 when the circle is inside the screen, 0 when it is wholly past an edge and 1 otherwise; it exits with v1 = SZ3,
  SY, SX or the last comparison by path. Camera+0x14/+0x16 are 0x200/0xF0 in gameplay, so both are 4:3 culls: an
  object wholly in a 16:9 margin was dropped (a security camera at the right margin of mission 8).
  The model primitive handler (`0x800B9AD4`) has no screen compares; effect code (`FUN_8005DD80`,
  `FUN_80086EEC`) tests only GTE FLAG bit 31, whose saturation edges are at +-1024.
- where: psx-c12 `game/render/bounds_screen_test.{h,cpp}`: the sphere test native with both edges moved out by the
  canvas margin, the box test the guest body with OFX moved right by the margin and camera+0x14 grown by both
  (exact, since it reads no flag). The 4:3 override differential matches on every call (58,518 sphere, 107 box,
  7 incomparable for interrupts) over missions 5 and 8.

### world.cell-collector — Visible cell footprint (`Capture`)

- status: verified 2026-10-10
- deps: world.frustum
- evidence: `FUN_8006572C` clears the visible flag (cell record byte 6, bit 0) of every cell in the
  zero-terminated pointer list at `0x800F9AA4`, then calls `FUN_800684C0(cam, 0x96, 0x800F9398)`, which is
  the live collector: it rotates the four frustum corners (`0x800F9378`), clips them to the ground plane
  (`0x800F0830/34`, limit `0x800F0838`), rasterizes the footprint into the row tables
  (`0x800F9E34` first column, `0x800F9EB4` last column, 64 s16 rows each, via `FUN_80069500`), then walks the
  rows and keeps every cell whose box survives a GTE RTPT/RTPS screen test, as a 12-byte entry
  (count, skips-tail, top y, polygon list) in the 150-entry buffer ending at `0x800F9AA4`, a list pointer
  and the visible flag. It returns the count, stored at `0x800F9274`. `FUN_80066234` and its tables at
  `0x800F9D00` are an older collector nothing calls.
  The box test projects each cell corner through the camera rotation scaled by the diagonal at `0x801030B0`
  (x 0x1999, y 0x1111, z 0x1000 in 4.12) with OFX 256, OFY 128, and drops a box whose corners all leave the
  same edge of a 512x256 window. 0x1999 is 256/0xA0: the x scale maps the frustum's 0xA0 half width onto
  the window's 256-column half, so this is a second 4:3 cull. At 16:9 the frustum alone widened the
  footprint while this test still dropped every cell wholly in a margin, a black wedge of missing street
  at the left edge of the first mission (psx-c12 issue 0015). The native collector scales x by
  0xA0 / widened half width (0x1999 exactly at 4:3).
  Native owner `c12::collectVisibleCells` reproduces it: the override differential over the whole first-mission
  replay at every call reports no mismatch (4:3, increase 0).
- survey of the readers and writers (`decomp_pipeline.py --refs`): cell buffer `0x800F9398`: written by
  `FUN_800684C0`, read by `FUN_8006769C` (terrain pass, native); pointer list `0x800F9AA4`: written by
  `FUN_800684C0`, `FUN_80066234` (dead) and `FUN_800655E8` (level init, terminator), read by `FUN_8006572C`;
  count `0x800F9274`: written by `FUN_8006572C`, read by `FUN_800657B4` and `FUN_8006769C`; row tables
  `0x800F9E34/0x800F9EB4`: written by `FUN_80068334` (init), `FUN_800684C0` and `FUN_80069500`, read by
  `FUN_800684C0`; visited-polygon list (header `+0x88`, capacity header `+0x08`): written by `FUN_800655E8`,
  used only inside `FUN_8006769C`; fog words `0x800F9234..0x800F9240` and bias `0x800F1588`: read by
  `FUN_800675B8` (called from three sites on zone load); `TerrainFog` descriptor `0x800F9E00..`: written by
  `FUN_800674C8`, read by `FUN_8006769C`.
- where: `game/render/cell_collector.{h,cpp}`, `game/render/cell_output.{h,cpp}`, `game/facts/title_facts.h`
- gap: the every-call differential compares the native pass with the retail body, so it is exact only with
  `PSXPORT_C12_WIDESCREEN=0` and the draw distance at 0: 1167 of 1167 calls of the first-mission replay match.
  With widescreen on, the first mismatch is call 92: a polygon wholly right of column 512 that the widened reject
  (`widenedWindowMargin`) keeps and the retail body drops. Above 0 percent the far clip, fog and host cell list
  differ by design. The differential cannot compare either enhanced path.

### world.distance — Far clip, fog and LOD distance

- status: verified 2026-10-10 (route B)
- deps: world.polygon-pass, world.cell-collector
- evidence: the zone record (`0x800D86F0 + idx*0x18`, loaded by `FUN_80065F68`, interpolated per frame by
  `FUN_80065890` into `0x800F9204..`) holds the visible far (`0x800F920E`, word `0x800F9220`) and the fog
  near/far (`0x800F9214/16`, words `0x800F9234/38`). The fog far is also the polygon pass far clip. The
  fog is a per-level table built by `FUN_800675B8` and allocated by `FUN_800674C8` with
  `(header+0x72 >> 6)` entries plus 0x40 padding entries (pool name `TerrainFog`), indexed by `z >> 6`.
  There is no separate LOD distance for the terrain; subdivision follows polygon area.
  The three fixed structures: the cell buffer (150 entries, full against the pointer list), the
  `TerrainFog` allocation and the visited-polygon list are all reached only by the collector and the terrain
  pass, both native now. The 0x40-row footprint tables are clamped to the grid (64 rows) by `FUN_80069500` and
  stay guest-owned, so no larger table is needed.
- route: B. Only a native collector can emit more than 150 cells, because the guest hardcodes the list
  address and cap, so `c12::collectVisibleCells` runs a grown pass first (frustum corners, ground limit and
  far scaled by `DrawDistance`; cells whose box does not fit the GTE's signed 16-bit input are kept without a
  screen test) into a host list, then the retail pass, which leaves the guest buffers, flags, row tables and
  GTE state exactly retail. The terrain pass draws the host list, nearest first so a full packet pool drops
  the farthest terrain, scales its far clip and polygon cap, and draws from fade tables stretched by the same
  factor (`FogTables`). Route A (relocating the structures) was rejected: the guest addresses are immediates
  in the collector and the terrain pass.
- where: `game/render/draw_distance.h`, `game/render/cell_collector.cpp`, `game/render/fog_table.cpp`,
  `game/render/world_mesh_pass.cpp`
- gap: past about 300 percent the first mission's street shows no more geometry (the level ends); depth is a
  16-bit z, so very large increases saturate; the guest packet pool is fixed, so dense scenes drop the farthest
  cells first.
- depth range (2026-12-16): every model, effect and sprite the main camera draws is cut by the camera's depth range,
  not by the zone's far. `Camera_SetDepthRange` (`0x800A6960`, called at camera creation) sets camera +0x72 to
  1 << (15 - n) and the table shift +0x70 to 15 - log2(length) - n, so the table spans the range (first mission: 1024
  slots, n 2, range 8192, shift 3). The binders `Camera_DrawLists` (`0x8009C830`) and `Camera_Apply` (`0x8009CA4C`,
  the terrain driver's bind at 0x800657C8) copy +0x70, +0x6C and the build table to scratchpad 0x64/0x66/0x68.
  `Model_Draw` (`0x800A39C8`) links a model with its own table (instance +0x34 log2 size, +0x36 shift) into slot
  MAC3 >> scratchpad 0x64 when that is below 0x66; otherwise, and for a model with no table, it falls back to the
  camera table itself (0x1F800078 base, 0x80 base + camera +0x6C, 0x84 camera +0x70), and the primitive draws
  (`func_800A8EEC` and its siblings) reject a primitive whose OTZ slot lies below 0x7C or at or past 0x80. Effects and
  sprites (`func_80074984`, `func_80078158`, `Effect_Draw` `0x80086EEC`) skip anything deeper than camera +0x72, then
  clamp their slot to 0x66 - 1. So far models vanish at 8192 while the grown terrain continues. Near rejects and the
  effects' slot biases (instance +0x44, -10 in `func_800996A0`) are in slots.
- range-sized effects (2026-12-16): `Effect_Draw(effect, camera)` with flag 0x20 in effect +0xC scales the effect's
  matrix by (range << 10) / z (`0x80087794`, range read through the drawing camera at scratchpad 0x60), so its size
  follows the camera's range; its culls (`0x800878A0`, `0x8008896C`) read the camera argument's range, and it links
  through the drawing camera's +0x7C. A grown range made these 2^k times larger (the far street fires, the dropship's
  nose light).
- camera record (`0x8009BF84` allocates 0x1BC + 8 << log2 length from the heap): +0x6C length, +0x6E its log2, +0x70
  shift, +0x72 range (so range = length << shift), +0x74/+0x78 the two inline tables, +0x7C the build table. The live
  cameras are a ring from `g_CameraList` (`0x800F08A0`, gp+0xC90) through each record's +0; `g_Camera` (gp+0x9E4) is
  set only at mission load and keeps a freed record meanwhile. `Gfx_SwapAndSubmit` (`0x800A0B80`) walks the ring:
  links the DR_ENV pair into the parity table's last slot, `DrawOTag`s it, `ClearOTagR`s (`0x8009E7A0`) the other one
  with +0x6C and makes it +0x7C. `Camera_ClearTables` (`0x8009C7E8`, from `0x800A0EBC` for every camera around loads)
  clears both inline tables with +0x6C. Other readers of +0x6C (`func_800910FC`, `func_8007ECCC`, `func_8007F5F4`,
  `func_8008B8A0`, `func_8008C9C0`, `func_8008D7E8`, `func_8008E5C0`) pair it with +0x7C or the scratchpad table. The
  front end's module submits the main camera its own way, not through `Gfx_SwapAndSubmit`.
- depth cue: the binders call libgte `SetFogNearFar` (`0x800AF364`) with camera +0xD0, +0xD4 and H (+0xC4), which loads
  DQA/DQB unless far - near < 100 (first mission 6144, 8190, 380: DQA -16568). RTPS leaves IR0 in each transformed
  model vertex (`0x800B9AD4`) and the primitive draws fade by it with DPCL. Stretching the fade by s is DQA * s with DQB
  unchanged; DQA is 16 bits, so past about 2x in the first mission it saturates.
- where (psx-c12): `game/render/camera_depth.{h,cpp}`. While a mission runs, the main camera's first bind after a
  submit gives it a longer table at its own shift in the title data window (psxport `Core::mapTitleData`, outside the
  2 MB the heap lives in): +0x7C that table, +0x6C the length covering the stretched range, +0x72 the stretched far,
  both at most 16 bits. Near draws keep retail's slots, biases and rejects. Before `Gfx_SwapAndSubmit` and
  `Camera_ClearTables` the camera gets its retail fields back, and the submit first splices the long table's packets,
  farthest first, into the camera's own table (its 24-bit links are window offsets below 0x10000, where no packet
  lives), so DrawOTag walks main RAM only; a draw replay splices the same way. A range-sized effect drawn by the
  lengthened camera reads a copy of it with the retail range as the drawing camera, so it keeps its retail size. The
  depth cue is stretched by the draw distance (saturated DQA keeps full fog at the stretched far through DQB). The
  earlier route, the range set again through `Camera_SetDepthRange` with a coarser shift, stopped at 0x8000 and
  coarsened every slot, bias and reject by 2^k.
- gap: depth is 16 bits (the GTE's SZ, the camera's range), so models, effects and terrain all stop at 65535 and nothing
  past that; draw code in the mission modules (not in this image) was not read for other range cuts.

## Presentation (main executable, image `c12`)

### present.draw-section — The gameplay draw section and its moving inputs

- status: crossed 2026-11-15
- deps: runtime.gameplay
- evidence: `Game_Draw` (0x80038440) rebuilds the main camera's ordering table from the camera's source MATRIX
  (camera + 0x80), each object's MATRIX (+0x14) and each skeleton's animation clocks (joint + 4); a replay of it at
  t = 1 links the real frame's table word for word (1,575 of 1,575 frames). See `docs/frame-loop.md`.
- where: psx-c12 `game/replay/`
- gap: cuts are not read. Candidates: a change of the rig's controller (`g_CameraRig` +4, see `docs/frame-loop.md`),
  and the dropship record's shot changes (0x800472B4 snaps every tick, so its writer is the declaration). In-level
  teleports are not read either. An animation clock that wraps or changes track steps.
- notes: `Gfx_SwapAndSubmit` links each camera's two DR_ENV packets (camera + 0x30 + parity * 0x1C, and + 0xC)
  into the last slot of its build table before `DrawOTag`, unless camera + 8 bit 0 is set; the parity word is
  gp+0xCB8. In cutscenes they carry the letterbox draw area and offset, so a replay links them too.
- notes: `Game_Draw` also moves objects (`Obj_UpdateAll`), which the replay's sandbox undoes.

### present.visor — The visor: its tint, afterglow and rounded frame

- status: crossed 2026-11-17
- deps: present.draw-section
- evidence: `Game_FrameLoop` calls `ScreenEffect_Draw` (0x8008F940) after the VSync and before `Game_Draw`. It calls
  the draw of entry `g_ScreenEffect` (0x800FE900, u32 index) of `g_ScreenEffectTable` (0x800DF250, 0x18-byte entries:
  enabled, three handlers, 0, colour). Entry 2, the visor held on R2, draws through `Visor_Draw` (0x80090214, third
  word), which links everything into slot `g_ScreenEffect`+8 of `g_DrawTable` (scratchpad 0x1F800068, the table
  `Camera_DrawLists` set, `g_DrawTableLength` at 0x1F800066). Packets come from the `g_PacketCursor` (0x1F80006C)
  pool when they fit under `g_PacketEnd` (0x1F800070). In walk order:
  - the frame: when 0x1B80 bytes fit, 176 rows (32..207), each a LINE_G2 from (0, y) and one from (512, y), white to
    black, subtractive (an E1 0x240 packet linked after them sets abr 2), ending 0x38 - c and 0x1C8 + c, where c is
    `g_VisorFrameCurve` (0x800DF364, one byte a row the first draw builds with SquareRoot0: 0x28 in the middle, less
    toward the corners). Twenty bytes a line, end to end from the cursor, left first;
  - the tint: 2 x 88 one-row SPRTs (0x66), 256 wide at x 0 and 256, on even rows, at 15 bits from the other display
    buffer's same row (E1 page y by gp+0xCB8 ^ 1), modulated by a wavy green from the sine table;
  - a subtractive 512 x 176 TILE (0x62) of `g_ScreenEffect`+0x10 (0x080808) over rows 32..207;
  - two black 512 x 32 TILEs (0x60) at rows 0 and 208.
- where: psx-c12 `game/render/visor_frame.*`; psxport `record_rasterizer` (a 15-bit read of a displayed buffer)
- evidence: Entry 1 is a mounted gun's (`g_VisorMode` 2): `MountedGun_DrawFrame` (0x8008FAD4) links 192 rows (24..215) of the same
  LINE_G2 pairs from x 0 and 512, and between them on its first 12 and last 11 rows a pair from x 256 outwards, 430 lines end to end from the
  cursor when 0x1E00 bytes fit; then the tint over those rows and black 512 x 24 TILEs at rows 0 and 216.

### present.hud — The HUD's elements and where they stand

- status: crossed 2026-12-23
- deps: present.draw-section
- evidence: `Game_Draw` calls 0x8003BDFC, which walks the 16 elements of `g_HudElements` (0x800CC6F0, 0x28 bytes: flags
  with bit 0 active, a draw function at +8, its state at +0x20) and calls each active one's draw with the element at
  gp+0x9F0. Most link into the first slots of `g_HudCamera`'s table (gp+0xA08), in the 512-wide buffer's columns:
  - 0 `Hud_DrawHealth` and 1 `Hud_DrawBattery` (a gauge with up to four boxes beside it), at x 24, top;
  - 2 `Hud_DrawWideGauge`, x 188..488, and 3..7 `Hud_DrawGauge`, x 334, 378 or 394 to 488, top;
  - 8 (0x8003E864, the gauge drawer itself), x 201..311; 9 the target brackets (0x8003D6B8), at the target;
  - 10 `Hud_DrawWeapon`, the weapon's picture at x 24, bottom, with its ammunition; 12 the messages, x 144..428;
  - 13 `Hud_DrawTimer`, right-aligned to x 488, and 14 `Hud_DrawLogo`, x 360, both in the main camera's table;
  - 15 the visor's crosshair and target lines (0x8004130C), which draws `Visor_DrawTargetPanel` (0x80043488) in play:
    its frame, x 340..487, in `g_HudCamera`'s table and its text in `g_HudTextCamera`'s (gp+0xA04). That camera's
    drawing area and offset are the panel's inside (344, 40, 148 x 162), written to `Camera.clipRects` by buffer parity.
    `Visor_SetMode` opens it (`HudElement_Open`, and bit 0 of the text camera's flags cleared). With `g_VisorMode` 1 it picks what lies along
    `g_VisorDirection` from the main camera (`Target_Pick`, 8192 long) into `g_VisorTarget`, and holds it for some ticks; with 2 it
    draws the gun's sight (0x80041FE0) and nothing else.
- where: psx-c12 `game/render/hud_anchor.*`

## Front end and cinemas (main executable, image `c12`)

### frontend.cinema-skip — Start takes an in-game cinema's own skip

- status: crossed 2026-12-05
- deps: runtime.gameplay
- evidence: `Pad_Scan` (0x80043DEC) walks the sixteen 0x20-byte button records of `g_ButtonRecords` (0x800CCD3C up
  to 0x800CCF1C): +0 the button's mask, +6 flags (bit 0 pressed this scan, bit 1 down, bit 2 released), +8 a u32
  consumption state an action reader sets, cleared by the scan once the button is up. `g_ControlTablePtr`
  (gp+0x154, 0x800EFD64) points at `g_ControlTable` (0x800CCF3C), one record pointer per action: +0x20 Pause
  (Start, 0x800CCEFC), +0x24 the screen 0x80047C5C opens (Select, 0x800CCF1C), +0x28 the cinema skip (X, 0x800CCDDC).
- evidence: `Cinema_Update` (0x80045918, once a gameplay frame from `Game_FrameLoop`) runs `g_ActiveCinema`
  (gp+0xA70). Its skip: when the skip action's state is 0 or 0x19 and its button is down, it sets the state to 0x19,
  and if the cinema has run more than 29 frames (+0x60) without flag 0x400000 at +0x54, it plays the confirm sound
  0x800D2DC0, calls 0x80058528(1) when +0x3B0 is 0 and gp+0xB60 bit 5 is set, and sets +0x54 |= 0x880000; the
  cinema then ends on its own path on the following frames. Measured on the first briefing: X at field 1372 of
  `replays/first-mission/` leaves +0x54 0x2007801 -> 0x2887801 -> 0x2A887801 at frame 303.
- evidence: `Pause_Check` (0x800386BC, after `Game_Draw`) returns 0 while `g_MissionFlags` (0x800F151C) has 0x100,
  which it has through the briefing (read 0x100 at field 1250), so Start opens nothing in a cinema; its arms take
  Select into `0x80047C5C` and Start into `Pause_Open` (0x80050760) when `Game_FreePlay` (0x8003884C:
  flags & 0x1DE clear and game mode 0x800F1B4C not 1) allows.
- where: psx-c12 `game/cinema/cinema_skip.*` (after `Pad_Scan`, not around `Cinema_Update`: a cinema callback can wait on VSync inside it)
- notes: the cinema's script callbacks run inside `Cinema_Update` and may read the skip action too; under the port's
  Start binding they see Start.

### collision.floor-probe — the floor under a point

- status: read 2026-12-25; driven by psx-c12 `game/collision/floor_probe.*`
- deps: runtime.gameplay
- evidence: `Floor_Find` (0x800399CC: point, with objects, asker) collects the floors under a point: the terrain's, and with
  `Obj_RayHits` (0x800267C8) those of the objects' boxes, by a vertical ray from 6000 units above the point to 6000 below and one back.
  `Bounds_BoxRay` (0x800BA974, slot +8 of `g_BoundsTypes`; box, matrix, end, start, hit, normal, flags) solves the hit as a fraction in
  4096ths of the ray, so an object's floor answers in steps of 2.93 units counted from the asker's height.

### scene.sections — a mission's sections and exits

- status: read 2026-12-25; driven by psx-c12 `game/debug/mission_warp.*`
- deps: runtime.gameplay
- evidence: `g_World` (0x800F06BC): the section count, negated, at *(+4) + 0x10, the places of each section at *(+0x14) + 8. `Section_Leave`
  (0x8005DBAC) puts the player's record at the place in his actor's +0xF0, takes the section from bits 11-15 of its id and makes leave
  request 4. The place an exit leads to has its target as id in another section (0x8007DB28, mode 4).

### camera.manual-input — the follow camera's own manual orbit

- status: read 2026-12-09, pad mode and modes 2026-12-15; driven by psx-c12 `game/camera/stick_camera.*`
- deps: camera.projection
- evidence: `Camera_Update` (0x80018374) calls `Camera_ManualInput` (0x80015BB0) once a tick unless the controller's
  attribute word +0x64 has 0x20 (scripted shots) or 0x4000, or flags +0x18 has 0x40. The camera is an orbit: look-at
  point +0xE4, distance +0x38 (eased toward the base distance +0x6C), pitch +0x20 and yaw +0x22 in 4096ths of a turn,
  position placed from them by `Camera_Place` (0x8001A55C). Per-tick targets are -1 words: auto at +0x28/+0x2A, manual
  at +0x2C (pitch) and +0x2E (yaw); `Camera_FollowAngles` (0x80018124) takes the manual pair first, with no rate limit,
  so the angle snaps to it, and clears the target. The manual target sets flags +0x18 |= 0x800 (pitch) and 0x1000 (yaw).
- evidence: `Camera_ManualInput` reads either the digital camera buttons (when the control config word at
  `*(*(gp+0x154)+0x18)+6` has bit 1) or `g_PadRightStick` (0x800F1B78: +4 curve-mapped magnitude, +8 x and +0xA y,
  each -128..127, +y down) while `g_PadMode` (0x800F1B56) has 0x40. The stick counts above magnitude 0x1E on
  `g_StickMagnitudeCurve` (0x800CCF74, indexed by min(31, hypot >> 2)); yaw step = x * 15 >> 5 and pitch step =
  y * 5 >> 4, each scaled by min(0x1000, (dist << 12) / base + 0x400) >> 12. Pitch target = ((pitch + 0x400) & 0xFFF +
  step) clamped 0x20..0x7E0, less 0x400; yaw target = yaw - step. A larger pitch puts the camera lower (measured
  2026-12-15: with y negated, holding the stick up took pitch -173 to +38 and the camera's y from 3731 to 4256, below the
  look-at's 4163), so retail's sense is a flight stick's: stick down looks up.
- evidence (pad): `Pad_Init` (0x800A1170) gives the driver `g_PadBuffers` (0x8010306C and 0x8010308E, 0x22 bytes a
  port: status, ID, then the reply's data bytes); its own SIO driver fills them, and the decoder takes whatever ID
  the controller answers, so the pad reads as analog whenever the controller is in analog mode. `Pad_Read` (0x800A122C) runs `Pad_Decode`
  (0x800A1370) into `g_PadStates` (0x80102EEC, 0x30 a pad): ID type 7 (0x73) sets 0x40 and copies the stick bytes to
  +0x20 (left x), +0x21 (left y), +0x22 (right x), +0x23 (right y). `Pad_Scan` sets `g_PadMode` 0x40 from it and runs
  `Pad_StickUpdate` (0x80044890) on each stick: `g_PadLeftStick` (0x800F1B60; +4 magnitude, +6 angle) moves Vaughan by
  magnitude and direction (read by 0x80015EE0, 0x800364A8, 0x80053F34, 0x800540E0; measured: half deflection walks,
  full runs) and past magnitude 0x50 also presses the matching direction button for menus.
- evidence (buttons): the default mask table (0x800E8394) maps the reply's buttons to decoded bits 0..15, L3 to 0x4000
  and R3 to 0x8000. Their button records (0x800CCEBC, 0x800CCEDC) exist but nothing reads them: no code or data
  reference, no control-table slot, no cheat letter.
- evidence (modes): `Camera_Mode` (0x80019040, run by `Camera_Update` when the manual targets are still -1 after
  `Camera_ManualInput`) runs `g_CameraModes` (0x800C80BC) entry +0x3A (a one-shot request, cleared when taken) or else
  +0x77 (the standing mode, 0 in the follow camera). Mode 1, `Camera_ModeBehindTarget` (0x80015E4C), sets the manual
  yaw target to the target object's yaw (`*(+0x48) + 2`), so the next tick snaps the camera behind Vaughan.
- notes: the follow camera runs `Camera_ManualInput` in missions 2, 4, 5 and 8 (measured 2026-12-15); the start of
  mission 7 and most of mission 6 are shots it skips, so no stick moves them.
- where: psx-c12 `game/camera/stick_camera.*` (the pad's analog mode with the setting, y negated around
  `Camera_ManualInput`, R3 as the mode 1 request)

### save.prompt-and-card — the chapter save prompt, terminals and the card screen

- status: read 2026-12-09; driven by psx-c12 `game/save/stage_autosave.*`
- deps: runtime.gameplay
- evidence: `docs/saving.md`. Six level records name a save point (+0x3A); `Mission_Load` runs `Mission_SavePrompt`
  for them when no load restores the mission. `Save_BuildImage` (0x8005B134) builds the 0x1980-byte card file (header,
  `g_SaveState`); `Card_SyncResult` (0x8005AEA4) sees each finished card call, 4 the write. A card load leaves the front
  end with scene state 7 and leave request 6 (`SaveScreen_Close`), and `Scene_RestoreSave` restores before
  `Mission_Load`. Measured: a retail prompt save (Cross, slot 1, block 1, Up to Yes on "Confirm Save Game?", which
  opens on No, Cross) writes `BASCUS-946660000`, whose bytes equal the write buffer at the sync result.
- where: psx-c12 `game/save/stage_autosave.*` (the prompt as an autosave, the sync result, the menu's CONTINUE)
