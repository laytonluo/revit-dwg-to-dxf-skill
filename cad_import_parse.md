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

## Step C–D 補強：遞迴掃描圖塊與屬性（必做）

> **血淚教訓**：CAD 的樓層標、軸號等文字，**常包在圖塊（INSERT）內**，或是**圖塊屬性（ATTRIB）**。
> 只讀 `doc.Entities.Texts / .MTexts`（最上層）會「**完全掃不到任何文字**」，預覽一片空白。
> 這正是原本 Dynamo 流程要用 Bimorph `CADTextData.FromLayers`（能遞迴讀圖塊內文字）的原因。
> 純 netDxf 要自己遞迴進每個 INSERT 的 Block 定義 + 讀 Attributes，並把座標轉到世界座標。

### 已驗證的 netDxf 3.0.1 API
- 最上層：`doc.Entities.Texts` / `.MTexts` / `.Inserts`
- 屬性：`Insert.Attributes`（`netDxf.Collections.AttributeCollection`）→ `Attribute.Value` / `.Tag` / `.Position` / `.Layer`
- 圖塊內：`Insert.Block.Entities`（`EntityCollection`，含 `Text` / `MText` / 巢狀 `Insert`）
- 轉換：`Insert.GetTransformation()` → `Matrix3`；`Insert.Position` → `Vector3`；`Insert.Block.Origin` → `Vector3`
- 運算：`Matrix3 * Vector3`、`Vector3 +/-`、`Matrix3.Identity` 皆可用；`MText.PlainText()` 去格式碼

### 世界座標轉換公式
對「包在某 Insert 的 Block 內、局部座標 p」的點：
```
world = T + M * p
```
進入子 Insert 時更新累積轉換 (M, T)：
```
M' = M * ins.GetTransformation()
T' = T + M * ins.Position − M' * ins.Block.Origin
```
- 最上層：`M = Matrix3.Identity`、`T = Vector3.Zero`
- 屬性（ATTRIB）放在「**容器**」座標系（進入子 Insert 之前的 M,T）：`world = T + M * attr.Position`

### 遞迴骨架（C#，已實證可編譯）
```csharp
void Walk(Insert ins, Matrix3 m, Vector3 t, List<CadText> outList)
{
    foreach (var attr in ins.Attributes)                       // 屬性：容器座標
        Emit(outList, attr.Value, attr.Position, attr.Layer.Name, "ATTRIB", m, t);

    Matrix3 cm = m * ins.GetTransformation();                  // 子轉換
    Vector3 ct = t + m * ins.Position - cm * ins.Block.Origin;

    foreach (EntityObject e in ins.Block.Entities)
    {
        switch (e)
        {
            case Text txt:   Emit(outList, txt.Value,        txt.Position, txt.Layer.Name, "TEXT",  cm, ct); break;
            case MText mtx:  Emit(outList, mtx.PlainText(),  mtx.Position, mtx.Layer.Name, "MTEXT", cm, ct); break;
            case Insert ch:  Walk(ch, cm, ct, outList);  break;            // 巢狀，任意深度
        }
    }
}
void Emit(List<CadText> o, string v, Vector3 p, string layer, string src, Matrix3 m, Vector3 t)
    => o.Add(new CadText { Value = (v ?? "").Trim(), X = (t + m*p).X, Y = (t + m*p).Y, Layer = layer, Source = src });
```
最上層先跑 `doc.Entities.Texts/.MTexts`（identity 轉換），再對每個 `doc.Entities.Inserts` 呼叫 `Walk(ins, Matrix3.Identity, Vector3.Zero, …)`。**圖層過濾在葉節點做**（用各文字自己的 `.Layer`），這樣巢狀在圖塊裡、但圖層為 `A-LEVEL` 的文字也能被正確篩出。

### 診斷
掃不到資料時，先列出「各圖層文字數（含圖塊內）」——能立刻看出文字是否被讀到、落在哪些圖層，避免盲猜。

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
