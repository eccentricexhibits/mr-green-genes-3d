# Mr. Green Genes: 3D Builds design

A poseable version of Mr. Green Genes, made in 3D Builds. His head turns, nods and tilts, his olive eyes look around, and his eyebrows, jaw and hat move. His back can be switched between the real sculpture's back, with the tape showing, and a finished one with beans all round.

This is a separate model from the Blender one in the [`Blender`](../Blender) folder. It is a backup of the design, copied on 2026-12-31.

## What's here

Everything is in `project/`, with the same names as in the original design.

| File | What it is |
| --- | --- |
| `main.asm.txt` | The whole model: how the parts are joined and how far each joint moves |
| `*.part.txt` | Each part's colours, weight and joint positions |
| `*.stl.txt` | The shapes: 122 of them, 674,410 triangles in all |
| `try_it.tab.txt` | The "Try it" tab, where he guards his vegetable patch |
| `design.mesh.txt`, `preview.mesh.txt` | The built model and its small preview |
| `design.json`, `change.json`, `manifest.txt` | Title, units and latest change note |

To restore the design, put these files back in the `project/` folder of a 3D Builds design.

## Opening a shape in another 3D program

The `.stl.txt` files are ordinary STL files stored as base64 text. To turn one back into an STL on a Mac or Linux computer:

```
base64 -d < project/melon_rind.stl.txt > melon_rind.stl
```

STL holds the shape only. The colours are in the matching `.part.txt` files.
