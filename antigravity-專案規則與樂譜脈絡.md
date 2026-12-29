# The Map Painter II — 和弦口琴 12/8 拍練習器 (Antigravity 專案脈絡與規則)

> 本檔案供 Google Antigravity（App / IDE / CLI）於工作區根目錄自動載入。修改任何程式碼或樂譜資料前，請先遵守下列架構原則與已校對的音樂事實。

## 1. 專案總覽

* **專案名稱**：The Map Painter II — 整合版真實音檔 × 多聲部伴奏 × 和弦口琴 12/8 拍練習器
* **樂曲資訊**：*The Map Painter II*（Wind），作曲：Jang LI，**12/8 拍**，原速 **`♩. = 65 BPM`**，總長 **57 小節**（`TOTAL_BARS = 57`）
* **主要目標樂器**：**和弦口琴（Chord Harmonica）** — 簡譜 `Chord` 聲部中的 `x` 代表短促和弦切音（或 Bar 56–57 的長音），`0` 代表休止/換氣
* **目前正式入口檔**：`map_painter_ii_unified.html`（可依需求改名為 `index.html`；其餘舊版 HTML 屬於歷史原型，無需搬移或維護）
* **本機搭配素材**（放在與 HTML 同一資料夾）：
  * `wind大合奏.mp3`：真實合奏伴奏音檔（網頁會自動嘗試載入 `./wind大合奏.mp3`，失敗時支援手動選檔或拖放）
  * `The Map Painter II_簡譜.pdf`：原譜 PDF（共 7 頁，供後續校對與轉錄 1st / 2nd / 3rd / Bass 旋律使用）

## 2. 技術架構與不可破壞的規則

1. **零建置單檔架構**：
   * 使用原生 HTML5 + JavaScript + Tailwind CSS CDN + Google Fonts（`Inter`、`Noto Sans TC`、`JetBrains Mono`）。
   * 除非使用者明確要求重構為 Vite / React 多檔專案，否則維持單一 HTML 檔案運作，確保本機雙擊或簡易靜態伺服器即可開啟。
2. **真實伴奏音檔（關鍵防呆）**：
   * `<audio id="audioElement">` **必須維持原生 HTML5 播放，絕對不要接上 `AudioContext.createMediaElementSource()`**，否則在 Chrome 本機 `file://` 協定下會因 CORS 限制被靜音。
   * 變速控制需雙向聯動倍率（`0.50x–1.50x`）與 BPM（`33–98 BPM`，基準 `BASE_BPM = 65`），並保留 `preservesPitch`（含 `mozPreservesPitch` / `webkitPreservesPitch`）設定。
3. **Web Audio API 合成聲部**：
   * `violin`（1st 主旋律）：sawtooth + \~5.5Hz vibrato LFO + body bandpass/lowpass + 弓弦起音包絡。
   * `piano`（2nd/3rd 鋼琴伴奏）：基頻 triangle + 2/3 倍泛音 sine + lowpass 衰減，支援 `full` / `arp` / `block` 三種織體。
   * `bass`（左手低音）：根音與五度低音支撐。
   * `chord`（和弦口琴參考音）：多組 sawtooth/triangle 微幅失諧 + lowpass 模擬溫暖簧片；Bar 56、57 單一 `x` 需延長播放整個小節。
   * `metro`（12/8 拍節拍器）：4 大拍為主拍，可切換八分細拍提示，並支援 4 大拍預備拍（Count-in）。
4. **介面與視覺設計規範**：
   * 全部 UI 文案使用**繁體中文**。
   * 禁止使用 `alert()` 或 `confirm()`。
   * 沿用設計色票：背景 `#FAF8F5`、卡片 `#FFFFFF`、邊框 `#E6E0D6` / `#D8D0C3`、主色深青 `#1F5F61`、強調暖橘 `#E07A3D`（文字 `#B85B24`）、小提琴酒紅 `#8B2635`、文字 `#1A2F30`。
   * 保持**雙小節同步檢視（一次顯示兩小節）**、**和弦置中對齊**、\*\*下個和弦預告（第 4 大拍閃爍「準備換和弦」）\*\*與 **Bar 1–57 時間軸 + A-B 鎖定循環**。
5. **資料保護**：
   * 未經使用者要求或重新核對原譜 PDF，**禁止擅自改動 `BAR_SPECS` 中的 `Chord` 節奏型與換和弦位置**，底下第 3 節紀錄的是已完成人工逐頁對譜的確認版本。

## 3. 已完成人工校對的 57 小節 Chord 資料

每小節 12/8 拍分為 **4 個大拍 × 6 個十六分音符格位 = 24 格**（index `0`–`23`）：

* **節奏範本**：

  * `R_REST`：全休止 `0 0 0 0 0 0`
  * `R_PICKUP`：過門 `0  0·  0·  0x0x0x`（格 19, 21, 23 打擊）
  * `R_STD`：標準密集型 `0 x xx  0x xxx | 0 x xx  0x xxx`
  * `R_VAR_A`：八分三拍型 `0 x x  0x xxx | 0 x x  0x xxx`
  * `R_MIX`：前疏後密混合型 `0 x x  0x xxx | 0 x xx  0x xxx`（對齊 Bar 25–26、44–50）
  * `R_DRIVE_A`：正拍推進型 A `x xxxx  0x xxx | x x xx  0x xxx`（Bar 31–32，拍 3 為 `x x xx`）
  * `R_DRIVE`：正拍推進型 B `x xxxx  0x xxx | x xxxx  0x xxx`（Bar 33–34）
  * `R_B35`：轉調切入 `x x  0x xxx | 0x x  0x xxx`（Bar 35）
  * `R_B37`：轉調變奏 `0  xx  0x xxx | 0 x x  0x xxx`（Bar 37）
  * `R_B39`：轉調推進 `0 x xx  0 x xx | 0 x xx  0x xxx`（Bar 39、41）
  * `R_B40`：轉調切分 `0 x xx  0 x xx | 0x xx  0x xxx`（Bar 40）
  * `R_B42`：轉調收束過門 `0 x xx  x xxxx | 0 xxx  0x0x0x`（Bar 42）
  * `R_B51`：漸弱過渡（`mp`）`0 x  0x  x | 0 x  0x xxx`（Bar 51）
  * `R_B52`：尾聲高潮 A `0 xxx  0x xxx | 0 xxx  0 xxx x`（Bar 52）
  * `R_B53`：尾聲高潮 B `0 xxx  0x xxx | 0 xxx  0x xxx`（Bar 53）
  * `R_B54`：尾聲高潮 C `0 xxx  0x xxx | 0 xxxx  0x xxx`（Bar 54）
  * `R_B55`：結尾過渡 `0 x xx  0x xxx | 0 x x  0 xxx x`（Bar 55，最後一個 `x`，即 index `23` / 第 24 格搶拍換 `G7`）
  * `R_SUSTAIN`：全小節長音 `x —  —  — —  —`（Bar 56–57，原譜附延長記號 `𝄐`）

* **Bar 1–57 和弦與節奏對照表**（已完整精準對照原譜 PDF 7 頁）：

  * Bar 1–11：`—`（全休止）| `R_REST`
  * Bar 12：`— / — / — / 過門` | `R_PICKUP`
  * Bar 13：`Em` | `R_STD`
  * Bar 14–16：`G` → `C` → `Em` | `R_VAR_A`
  * Bar 17–19：`Am` → `Em` → `C` | `R_VAR_A`
  * Bar 20：`Em` | `R_VAR_A`
  * Bar 21–22：`Am → Em` | `C → Em`（半小節換和弦）| `R_VAR_A`
  * Bar 23–24：`Am → Em` | `C → Dm`（半小節換和弦）| `R_VAR_A`
  * Bar 25：`Am` | `R_MIX`
  * Bar 26：`D°`（拍 1–2）→ `G`（拍 3）→ `G7`（拍 4）| `R_MIX`
  * Bar 27–30：`—`（即興段 Chord 全休止）| `R_REST`
  * Bar 31–32：`Am` → `Em` | `R_DRIVE_A`（拍 3 為 `x x xx`）
  * Bar 33–34：`C` → `Em` | `R_DRIVE`
  * Bar 35：`Fm` | `R_B35`
  * Bar 36：`Eb → Cm` | `R_STD`
  * Bar 37：`Fm` | `R_B37`
  * Bar 38：`Eb → Cm` | `R_STD`
  * Bar 39：`Fm` | `R_B39`
  * Bar 40：`Eb → Cm` | `R_B40`
  * Bar 41：`Fm` | `R_B39`
  * Bar 42：`Fm`（拍 1–2）→ `G`（拍 3）→ `G7`（拍 4）| `R_B42`
  * Bar 43：`Em` | `R_STD`
  * Bar 44–50：`G` → `C` → `Em` → `Am` → `Em` → `C` → `Em` | `R_MIX`
  * Bar 51：`Am`（`mp` 漸弱過渡）| `R_B51`
  * Bar 52：`Em` | `R_B52`
  * Bar 53：`C` | `R_B53`
  * Bar 54：`Em` | `R_B54`
  * Bar 55：`Am`，**第 24 格（index `23`，最後一個 `x`）搶拍 `G7`** | `R_B55`
  * Bar 56：`G7`（全小節長音，附延長記號 `𝄐`）| `R_SUSTAIN`
  * Bar 57：`C`（全小節長音收尾，附延長記號 `𝄐`）| `R_SUSTAIN`

* **和弦口琴理論補充**：

  * `D°` 為 D 減和弦（減七和弦組成音 `D - F - Ab - B`），等音互換為 **`F°` / `Ab°`（`G#°`）/ `B°`**，可減少 48 和弦口琴大幅度移位。

## 4. 已知限制與建議下一步（Backlog）

* **旋律轉錄尚未精細化**：目前合成聲部的 `mel1`（1st）與 `mel2`（2nd）使用和弦內音占位，若要精準合奏，請對照 `The Map Painter II_簡譜.pdf` 逐小節轉錄。
* **真實音檔對拍假設等速**：`barToAudioTime()` 目前假設整首 MP3 嚴格以 `65 BPM` 等速進行；若音檔前奏或中段有彈性速度（rubato），建議新增**逐小節對拍標記表（Beat Map / Tap Sync）**。
* **偏好設定記憶**：目前重新整理頁面會重置自訂的 24 格節奏編輯、Sync Offset 與混音音量，可加上 `localStorage` 持久化。
* **鍵盤快捷鍵**：可加上 `Space`（播放/暫停）、`← / →`（上/下兩小節）、`L`（切換 A-B 鎖定）。
* **清理舊註解**：已修正 HTML 內的 `Bar 1–57 時間軸` 註解，並完成 57 小節精準對譜更新。

## 5. 本機啟動與驗證方式

在終端機於專案根目錄執行任一靜態伺服器即可開啟（避免瀏覽器 `file://` 自動載入 `./wind大合奏.mp3` 的限制）：

```
python3 -m http.server 8000
```

開啟瀏覽器前往 `http://localhost:8000/map_painter_ii_unified.html` 驗收；驗收時請特別檢查：

1. Console 無任何 JavaScript `SyntaxError` 或未捕捉例外。
2. `Bar 1–57` 時間軸完整顯示，Bar 55 末格 `G7`、Bar 56 `G7` 長音、Bar 57 `C` 長音皆正確高亮與發聲。
3. 音檔變速滑桿（`0.50x–1.50x`）與 BPM（`33–98`）雙向聯動正常。