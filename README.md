<p align="center">
  <img src="./icon.svg" width="128" height="128" alt="App icon">
</p>

<h1 align="center">Coin Master 訂單快遞攻略</h1>

<p align="center">
  讓玩家快速看懂「訂單快遞」玩法的教學網頁 · 大佬群CSL製作
</p>

---

## 內容

- **練習棋盤**：在頁面上直接合併試試看，體驗「合到剛好就停」與「合併無法退回」。
- **合併規則**：照菜單合併、不要一路合到最大、保留不同等級、倍率不要都開 8 倍。
- **衝刺任務**：右上角橘色車車的任務優先，任務外的訂單不累計進度。
- **訂單優先順序**：五星 / 四星 / 三星三個層級。
- **棋盤管理、生產線、隱藏格子解鎖、活動前後、卡關解法**。
- **多語系**：中文、English、Tiếng Việt、日本語、한국어、ไทย、Bahasa Indonesia、Español、Português。

## 使用方式

純靜態網頁，沒有建置流程。直接開啟 `index.html` 即可，也可以用本機伺服器：

```bash
python -m http.server 8000
```

然後開啟 <http://localhost:8000>，或部署到 GitHub Pages。

## 檔案結構

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 主頁面（HTML、CSS、JavaScript） |
| `i18n.js` | 9 種語言的介面文字；新增文字時每種語言都要加同一個 key |
| `icon.svg` | App icon / favicon |
| `manifest.webmanifest` | PWA 設定，讓網頁可加入主畫面 |
