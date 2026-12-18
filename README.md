# DHDMaterial為github上的檔案資料，包括以下資料

- xml 裡存放禁咒治療相關的 XML 標記檔（醫療與非醫療標記合併），依每個檔案 `<text>` 的 `source` 屬性分冊存放：
  - T04、T14、T18、T19：檔案直接放在冊資料夾下，例如 `xml/T18/dhdmtr0003.xml`
  - T20、T21：檔案較多，再依經號分子目錄，例如 `xml/T20/T20n1092/dhdmtr0454.xml`
  - `xml/dhd.rnc`：XML 標記檔的 RELAX NG schema（各檔開頭的 `<?xml-model href="dhd.rnc"?>` 未改，驗證時請指定此檔）
- MantraSutraInfo.xls 禁咒治療經文段落與其經號對應表
  - `MantraSutraInfo.xls`：禁咒治療醫療經文段落經號對應表。
  - `MantraSutraInfo2.xls`：非醫療經文段落經號對應表。
  - `MantraSutraInfo經號對應表26-12-17.xlsx`：近期重新整理之經號對應表。
- error.log 記錄禁咒治療相關資料更新錯誤回報
- README.md 說明檔
