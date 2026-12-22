# Code images — C-12: Final Resistance (USA `SCUS_946.66`)

| image | config | load | state |
|---|---|---|---|
| `SCUS_946.66` | `config/scus_946.66.yaml` | text at 0x80010000 from file offset 0x800, gp 0x800EFC10 | split; text to 0xAD694, data after it (boundaries splat's estimate, no rodata or bss split yet) |
| `RELOCS/GT.LVB` | none | relocated by `Module_Relocate` (0x800615F4) into the heap; measured at 0x8011F9BC..0x801239BC, entry blob + 0xA8 | no config: a relocatable module, split once its relocation table is read |

`Module_OpenGtLvb` (0x80059108) opens `RELOCS_GT_LVB`, allocates it, relocates it and calls its entry
(`docs/re-frontier.md`, runtime.module-load). Other `RELOCS/*.LVB` files on the disc are not yet listed.

## Mission modules

`Module_LoadMission` (0x80058BC4) reads a mission's module into a buffer kept in gp+0x29C (0x800EFEAC). The buffer
starts with the section count and one `{offset, code bytes, relocations}` per section; each section is relocated by
`Module_Relocate` and starts with pointers to its mission record, its object handler list and its action list, which
the loader copies into the resident tables. First street mission: buffer 0x8012C7B0, one section of 0x34384 bytes.

- `Cable_Draw(cable)` (0x801493B0 there, called from 0x80148630): projects the cable's points and draws one 0x2C quad
  per piece, its half width kept across the piece and halved at the joints. A piece is dropped when both ends lie left
  of 0, right of 512, above 0 or below 240, or when it is the one flag 0x10 (+0xE) names (+0x10). Cable: +4 points
  (SVECTOR), +0xC the last point's index, +0x1C its kind: +0x1A half width, +0x1C texture (an index into the
  world texture table).
- 0x801426xx, a line drawer of the same module, drops a piece the same way: both ends outside 0..512 by 0..240.
