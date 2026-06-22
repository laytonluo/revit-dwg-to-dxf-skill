# revit-dwg-to-dxf-skill

A reusable [Claude Code](https://claude.com/claude-code) skill for reading an **imported DWG/DXF underlay inside Revit** by exporting it to a temporary DXF and parsing geometry + text with [netDxf](https://github.com/haplokromite/netDxf).

> 中文說明見下方 [中文](#中文)。

## Why

The stock Revit API **cannot read text strings out of an un-exploded CAD import**, and `ImportInstance.Geometry` only returns fragmented curves. The reliable, non-destructive approach is:

1. Export the import to a temporary DXF (`DXFExportOptions`, `R2010`, `ByCategory`).
2. Parse it with netDxf to get **Line / LwPolyline / MText classified by layer**, with world coordinates.
3. Convert world mm → Revit feet via `UnitUtils.ConvertToInternalUnits`.
4. Delete the temp file.

This never explodes the import, never edits the project, and isn't subject to Revit's 10,000-element import limit. Use it as the shared foundation for any "read CAD underlay → generate Revit elements" feature (levels, grids, beam/column annotations), in **PyRevit** or a **C# Add-in**.

## Install

This skill is a slash command. Copy the skill file into your Claude commands directory and rename it so the trigger matches:

```bash
# Chinese (default working version)
cp cad_import_parse.md ~/.claude/commands/cad_import_parse.md

# or English
cp cad_import_parse.en.md ~/.claude/commands/cad_import_parse.md
```

On Windows the path is `%USERPROFILE%\.claude\commands\`.

## Use

- Type `/cad_import_parse` to have Claude explain the full A–E workflow, **or**
- Just describe a task like *"read the level layer from this imported CAD and create Revit levels"* — the skill is written to trigger automatically whenever you work with imported DWG/DXF geometry or text in Revit.

## Workflow (A–E)

| Step | What |
|------|------|
| **A** | Export DXF (`DXFExportOptions` → system temp, `R2010`, `ByCategory`) |
| **B** | Load netDxf (PyRevit: dynamic DLL load / C#: NuGet reference) |
| **C** | Parse line geometry (`Line` + `LwPolyline`, exclude `Arc`) → world mm → feet |
| **D** | Parse text labels (`MText` / `Text`) → world XY + rotation |
| **E** | Clean up the temp DXF (in `finally`) |

Full details, code samples, and gotchas are in [`cad_import_parse.en.md`](cad_import_parse.en.md).

## Files

- [`cad_import_parse.en.md`](cad_import_parse.en.md) — the skill (English)
- [`cad_import_parse.md`](cad_import_parse.md) — the skill (繁體中文)
- [`LICENSE`](LICENSE) — MIT

## License

MIT © laytonluo

---

## 中文

一支可重用的 Claude Code 技能：把 Revit 內**匯入的 DWG/DXF 底圖**轉存成暫存 DXF，再用 netDxf 解析幾何與文字。

**為什麼這樣做**：標準 Revit API 讀不到未炸開匯入圖裡的文字字串，`ImportInstance.Geometry` 也只給破碎曲線。穩定又不破壞模型的做法是匯出暫存 DXF → netDxf 解析「依圖層分類的 Line / LwPolyline / MText」→ mm 換算成 Revit 英尺 → 刪暫存。全程不炸開、不改專案，也不受 Revit 一萬筆匯入上限影響。

**安裝**：把 `cad_import_parse.md` 複製到 `~/.claude/commands/`（Windows 為 `%USERPROFILE%\.claude\commands\`）。

**使用**：輸入 `/cad_import_parse` 讓 Claude 說明完整 A–E 流程；或直接描述「讀這張匯入 CAD 的樓層圖層來建 Revit 樓層」之類任務，技能會自動觸發。

完整流程與程式碼範例見 [`cad_import_parse.md`](cad_import_parse.md)。
