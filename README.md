# AXIS Gallery — Hanging Planner 布展規劃

互動式布展規劃單頁網站。點平面圖的牆（或文字）→ 捲到對應立面 → 輸入畫作「高 × 寬 × 數量」→ 自動均分上牆、可拖曳微調 → 輸出印有 AXIS GALLERY 的 PDF（統計頁 + 各牆放樣座標）。**該 PDF 可拖回網頁繼續編輯**（狀態 JSON 內嵌於 PDF 附件 + Subject 雙備援；Subject 備援不含照片），另有 JSON 匯出/匯入保險。

每列畫作可選填**名稱**與**照片**（點列左側色塊上傳）：照片縮圖直接貼上牆面立面、跟著拖曳，PDF 立面與放樣表也會帶照片與名稱（CJK 名稱以 canvas 轉圖嵌入）。照片上傳時自動縮到長邊 640px JPEG，避免撐爆 localStorage 與 PDF。

每列畫作依尺寸**自動換算號數**（F 人物 / P 風景 / M 海景 / S 正方形，台灣畫廊沿用的日式畫布規格）：命中標準規格顯示 `F20`，單邊差 >1cm 但相對偏差 ≤15% 顯示 `≈F20`，比例更偏的標「非標準」且**不計入總號數**。各牆抬頭、頂端 pill、PDF 統計頁與各牆放樣表都帶號數，PDF 統計頁末列出**總號數**與 F/P/M/S 分項（PDF 內 `~` = 近似、`-` = 非標準）。號數為即時換算，不寫進 state，舊 PDF / JSON 匯入後一樣會算。

## 幾何（來自 260713 CAD 圖）

- 牆長（cm）：A=330 · B=425 · C=430 · D=400 · E=270 · F=320 · G=500；Column 1–6 每面寬 60（四根柱的六個預掛面）
- 立面（全面共用）：總高 323；0–22 Air Vent 帶；22–256 可掛區（高 234）；256–323 頂帶
- 尺寸輸入慣例：**高 × 寬**
- 垂直規則：展示區垂直置中（中心 139）/ 齊頂線（可設高度）；拖曳後自由，snap 0.5cm

## 本機預覽

```bash
# 於專案目錄下
python3 -m http.server 8788 --bind 127.0.0.1
# → http://127.0.0.1:8788/
```

## 檔案

- `index.html` — 全部邏輯（無 build step；分節 CONFIG / STATE / LAYOUT / DRAG / PDF-EXPORT / IMPORT）
- `assets/plan.png` — 平面圖底圖（源：Downloads/260713_布展畫作平面-設計平面圖 (2).pdf，qlmanage 3000px 轉檔+裁邊）
- `vendor/pdf-lib.min.js` — pdf-lib 1.17.1 UMD（vendored，可離線）
- `_dev/` — 開發用 spike（不部署）

## Hotspot 校正

網址加 `?calibrate=1` → 點平面圖會在 console 印出原圖像素座標，對照 `HOTSPOTS` 常數修改。

## 部署（GitHub Pages）

```bash
gh repo create axis-hang --public --source . --push
gh api repos/{owner}/axis-hang/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```
