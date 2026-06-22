# CAD_IMPORT_PARSE

Revit 內「匯入的 DWG/DXF 底圖」標準讀取流程：先把匯入圖轉存成暫存 DXF，再用 netDxf 解析幾何與文字。

**這是一支共用的技術參考。** 每當任務需要從 Revit 的 `ImportInstance`（匯入或連結的 CAD 底圖）讀取線段、聚合線或文字內容時——不論是要建立樓層線、軸網、樑/柱標註，或任何「讀 CAD 底圖再生成 Revit 元素」的功能，無論用 PyRevit 或 C# Addin——都先讀這支技能，比照此流程辦理，不要自行發明讀取方式。

> **為什麼要轉 DXF？** 標準 Revit API 讀不到未炸開匯入圖裡的文字字串，`ImportInstance.Geometry` 也只給破碎的曲線。把匯入圖以 DXF 匯出後用 netDxf 解析，能穩定拿到「依圖層分類的 Line / LwPolyline / MText」以及它們的世界座標，且完全不更動專案模型（不需炸開、不受 Revit 一萬筆匯入元素上限影響）。

當使用者輸入 `CAD_IMPORT_PARSE` 或 `/cad_import_parse` 時，說明此流程；其他技能/開發任務則直接內嵌引用本流程。

---

## 流程總覽

```
A. 匯出 DXF（DXFExportOptions → 系統 temp）
B. 載入 netDxf（PyRevit 動態載 DLL／C# NuGet 參考）
C. 解析線段幾何（Line + LwPolyline，排除 Arc）→ 世界座標 mm → 英尺
D. 解析文字標籤（MText／Text）→ 世界座標 XY + 旋轉角
E. 清除暫存 DXF
```

每一步的參數（目標圖層、暫存檔名、單位）由呼叫端任務帶入。

---

## Step A：匯出 DXF

把目標 `ImportInstance`（或整個視圖）匯出成暫存 DXF。

```
DXFExportOptions:
  FileVersion  = R2010          # netDxf 對 R2010 相容性最佳
  LayerMapping = ByCategory
暫存路徑：系統 temp 目錄 / "_{TASK}TEMP.dxf"
          （{TASK} 由呼叫端命名，如 _BEAMTEMP.dxf、_LEVELTEMP.dxf、_GRIDTEMP.dxf，避免多功能互相覆蓋）
```

C# 範例：

```csharp
string tempDir  = System.IO.Path.GetTempPath();
string dxfName  = "_LEVELTEMP";                 // 不含副檔名
string dxfPath  = System.IO.Path.Combine(tempDir, dxfName + ".dxf");

var opts = new DXFExportOptions
{
    FileVersion  = ACADVersion.R2010,
    LayerMapping = "ByCategory",
};

// viewIds：通常傳目前視圖；只匯出含該匯入圖的視圖即可
document.Export(tempDir, dxfName, new List<ElementId> { activeView.Id }, opts);
```

> 只需匯出包含目標匯入圖的單一視圖，檔案越小解析越快。

---

## Step B：載入 netDxf

- **PyRevit 版**：執行期動態載入隨按鈕附帶的 `lib/netDxf.netstandard.dll`

  ```python
  import clr, os
  clr.AddReferenceToFileAndPath(os.path.join(SCRIPT_DIR, "lib", "netDxf.netstandard.dll"))
  from netDxf import DxfDocument
  doc = DxfDocument.Load(dxf_path)
  ```

- **C# Addin 版**：用 NuGet 直接參考 `netDxf`（套件名 `netDxf` 或 `netDxf.netstandard`），**省略動態載入**，直接：

  ```csharp
  using netDxf;
  using netDxf.Entities;
  DxfDocument dxf = DxfDocument.Load(dxfPath);
  ```

---

## Step C：解析線段幾何

從指定圖層讀取 `Line` 與 `LwPolyline`，**排除 Arc**（曲線軸線/樓層線不在此流程處理）。

座標換算鏈：

```
DXF 局部座標
  × InsertionPoint Transform（匯入圖在 Revit 中的插入點/旋轉）
  → 世界座標（單位：mm，因 DXF 通常以 mm 出圖）
  → 英尺：UnitUtils.ConvertToInternalUnits(mm, UnitTypeId.Millimeters)
```

要點：
- `LwPolyline` 需拆成各段頂點，逐段當線段處理。
- 若 DXF 出圖單位不是 mm，於此處統一換算（cm×10、m×1000）。
- `InsertionPoint Transform` 來自匯入圖的 `ImportInstance`；若匯入時無旋轉/位移，世界座標≈DXF 座標。

```csharp
foreach (var line in dxf.Entities.Lines)
{
    if (!targetLayers.Contains(line.Layer.Name)) continue;
    XYZ p0 = ToFeet(Transform(line.StartPoint));   // mm → ft
    XYZ p1 = ToFeet(Transform(line.EndPoint));
    // ... 收集線段
}
foreach (var pl in dxf.Entities.Polylines2D)        // LwPolyline
{
    if (!targetLayers.Contains(pl.Layer.Name)) continue;
    var verts = pl.Vertexes;                         // 逐段取頂點
    // ... 相鄰頂點組成線段，排除帶 bulge 的弧段
}
```

---

## Step D：解析文字標籤

從指定圖層讀取 `MText`（必要時也含 `Text`），記錄**世界座標 XY**與**旋轉角度**。

```csharp
foreach (var mt in dxf.Entities.MTexts)
{
    if (!targetLayers.Contains(mt.Layer.Name)) continue;
    XYZ pos     = ToFeet(Transform(mt.Position));    // 文字插入點 → 世界座標
    double rot  = mt.Rotation;                       // 度
    string value= mt.PlainText();                    // 去除格式碼的純文字
    // ... 收集 (value, pos.X, pos.Y, rot)
}
```

要點：
- 用 `PlainText()` 取純文字，去掉 MText 的格式控制碼（`\A1;`、`{\f...}` 等）。
- 文字定位用插入點 XY；垂直排序（如樓層由低到高、軸線由左到右）就靠這個座標。
- 需要把「文字內容」與「線段位置」配對時，用 XY 鄰近度比對。

---

## Step E：清除暫存

解析完成（或發生例外）後，刪除暫存 DXF，避免殘留。建議放 `finally`：

```csharp
try   { /* A–D */ }
finally
{
    if (System.IO.File.Exists(dxfPath)) System.IO.File.Delete(dxfPath);
    // netDxf 同時可能產生 .dwg 縮圖或 bak，視情況一併清除
}
```

---

## 注意事項

- **R2010 版本**：netDxf 對 `ACADVersion.R2010` 相容性最穩，匯出時固定用此版本。
- **排除 Arc**：本流程只處理直線型 Line / LwPolyline 直段；弧線軸網/曲線樓層另案處理。
- **單位**：DXF 多為 mm 出圖；最終一律經 `UnitUtils.ConvertToInternalUnits(..., UnitTypeId.Millimeters)` 進 Revit 英尺內部單位。
- **Transform**：務必套用匯入圖的插入點/旋轉 Transform，否則有位移或轉角的底圖會對不上。
- **暫存檔名**：依任務取不同 `_{TASK}TEMP.dxf`，避免並行功能互相覆蓋。
- **PyRevit vs C#**：唯一差異在 Step B 載入方式（動態載 DLL vs NuGet 參考），A/C/D/E 邏輯一致。
- **不更動模型**：本流程全程唯讀匯入圖、只在 temp 產檔，不炸開、不改專案，無 Revit 一萬筆匯入上限問題。
