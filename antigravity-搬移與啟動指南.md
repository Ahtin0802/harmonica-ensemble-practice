# 搬移《The Map Painter II》練習器到 Google Antigravity

這份指南協助你把原本在對話環境中的專案完整搬進 **Google Antigravity**（App、IDE 或 CLI），並保留所有已校對的 57 小節和弦口琴樂譜規則與真實伴奏音檔整合。

## 1. 需要搬移的檔案清單

你只需要保留**最新整合版 HTML**，再加上本機素材與這兩份文件即可（先前生成的 `rhythm_12_8.html`、`map_painter_ii_audio_sync.html` 等早期單功能版本都可以不用帶過去）：

```
map-painter-ii-harmonica/
├── map_painter_ii_unified.html      # 主程式（建議亦可複製改名為 index.html）
├── AGENTS.md                        # Antigravity 自動載入的專案規則與 57 小節樂譜資料
├── README.md                        # 本搬移與啟動說明
├── wind大合奏.mp3                   # 你電腦裡的真實伴奏音檔（需確認檔名完全一致）
└── The Map Painter II_簡譜.pdf      # 原始 7 頁簡譜 PDF（供後續精修旋律與查閱）
```

> **注意**：`wind大合奏.mp3` 與 PDF 需由你從本機資料夾直接放進這個專案目錄，確認檔名維持 `wind大合奏.mp3`，網頁開啟後才會自動載入。

## 2. 開啟 Google Antigravity 的方式

你可以依習慣選擇任一入口開啟同一個 `map-painter-ii-harmonica/` 資料夾：

* **Antigravity App（桌面指揮中心）**：建立或開啟專案 → 加入本機資料夾 `map-painter-ii-harmonica/`。
* **Antigravity IDE（獨立編輯器）**：選擇 `File > Open Folder...` 開啟 `map-painter-ii-harmonica/`，即可在右側 Agent 面板對話並直接改檔。
* **Antigravity CLI（`agy`）**：在該資料夾內打開終端機執行 `agy`（或使用 VS Code / JetBrains 的 Antigravity 擴充功能直接開啟該資料夾）。

> 專案根目錄的 `AGENTS.md` 會被 Antigravity 自動探索並注入對話脈絡，不必再貼回過去的長串聊天紀錄。

## 3. 本機預覽（讓自動載入 MP3 最穩定）

直接雙擊 HTML 有時會受限於瀏覽器的 `file://` 安全規則，建議在 Antigravity 終端機啟動輕量本機伺服器：

```
python3 -m http.server 8000
```

接著在瀏覽器打開 `http://localhost:8000/map_painter_ii_unified.html`（若改名為 `index.html` 則直接開 `http://localhost:8000/`），即可穩定自動載入 `./wind大合奏.mp3` 並使用即時變速與拖曳進度條。

## 4. 若之後要上傳 GitHub 或部署到網路

如果計畫用 `git init` 搭配 GitHub / Vercel / Netlify，或啟用 Antigravity 的 Remote Agents，請先注意**音檔與樂譜的版權與檔案大小**：建議新增 `.gitignore` 避免誤把私人音檔或完整 PDF 推到公開儲存庫：

```
# 若儲存庫設為公開，建議忽略音檔與原始簡譜 PDF
*.mp3
*.wav
*.pdf
.DS_Store
```

## 5. 搬過去後第一句可以直接貼給 Antigravity 的提示詞

打開資料夾後，把這段話貼給 Antigravity Agent，就能立刻進入開發狀態：

```
請先閱讀 AGENTS.md 並檢查 map_painter_ii_unified.html 的結構，幫我確認專案沒有語法錯誤，再幫我啟動本機測試伺服器讓我預覽。接著我想先優化：【這裡填你最想加的功能，例如：加上空白鍵播放快捷鍵 / 記住我的 Offset 與混音設定 / 依 wind大合奏.mp3 製作逐小節對拍標記】。
```