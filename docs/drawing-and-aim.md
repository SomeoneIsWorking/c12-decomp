# Drawing and aiming owners read for the port

Read in Ghidra from `SCUS_946.66`.

- `World_DrawMeshPass` (0x8006769C) draws the terrain and `Model_DrawFaces` (0x800B9AD4), under `Model_Draw`
  (0x800A39C8), every model's faces. Both put a polygon in the main camera's table by the mean of its corners'
  depths, so a large polygon near the camera and a small one behind it can swap from frame to frame.
- `Static_Draw` (0x8008186C), the GAME OVER static: noise SPRTs over the 512-column buffer, each 0x5C bytes with a
  shuffled palette's upload (GP0 A0) at +0x1C, then one subtractive TILE of the buffer's size.
- `VisorAim_Update` (0x800364A8), once a tick while `g_VisorMode` is 1 (visor) or 2 (mounted view). The crosshair is
  pushed off the centre (256, 120) by the d-pad's accumulating speed or the stick's fourth power, and the view turns by
  half its angle. The ray through the crosshair is scaled to the camera's depth range (+0x72), read as a signed half
  word: a range of 0x8000 or more turns it backwards.
- `Target_Pick` (0x80041980) runs `World_Trace` (0x80063B94) along that direction, then the objects before the hit.
- Action records (`g_ButtonRecords`: up, down, left, right first, 0x20 bytes apart): +6 flags (bit 1 held), +8 the reader that took
  the press (0 none, 4 the visor).
- Speech is XA. A clip's end is a data sector on its channel; `Stream_ReadyCallback` (0x80057E8C) reads it and
  `Stream_DataCallback` (0x80057EC0) queues the CdlPause.
