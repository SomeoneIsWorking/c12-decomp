# Saving

Read in Ghidra from `SCUS_946.66` and the front end `RELOCS/GT.LVB` (image `c12_gt`); gp is 0x800EFC10.

C-12 saves to the memory card in two places, both through one card screen:

- **The chapter save prompt.** `Mission_Load` (0x8003777C) calls `Mission_SavePrompt` (0x8005D438) with the level
  record's save point (+0x3A) unless a load is restoring the mission (`gp+0x100`). Six records name one: missions 3,
  7, 10, 14, 19 and 20 (`RONIN2A`, `RONIN3A`, `RONIN3D`, `RONIN4A`, `RONIN5A`, `RONIN6A`), the first of each chapter.
  The prompt sets `g_SavePromptActive` (gp+0x2AC) and `g_SavePromptPoint` (gp+0x2A8), then loops on `VSync(2)`:
  button 0x20 (Cross) opens the card screen (`SaveScreen_Open(0)`), 0x10 (Triangle) goes on without saving.
- **Save terminals.** `SaveTerminal_Update` (0x8009A684, an object update reached through its class) opens the same
  screen with the terminal's save point from its record (+0x34).

There is no other save. The front end's LOAD GAME (`gt_State` 5) opens the screen in load mode (`SaveScreen_Open(1)`).

## The card screen

`SaveScreen_Init` (0x80059A08) allocates the context `g_SaveContext` (gp+0x9D8, 0x534 bytes, `Heap_Alloc(size,
"SaveGame Info")`); +0 its flags (8 load mode, 0x200 a load finished), +4 the file buffer and +8 the write buffer
(`SaveFile_Alloc`, one 0x3980-byte allocation "SaveGame File", the second 0x2000 in), +0xC/+0x10 per-port buffers.
`SaveScreen_Update` (0x80059BD0) runs it once a frame (from `Game_FrameLoop` and the front end's run) while the
context is set; each card call finishes through `MemCardSync` (0x800AD788) into `Card_SyncResult(func, result)`
(0x8005AEA4), libmcrd's function numbers (3 read file, 4 write file; a non-zero result there is an error).

Save (step 7): `Save_Capture`, `SaveFile_CopyState(0)`, `SaveFile_BuildHeader`, the file buffer copied to the write
buffer, then `MemCardWriteFile(port, name, write buffer, 0, 0x1980)`. `Save_BuildImage` (0x8005B134) is the same
first three steps after `SaveFile_Alloc`. File names are `BASCUS-94666` (0x800BE104) and a four-digit block number
(`SaveFile_Name`).

Load (step 5): `MemCardReadFile` into the file buffer, `SaveFile_CheckHeader` (header sum), `SaveFile_CopyState(1)`,
`SaveState_Check` (state sum); `SaveScreen_Close` (0x8005AAD8) with flag 0x200 sets scene state 7 and leave request
6, so the front end returns and `Scene_Loop` restores before `Mission_Load`.

## The file

0x1980 bytes written:

| offset | bytes | what |
|---|---|---|
| 0 | 0x200 | card header: `SC`, icon 0x11, 1 block; the title `%-22.22s` of the save point's (or mission's) name and the play time `hhh-mm-ss`, in SJIS; CLUT 0x800C7E44, icon 0x800C7E70 |
| 0x200 | 4 | `MS09` |
| 0x204 | 4 | sum of bytes 0..0x203 |
| 0x208 | 0x170C | `g_SaveState` (0x800F5EA0) |

`g_SaveState`, filled by `Save_Capture` (0x80059684): +0 the sum of its other 0x1708 bytes, +4/+8/+0xC 0x800F153C,
0x800F1540, 0x800F1544 (+8 the play time in frames), +0x10 gp+0xCB4, +0x14 the mission (`g_LoadedMission`, top bit
set for a prompt save: a mission start, no position), +0x18 the section, +0x1C..+0x27 the player's position and
heading (terminal saves only), +0x28 0x39C bytes from 0x800F38D4, then (terminal saves only) object and world state
from +0x3C4, and +0x16E4 the 0x28 settings bytes from 0x800F1564.

`Scene_RestoreSave` (0x800597E8, scene state 7) sets `g_MissionIndex` from +0x14 and copies the blocks back;
0x800598B4 and 0x80059988 restore the position and objects around `Section_Start` when the top bit is clear.

## Scene states 8 and 9

`Scene_Loop` maps 8 and 9 to restores of other kinds (`gp+0x100` 3 and 2): 0x80059238 copies a demo's state from a
resource into 0x800F4274 and `g_SaveState` and enters 9. They are not card saves.
