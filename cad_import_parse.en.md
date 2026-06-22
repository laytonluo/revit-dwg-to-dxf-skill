# CAD_IMPORT_PARSE

Standard workflow for reading an **imported DWG/DXF underlay** inside Revit: export the import to a temporary DXF, then parse geometry and text with netDxf.

**This is a shared technical reference.** Whenever a task needs to read lines, polylines, or text content from a Revit `ImportInstance` (an imported or linked CAD underlay) — whether to create levels, grids, beam/column annotations, or any "read CAD underlay then generate Revit elements" feature, in PyRevit or a C# Add-in — read this skill first and follow this workflow. Do not invent your own extraction method.

> **Why convert to DXF?** The stock Revit API cannot read text strings out of an un-exploded import, and `ImportInstance.Geometry` only yields fragmented curves. Exporting the import to DXF and parsing it with netDxf reliably gives you "Line / LwPolyline / MText classified by layer" plus their world coordinates — without modifying the project model (no exploding, not subject to Revit's 10,000-element import limit).

When the user types `CAD_IMPORT_PARSE` or `/cad_import_parse`, explain this workflow; other skills / dev tasks embed and reference it directly.

---

## Overview

```
A. Export DXF (DXFExportOptions → system temp)
B. Load netDxf (PyRevit: dynamic DLL load / C#: NuGet reference)
C. Parse line geometry (Line + LwPolyline, exclude Arc) → world mm → feet
D. Parse text labels (MText / Text) → world XY + rotation
E. Clean up the temp DXF
```

Per-step parameters (target layers, temp filename, units) are supplied by the calling task.

---

## Step A: Export DXF

Export the target `ImportInstance` (or the whole view) to a temporary DXF.

```
DXFExportOptions:
  FileVersion  = R2010          # netDxf is most compatible with R2010
  LayerMapping = ByCategory
Temp path: system temp dir / "_{TASK}TEMP.dxf"
           ({TASK} named by the caller, e.g. _BEAMTEMP.dxf, _LEVELTEMP.dxf, _GRIDTEMP.dxf,
            so concurrent features don't overwrite each other)
```

C# example:

```csharp
string tempDir  = System.IO.Path.GetTempPath();
string dxfName  = "_LEVELTEMP";                 // without extension
string dxfPath  = System.IO.Path.Combine(tempDir, dxfName + ".dxf");

var opts = new DXFExportOptions
{
    FileVersion  = ACADVersion.R2010,
    LayerMapping = "ByCategory",
};

// viewIds: usually the current view; only the view containing the import is needed
document.Export(tempDir, dxfName, new List<ElementId> { activeView.Id }, opts);
```

> Export only the single view containing the target import — smaller file, faster parse.

---

## Step B: Load netDxf

- **PyRevit**: dynamically load `lib/netDxf.netstandard.dll` shipped with the button

  ```python
  import clr, os
  clr.AddReferenceToFileAndPath(os.path.join(SCRIPT_DIR, "lib", "netDxf.netstandard.dll"))
  from netDxf import DxfDocument
  doc = DxfDocument.Load(dxf_path)
  ```

- **C# Add-in**: reference `netDxf` via NuGet (package `netDxf` or `netDxf.netstandard`), **skip dynamic loading**:

  ```csharp
  using netDxf;
  using netDxf.Entities;
  DxfDocument dxf = DxfDocument.Load(dxfPath);
  ```

---

## Step C: Parse line geometry

Read `Line` and `LwPolyline` from the target layers, **excluding Arc** (curved grids/levels are out of scope here).

Coordinate conversion chain:

```
DXF local coords
  × InsertionPoint Transform (the import's insertion point/rotation in Revit)
  → world coords (unit: mm, since DXF is usually drawn in mm)
  → feet: UnitUtils.ConvertToInternalUnits(mm, UnitTypeId.Millimeters)
```

Key points:
- Split each `LwPolyline` into vertex segments and process each segment as a line.
- If the DXF drawing unit is not mm, normalize here (cm×10, m×1000).
- The `InsertionPoint Transform` comes from the import's `ImportInstance`; with no rotation/offset, world coords ≈ DXF coords.

```csharp
foreach (var line in dxf.Entities.Lines)
{
    if (!targetLayers.Contains(line.Layer.Name)) continue;
    XYZ p0 = ToFeet(Transform(line.StartPoint));   // mm → ft
    XYZ p1 = ToFeet(Transform(line.EndPoint));
    // ... collect segment
}
foreach (var pl in dxf.Entities.Polylines2D)        // LwPolyline
{
    if (!targetLayers.Contains(pl.Layer.Name)) continue;
    var verts = pl.Vertexes;                         // walk vertices
    // ... adjacent vertices form segments; skip bulge (arc) segments
}
```

---

## Step D: Parse text labels

Read `MText` (and `Text` if needed) from the target layers, recording **world XY** and **rotation**.

```csharp
foreach (var mt in dxf.Entities.MTexts)
{
    if (!targetLayers.Contains(mt.Layer.Name)) continue;
    XYZ pos     = ToFeet(Transform(mt.Position));    // text insertion point → world
    double rot  = mt.Rotation;                       // degrees
    string value= mt.PlainText();                    // formatting codes stripped
    // ... collect (value, pos.X, pos.Y, rot)
}
```

Key points:
- Use `PlainText()` to strip MText format codes (`\A1;`, `{\f...}`, etc.).
- Use the insertion-point XY for ordering (levels low→high, grids left→right).
- To pair "text content" with "line position", match by XY proximity.

---

## Step C–D deep read: recurse into blocks and attributes (mandatory)

> **Hard-won lesson**: CAD level marks, grid bubbles, etc. are usually **nested inside blocks (INSERT)** or stored as **block ATTRIBUTES (ATTRIB)**. Reading only `doc.Entities.Texts / .MTexts` (top level) finds **no text at all** — a blank preview. This is exactly why the original Dynamo graph needed Bimorph's `CADTextData.FromLayers` (which recurses into blocks). With plain netDxf you must recurse into each INSERT's block definition, read its Attributes, and transform positions to world space.

### Verified netDxf 3.0.1 API
- Top level: `doc.Entities.Texts` / `.MTexts` / `.Inserts`
- Attributes: `Insert.Attributes` (`netDxf.Collections.AttributeCollection`) → `Attribute.Value` / `.Tag` / `.Position` / `.Layer`
- Inside blocks: `Insert.Block.Entities` (`EntityCollection`, holds `Text` / `MText` / nested `Insert`)
- Transform: `Insert.GetTransformation()` → `Matrix3`; `Insert.Position` → `Vector3`; `Insert.Block.Origin` → `Vector3`
- Ops: `Matrix3 * Vector3`, `Vector3 +/-`, `Matrix3.Identity`; `MText.PlainText()` strips format codes

### World-coordinate transform
For a point with local coords `p` inside some Insert's block:
```
world = T + M * p
```
On entering a child Insert, update the accumulated transform (M, T):
```
M' = M * ins.GetTransformation()
T' = T + M * ins.Position − M' * ins.Block.Origin
```
- Top level: `M = Matrix3.Identity`, `T = Vector3.Zero`
- Attributes (ATTRIB) live in the **containing** coordinate system (the M,T before descending): `world = T + M * attr.Position`

### Recursion skeleton (C#, compiles)
```csharp
void Walk(Insert ins, Matrix3 m, Vector3 t, List<CadText> outList)
{
    foreach (var attr in ins.Attributes)                       // attributes: containing space
        Emit(outList, attr.Value, attr.Position, attr.Layer.Name, "ATTRIB", m, t);

    Matrix3 cm = m * ins.GetTransformation();                  // child transform
    Vector3 ct = t + m * ins.Position - cm * ins.Block.Origin;

    foreach (EntityObject e in ins.Block.Entities)
    {
        switch (e)
        {
            case Text txt:  Emit(outList, txt.Value,       txt.Position, txt.Layer.Name, "TEXT",  cm, ct); break;
            case MText mtx: Emit(outList, mtx.PlainText(), mtx.Position, mtx.Layer.Name, "MTEXT", cm, ct); break;
            case Insert ch: Walk(ch, cm, ct, outList); break;          // nested, any depth
        }
    }
}
```
Run `doc.Entities.Texts/.MTexts` first (identity transform), then call `Walk(ins, Matrix3.Identity, Vector3.Zero, …)` for each `doc.Entities.Inserts`. **Filter by layer at the leaf** (each text's own `.Layer`), so text nested in a block but on layer `A-LEVEL` is still picked up.

### Diagnostics
When nothing is found, first list "text count per layer (including inside blocks)" — it immediately shows whether the text was read and on which layers, instead of guessing.

---

## Step E: Clean up

After parsing (or on exception), delete the temp DXF so nothing lingers. Prefer `finally`:

```csharp
try   { /* A–D */ }
finally
{
    if (System.IO.File.Exists(dxfPath)) System.IO.File.Delete(dxfPath);
    // netDxf may also emit a .dwg thumbnail or .bak — clean those too if present
}
```

---

## Notes

- **R2010 version**: netDxf is most stable against `ACADVersion.R2010`; always export with it.
- **Exclude Arc**: this workflow handles only straight Line / LwPolyline segments; curved grids/levels are handled separately.
- **Units**: DXF is usually drawn in mm; always finish through `UnitUtils.ConvertToInternalUnits(..., UnitTypeId.Millimeters)` into Revit feet.
- **Transform**: always apply the import's insertion/rotation transform, or an offset/rotated underlay won't line up.
- **Temp filename**: use a distinct `_{TASK}TEMP.dxf` per task to avoid concurrent features overwriting each other.
- **PyRevit vs C#**: the only difference is Step B's loading mechanism (dynamic DLL vs NuGet reference); A/C/D/E logic is identical.
- **No model changes**: the whole workflow only reads the import and writes to temp — no exploding, no project edits, no Revit 10,000-element import limit.
