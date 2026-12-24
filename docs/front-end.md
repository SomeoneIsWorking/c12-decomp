# The front end (`RELOCS/GT.LVB`)

Read in Ghidra from the module as relocated at 0x8011F9BC (psxport manifest entry `c12_gt`, taken from a RAM dump
on the publisher card). Addresses are at that base; `Module_OpenGtLvb` keeps the buffer in gp+0x29C (0x800EFEAC),
and the offsets after each address are from it.

- `Gt_Enter` (0x8011FA64, +0xA8, the module entry): loads the front end's resources, sets the state word
  `gt_State` (0x80122FA0, +0x35E4) to 1 and the card count `gt_CardHold` (0x80122FE4, +0x3628) to 300.
- `Gt_Run` (0x8011FE34, the module's +0x14): until the leave request (0x800F1B44) is set, one `Gt_Frame` and the
  state's step per iteration.
- `Gt_Frame` (0x801211E0): `Gfx_DrawSync`, `VSync(2)` (returning to 0x80121204, +0x1848), the pad scan
  (0x80043DEC), the swap (0x80121524) and the state's draw.

## States

- 0 (drawn by 0x80120BE4): ends on Start/Cross (pressed edges 0x800F0664 & 0x1020) or when its count 0x80122FF0
  runs out, back to 1 with the card count at 300.
- 1, the publisher card ("Sony Computer Entertainment America presents" and the trademark lines): each frame
  decrements `gt_CardHold`; at 0 it goes to 2. Below 0x96 (the last 150 frames) any button (edges & 0x3FFF) goes
  to 2 at once, so on the console the card holds 5 s before a press is taken and 10 s without one.
- 2, the title (`PRESS START BUTTON`): starts the title music; Start/Cross goes to 3; idle past the count
  0x80122A34 (900 on later visits) calls 0x8012119C.
- 3, the menu (LOAD GAME / NEW GAME / OPTIONS).

## Menus

A menu is a cursor word, ten items `{text, next state, enabled}` of 12 bytes from +4 and the item count at +0x7C. Text
is an index into the text table (pointer 0x800F1BC4). Accept clicks and takes the item's next state; Up and Down move
the cursor over the enabled items and play `g_MenuMoveSound` (0x800D2DA4) through `Sound_Play` (0x8005F700).

- Main menu, +0x3104: LOAD GAME, NEW GAME, OPTIONS, the cursor on NEW GAME.
- OPTIONS, +0x3188, state 6: CONTROLLER, SOUND, SCREEN SETUP. An item whose next state is 6 stays in the menu.

## Options

The values are a block of 0x28 bytes at `g_OptionFlags` (0x800F1564) that every save holds and a load puts back.

- `g_OptionFlags`: bit 0 vibration off, bit 2 mono. Mono and stereo go through `Sound_SetMono` / `Sound_SetStereo` for the
  effects and bit 0 of `g_StreamOutput` (set for stereo) for the streams.
- Volumes: `g_MusicVolume` 0..127 (0x5A at boot), `g_SpeechVolume` 0..127 (0x50) and `g_EffectsVolume` 0..0x3FFF (0x2400).
  The music's and the effects' `Now` words are what plays; screen fades run them between 0 and the setting.
- A playing stream (`g_StreamFlags` bit 0x40) takes its volume from `Stream_SetVolume`: speech (bit 0x20) at its setting,
  music at its own times `g_StreamTrackLevel` >> 12.
- `g_FogBias`, -0xC00..0x1400, is the brightness; `Fog_BuildTable` applies it in a mission.

## Pause menu

`Pause_Check` opens it (`Pause_Open`); then each frame runs `Pause_Step` on `g_PausePage`: 1 the menu, 3 quit, 4 controller,
5 sound, 6 screen setup (0x10 position, 0x11 brightness). `Pause_Cursor` moves a page's cursor and gives the row accepted: on
page 1 the rows are 2 to 6, on RESUME, QUIT, CONTROLLER, SOUND, SCREEN SETUP.

A page is a list of 12-byte entries `{type, 4 half words}` ended by type 0x10; bit 0x100 of the type hides one. Types: 2 a
tint, 3 and 4 the cursor's fill and frame, 5 a frame, 0xA the text box `{x0, y0, x1, y1}`, 0xB a text in it `{id, align, 0,
colour}`. Two views draw the pages, the panel `g_PausePanelView` and the rows `g_PauseRowsView`, each with its list at +0xC.
`g_PauseRows` is page 1: its box and frame are entries 2 and 3, the rows' pairs of text box and text 4 to 13.
