# The player's movement, targets and shots

Read in Ghidra from `SCUS_946.66`; gp = 0x800EFC10, 4096 angle steps a turn, +y down.

## One tick

`Pad_Scan` also sets `g_MoveYaw`, the camera's yaw the left stick is relative to (eased by 0x100 a tick while rig flag 1 is
clear). `Camera_Update` then runs **before** the objects, `Camera_Shake` adds to the rig after it, the objects' updates move
the player and place his weapon, `View_CollectCells` reads the camera, and `Game_Draw` applies the objects' physics.

The player's camera has the place of the MATRIX it follows at controller +0x44 (the player's own, object +0x14). In many play areas
its attributes (+0x64) hold 0x20 or 0x4000: a zone's own angles, where `Camera_ManualInput` is not run and the stick does nothing.

## Movement

`Player_Control` (0x80053BDC) runs `Player_Update` (0x8002135C) while play has the player: `g_GameMode` 0, actor +4 bit 2 and
+0x80 clear. `Player_ReadMovement` turns the left stick or the d-pad into a speed (actor +0x54, 0 to 0x7F) and a yaw (+0x50).
By the actor's flags (+0x10) the tick goes to climbing 0x4000000, falling 0x400000, pushing 0x10000000, the visor 0x8000000,
or `Player_Move` (0x8002221C), whose second argument is 1 while R1 (`ControlTable` +0x14) is down.

- A ramped speed above 0x7C runs (g_PlayerMoveBits bit 1); running never strafes. Actor +0x34 holds a tick's limits.
- `Player_Strafe` (0x80021FE0) turns the legs the way he moves, or against it when he moves away from the aim point, and sets
  Targeting flag 2, so `Player_AimSpine` (0x8001DF68) twists the torso all the way to the aim point. There is no side step
  animation. Its body speed is 0xC00; `g_PlayerRunSpeeds` (pairs of stick and speed) gives a run, up to 0x2904.
- `g_PlayerYaw` is the body yaw a tick starts from; `Player_Strafe` turns the legs by up to 0x400 at once, and stands still while
  it turns them further.
- Actions of the tick (actor +8): 0x10 run, 0x20 walk, 8 backwards, 0x40 turn, 0x2000 and 0x4000 the attacks;
  `Player_SelectAnimation` picks from them, at a rate that follows the body speed. The aim pose is up while `Targeting.active`.

- He can push (`Player_FindPush`) and climb (`Player_FindClimb`: polygons with attribute 0x8000000) only while `Targeting.active` is
  clear. He pushes or pulls by the stick against his own heading. Climbing starts at an edge or ladder ahead of him that his
  running direction is within 0x200 of.
- `Player_SelectAnimation` lists the tick's animations, 16 bytes each (id, speed at +4). What the arms do with a gun is one of them, from
  a table per weapon at 0x800D03FC: raised 0x3D standing and 0x3C running, 0x38 and 0x37 of them while `Targeting.active`; an attack is
  0x46 with a target and 0x41 without one standing, 0x45 running; 0x4E, 0x49 and 0x4D for the second one. Only 0x46 and 0x4E hold the
  gun up.
- `Player_UpdateSight` sends the light of his implant to the aim point while the targeting has one and is active or he has just fired. The spot
  where it ends is the effect at `PlayerState.sightSpot`; bit 0 of `Effect.flags` hides it.

## Targets

`Targeting` (player state +0x108) is rebuilt by `Targeting_Update` once a tick: flags 1 aim point set, 2 strafing, 4 target in
front, 0x40 kept. `Targeting_Draw` marks the target and shows its health. An object can be a target when +0x36 has bit 2 and
+0x37 is not negative. `Targeting_Target` (0x8006C3C4) gives the weapons the locked or found target, and none in the visor.

## Mounted guns

The gun's seat is an object of kind 0x14 (record +0x32) run by the mission's module (mission 5: 0x8013C940). When he uses it (bit 2 in its
state's +0x2C, which the use check sets) and no visor is up it keeps the player's place, stops him, sets state +8 bit 3 and calls `Visor_SetMode(2, gun)`, the gun being the
object its state's first word names, or the first one of kind 0x11. State +8 bits 0 to 3 keep him off it; a mission's script clears
bit 1. Triangle (control +0x2C), or his moving 40 units away, ends it.

`VisorAim_Update` turns the gun with the visor's crosshair, at most 56 pixels aside and 10 up or down, holds `g_VisorYaw` and
`g_VisorPitch` to the limits in the gun's state (`MountedGunState`), stores them there and speeds up its motor while they change.

## Shots

A weapon's second attack works only when its charge is full: `InventoryItem.charge` of the weapon's item at 0x1000. Each weapon's
actions are a table (`WeaponRecord.actions`); the check of the attacks is 0x8005476C.

A shot sets actor +0x18C to 0x5A; the gun stays raised until that has counted down.

`Weapon_Place` puts the weapon object in the hand, or in the visor aims it at the point under the crosshair with
`Matrix_LookAt`. The weapon object's state (+0xBC) starts with the muzzle, an SVECTOR in its own axes, where shots and the laser
leave; the visor aims the muzzle's line, not the hand's. Without a target every weapon fires along that object's matrix, except weapon 0, the blade, whose
wave (`Weapon_FireBeam`) goes along the player's body outside the visor. With one, the wave and the hit-scan weapons go to its centre, a grenade is
thrown at it, and a rocket (`Weapon_FireRocket`) is turned to it. The missile's record (0x800D9D4C; speed +0x18, turn per tick +0x1A)
gives a rocket no turn, so it flies straight; the five of the second attack (`Weapon_FireSalvo`, 0x800D9D70) turn 66 a tick after
`Targeting.locked`, or else after the targets in view (`Targeting.inViewCount`), one each. Shots trace with `World_Trace(from, to, 0, 0x4000400, 0,
player, hit)` and `Object_Trace(from, to, 0x548, 0, 0, player, hit)`; the camera with reject 0x40000020 and objects.
