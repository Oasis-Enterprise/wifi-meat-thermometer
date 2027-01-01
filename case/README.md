# Case files

Built around my exact parts. Check the measurements in the [main README](../README.md#case) before you print.

## print/

Ready-to-slice 3MF files, laid out for a 220 x 220 mm bed.

| File | Material | What's on it |
| --- | --- | --- |
| `test-piece.3mf` | PETG | Corner block, clamp piece and one ring. Print this first |
| `plate-1-petg.3mf` | PETG | Shell, back lid, board hold-down bar, yellow, green and red rings |
| `plate-2-petg.3mf` | PETG | Connector clamp, blue ring |
| `plate-3-tpu.3mf` | TPU | Gasket and four magnet caps (the caps are optional) |

The case is about 144 g of PETG and 5 g of TPU before supports.

Slicers sometimes drop imported settings, so check these:

- Shell: supports on, 4 walls, 20% infill
- Lid: 4 walls, 20% infill
- Connector clamp and hold-down bar: 4 walls, 40% infill

The rings share plates with other parts. For four colors, print each ring on its own in its filament.

## step/

Editable CAD files in mm. They open in Fusion, FreeCAD, Onshape and most other CAD programs. Use these to change the fit for your own boards.

There's one file per printed part, plus `full-assembly.step`, which shows everything in place, including simplified versions of the boards, jacks, magnets and screws.
