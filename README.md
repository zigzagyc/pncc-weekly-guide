> 🌐 **推薦直接打開在線圖文＋視頻教學網頁（手機 / 微信 / 電腦免登錄即看）：** [https://zigzagyc.github.io/pncc-weekly-guide/](https://zigzagyc.github.io/pncc-weekly-guide/)
> 📕 **直接下載 11 頁高清 PDF 手冊：** [PNCC_User_Guide.pdf](https://zigzagyc.github.io/pncc-weekly-guide/PNCC_User_Guide.pdf)
> 🎬 **直接觀看 / 下載 6 分鐘普通話教學視頻：** [PNCC_User_Guide_Walkthrough.mp4](https://zigzagyc.github.io/pncc-weekly-guide/PNCC_User_Guide_Walkthrough.mp4)

---

# 📖 PNCC 主日週報與敬拜 PPT 自動化系統 — 同工操作指南
### PNCC Weekly Bulletin (.docx) & Worship Slides (.pptx) — Step-by-Step Guide (English Google UI)

> **適用人群**：所有獲授權使用教會共享文件夾的 PNCC 同工（領會、敬拜、講員、報告行政、週報/PPT 生成同工）。  
> **需要電腦技術背景嗎？** **完全不需要！** 只要會用瀏覽器和自己的 Google (Gmail) 賬號點鼠標即可，電腦無需安裝任何軟件。  
> **界面說明**：本文檔中所有 Google Drive / Google Sheets / Colab 菜單與按鈕均以 **英文界面**為準。

---

## 🎯 系統整體流程一覽 (System Overview)

![系統整體流程一覽](screenshots/01_overview_workflow.png)

### 系統會自動幫同工處理好這些繁瑣工作
- 📖 **自動查詢繁體中文和合本聖經**並分頁排版（同工只需輸入章節如 `詩篇 103`，免複製粘貼）
- 🎵 **自動下載 1080p 高清 MP4 詩歌視頻**並內嵌進 PPT（教會現場斷網也能流暢播放）
- 🔊 **自動平衡所有詩歌音量**對齊「三一頌」（音控台同工不用每首歌反覆調音量）
- 🈷️ **100% 自動轉繁體中文**（表單裡填簡體中文也會自動轉成正體繁體）
- 🔒 **內置多人並發鎖保護 & 歷史版本備份 (`_revisions/`)**：多人同時操作不會寫壞文件，改錯別字重跑也不怕覆蓋舊檔
- ☁️ **支持每位授權同工用「自己的 Google 賬號」在線操作**，無需共用教會賬號密碼！

---

## ⏱️ 各步驟真實運行耗時預估 (Real-World PNCC Google Drive Timing Estimates)

> **基於 PNCC 教會 Google Drive 真實測速，讓同工心裡有數、不再擔心卡死！**

| 操作步驟 | 預估耗時 | 什麼標誌代表真正完成？ | 備註說明 |
| :--- | :---: | :--- | :--- |
| **步驟 0（一次性）**：添加快捷方式（及修改路徑） | **約 30 – 60 秒** | 在 `My Drive` 看到帶小箭頭的文件夾 | 每位同工只需做一次；放根目錄零修改 |
| **步驟 1**：生成當週 / 整月 4 份預填表單 | **約 30 – 45 秒** | 顯示 `✅ 已建立 4 份預填表單` | 建議每月初一次建完一整個月 |
| **步驟 2**：四組同工各自填寫淺黃色單元格 | **每組 2 – 5 分鐘** | 右上角顯示 `Saved to Drive` 後關閉標籤頁 | 可在 Drive 或 2 號腳本中一鍵打開填寫 |
| **步驟 3 前期**：運行 Colab 第 1 ＋ 第 2 步 | **約 45 – 65 秒** | 第 1 步顯示 `✅ 環境準備完成`，第 2 步打印路徑 | 同一瀏覽器標籤頁只需跑一次 |
| **步驟 3A**：🔍 檢查 4 份表單完整度 | **約 2 – 5 秒** | 列出四組 `✅ 完成` 或 `⚠️ 待補` 清單 | 生成前先檢查最省心 |
| **步驟 3B**：⚡ 生成快速審閱版（跳過視頻） | **約 15 – 30 秒** | 打印 `=== ✅ 生成完成與自動品質審核 ===` | 適合初次核對錯字、經文與排版 |
| **步驟 3C**：🎬 生成正式主日版（**本週首次**，3 首新歌） | **約 5 – 10 分鐘** | 打印 `=== ✅ 生成完成 ===` **＋ Drive 同步 30–60 秒** | 下載 3 首 1080p MP4＋平衡音量＋打包 ~200 MB（視網速偶爾可達 12 分鐘） |
| **步驟 3D**：🎬 改錯字後**重新生成正式版** | **約 1 – 2 分鐘** | 打印 `=== ✅ 生成完成 ===` **＋ Drive 同步 30 秒** | 複用 `video_cache/` 緩存免重抓，僅需重新打包與同步 |

---

## 🏛️ 給管理員的一次性共享配置 (Admin One-Time Sharing Setup)

![管理員一次性共享文件夾與 schedule.xlsx](screenshots/02_admin_share_folders.png)

### 需要共享哪些文件夾與文件？（包含 `schedule.xlsx`！）
1. **僅需填寫表單的四組同工**：
   - 右鍵點擊 `forms` 文件夾 → **`Share`** → 輸入同工 Gmail → 權限選 **`Editor`** → 勾選 **`Notify people`** → **`Send`**。
2. **負責生成週報與 PPT 的授權同工**：
   - 對 **`PNCC_Weekly_Auto`** 與 **`forms`** **兩個文件夾**分別右鍵 → **`Share`** → 權限都設為 **`Editor`**（必須為 `Editor`，Colab 才能把生成的 `.docx` / `.pptx` 與視頻緩存寫回雲盤）。
3. **📊 關於 `schedule.xlsx` 需要單獨分享嗎？**
   - **情況 A（默認推薦）**：如果 `schedule.xlsx` 放在 `PNCC_Weekly_Auto/` 文件夾內部，共享 `PNCC_Weekly_Auto` 時它會**自動繼承權限一起被共享**，無需單獨操作！
   - **情況 B（單獨存放 / 獨立在線 Google Sheet）**：如果服事總表放在 `PNCC_Weekly_Auto` 外面，或是獨立的在線 Google Sheet，**就必須額外將它 `Share` 給生成同工**（只讀取設 **`Viewer`** 即可，若需修改總表則設 **`Editor`**）。

### 🔒 關於 `cookies.txt` 與多人並發安全（必讀！）
- **需要每人自己準備一個 `cookies.txt` 嗎？不需要！**
  - 一般情況無需 cookies 即可正常下載 1080p；若 Colab IP 遇到 YouTube 驗證，只需管理員用**教會專用小號**導出**一份** `cookies.txt` 放在 `PNCC_Weekly_Auto/cookies.txt` 即可（⚠️ **切勿放入個人私人 Gmail 的 cookies**）。
  - 系統運行時會自動把 `cookies.txt` **複製到本機臨時目錄只讀使用**，絕不會寫回覆蓋共享原文件，多人同時使用不會寫壞！
- **多人同時點生成會不會互相寫壞文件 (corrupt)？不會！**
  - 系統已內置 **🔒 雲端生成鎖 (`.pncc_generate.lock.json`)** 與 **原子寫入保護**：若同工 A 正在生成，同工 B 點擊生成時會立刻看到提示「同工 A 正在生成（已運行 X 分 Y 秒），請稍等」；若對方中途意外關閉瀏覽器，15 分鐘後自動過期解鎖（也可在確認無人運行時勾選「🔓 強制解除殘留鎖定」）。

---

## ⭐ 步驟 0A（每位授權同工必做一次，約 30 秒）：添加快捷方式到 `My Drive`

![首次配置：從 Shared with me 添加快捷方式到 My Drive](screenshots/03_user_add_shortcut.png)

1. 用**您自己的 Google 賬號**登錄 [Google Drive (drive.google.com)](https://drive.google.com)。
2. 點擊左側菜單的 **`Shared with me`**。
3. 右鍵點擊 **`PNCC_Weekly_Auto`** → **`Organize`** → **`Add shortcut to Drive`** → 選擇 **`All locations` → `My Drive`** → **`Add`**。
4. 對 **`forms`**（以及單獨共享的 `schedule.xlsx`，若有）**重複完全相同的操作**。
5. 添加快捷方式**完全不佔用您的個人雲盤空間**，且與教會同工實時同步同一份文件！

---

## 📐 步驟 0B（詳細實例）：保存到自己 Google Drive 後，如何修改 Colab 目錄設置？

![保存到自己 Google Drive 後如何修改 Colab 目錄設置](screenshots/04_custom_folder_paths.png)

### 情況一（最省事，推薦！）：直接加在 `My Drive` 最外層根目錄
如果您的 `My Drive` 最外層能直接看到 `PNCC_Weekly_Auto` 和 `forms`，**1 號與 2 號腳本第 2 步的全部路徑一個字都不用改**，保持默認值直接運行即可！

### 情況二（常見實例）：把共享文件夾整理進了自己的子文件夾（例如 `My Drive > Church`）
**路徑轉換萬能公式：**
> Google Drive 看到的路徑：`My Drive > 文件夾A > 文件夾B`  
> 對應 Colab 填寫的路徑：`/content/drive/MyDrive/文件夾A/文件夾B`  
> *(⚠️ 注意 `MyDrive` 中間**沒有空格**，全部使用正斜槓 `/`！)*

**具體修改實例**（假設您將兩個快捷方式放進了 `My Drive > Church` 裡面，請在 Colab 第 2 步右側對應輸入框中修改）：

| Colab 第 2 步參數名 | 默認值（放在 My Drive 根目錄） | 修改實例（放在 `My Drive > Church` 裡） |
| :--- | :--- | :--- |
| `DRIVE_PROJECT_DIR`（代碼與模板） | `/content/drive/MyDrive/PNCC_Weekly_Auto` | `/content/drive/MyDrive/Church/PNCC_Weekly_Auto` |
| `FORMS_BASE_DIR`（四組表單目錄） | `/content/drive/MyDrive/forms/weekly worship forms` | `/content/drive/MyDrive/Church/forms/weekly worship forms` |
| `DESIGNATED_OUTPUT_DIR`（輸出目錄） | `/content/drive/MyDrive/PNCC_Weekly_Auto/output` | `/content/drive/MyDrive/Church/PNCC_Weekly_Auto/output` |
| `SCHEDULE_SOURCE`（服事總表） | `/content/drive/MyDrive/PNCC_Weekly_Auto/schedule.xlsx` | `/content/drive/MyDrive/Church/PNCC_Weekly_Auto/schedule.xlsx`<br>*(若總表是獨立在線 Google Sheet，可直接填 Sheet ID，如 `<您的_Google_Sheet_ID>`，無需路徑！)* |

### 🔥 不會拼路徑？用 Colab 零拼錯神技：`Copy path`！
1. 先點擊運行 **第 1 步**（掛載 Google Drive）。
2. 點擊 Colab **最左側邊欄的 `📁` (Files) 圖標** → 依次展開 `drive` → `MyDrive` → 找到您的文件夾（如 `PNCC_Weekly_Auto` 或 `weekly worship forms`）。
3. 點擊該文件夾右側的三個點 **`⋮`** → 點擊 **`Copy path`**。
4. 直接粘貼到第 2 步右側對應的輸入框中，100% 零拼錯！

---

## 📅 每週步驟 1（建議每月初一次做完，約 30–45 秒）：生成 4 份預填表單

![生成當週或整月 4 份預填分工表單](screenshots/05_step1_create_forms.png)

1. 打開 **`My Drive > PNCC_Weekly_Auto`**，雙擊 **`1_PNCC_Create_Weekly_Form_Colab.ipynb`**（或右鍵 → **`Open with` → `Google Colaboratory`**）。
2. 從上到下依次點擊第 **1 步 → 第 2 步 → 第 3 步** 的 **`▶`** 運行按鈕。
3. 在第 3 步建議直接點擊 **「📅 一次建立該月全部主日 (各4份)」**（10 秒建好整月！）。若總表臨時調班，更新 `schedule.xlsx` 後點擊黃色 **「🔄 僅同步總表」**，不會覆蓋已填內容！

---

## ✍️ 每週步驟 2（週一至週五，每組 2–5 分鐘）：四組同工各自填寫「淺黃色單元格」

![四組同工各自填寫淺黃色單元格](screenshots/06_step2_fill_four_forms.png)

打開 **`My Drive > forms > weekly worship forms > <主日日期>`**（或直接在 **2 號腳本第 3 步面板裡點按鈕一鍵打開**！），用 **Google Sheets** 在線只填寫**淺黃色單元格**，右上角出現 **`Saved to Drive`** 後關閉標籤頁即自動保存：
1. **`1_Worship_Hymns_<日期>.xlsx`**（領會 / 敬拜）：讀經章節（如 `馬太福音 1:1-17`）、詩歌名與 YouTube 鏈接。
2. **`2_Sermon_Communion_<日期>.xlsx`**（講員 / 牧師）：講道題目、證道經文（講員與聖餐同工已預填）。
3. **`3_Announcements_Attendance_Prayer_<日期>.xlsx`**（報告 / 行政 / 財務）：本週報告（不限條數，少於或多於 6 條均支持）、出席人數與奉獻。
4. **`4_Duty_Roster_Fellowships_<日期>.xlsx`**（總表自動預填）：100% 自動帶入，臨時調班時再微調姓名即可。

---

## 🚀 每週步驟 3（週五/週六）：一鍵生成主日週報 (`.docx`) 與敬拜 PPT (`.pptx`)

### 3A. 打開生成工具並通過 2 個標準 Google 授權彈窗（約 15–30 秒）

![打開生成工具與 Google 授權彈窗](screenshots/07_step3_open_colab_warnings.png)

1. 雙擊 **`2_PNCC_Generate_Docs_Colab.ipynb`**（若沒自動進 Colab，右鍵 → **`Open with` → `Google Colaboratory`**；沒有的話點 **`Connect more apps`** 搜索 `Colaboratory` 免費安裝一次）。
2. 兩個標準彈窗放心確認：
   - `Warning: This notebook was not authored by Google.` → 點 **`Run anyway`**
   - `Permit this notebook to access your Google Drive files?` → 點 **`Connect to Google Drive`** → 選自己賬號 → **`Continue`** → **`Allow`**

### 3B. 從上到下依次點擊第 1 步 → 第 2 步 → 第 3 步的 `▶` 運行鍵（約 45–65 秒）

![依次運行第 1 步、第 2 步、第 3 步](screenshots/08_step3_run_cells_1_2_3.png)

- **第 1 步（約 30–50 秒）**：掛載 Drive 並安裝環境，看到 `✅ 環境準備完成！`
- **第 2 步（約 5–15 秒）**：確認路徑（放根目錄免改；放子文件夾按步驟 0B 修改），點擊 `▶`（彈出權限點 **`Allow`**）。
- **第 3 步（約 2 秒）**：展開互動操作面板，默認自動選中本週主日 (`⭐ 本週主日`)！

### 3C. 切換表單目錄 · 一鍵打開表單填寫 · 點擊生成

![切換表單目錄、一鍵打開表單填寫與耗時預估](screenshots/09_step3_check_and_generate.png)

2 號腳本第 3 步面板現已集成全套一站式操作：
1. **📂 切換 `forms` 目錄**：可通過「快速選擇」下拉框或「表單目錄」輸入框 + **「📂 切換目錄並掃描」** 隨時切換不同表單文件夾。
2. **📝 直接打開本週表單在線填寫**：綠色卡片自動列出本週整個文件夾及 4 份表單按鈕，點擊即在新標籤頁直接進入 **Google Sheets** 填寫或修改，改完關掉標籤頁即可繼續！
3. **三個功能按鈕**：
   - 藍色 **`🔍 檢查 4 份表單完整度`**（約 2–5 秒）
   - 橘色 **`⚡ 生成快速審閱版（略過影片）`**（約 15–30 秒）
   - 綠色 **`🎬 生成正式主日版（含MP4影片）`**（**本週首次約 5–10 分鐘**；**改錯字重跑約 1–2 分鐘**）
   - ⚠️ **運行期間請勿關閉瀏覽器標籤頁**，務必等到黑框底部打印綠色的 **`=== ✅ 生成完成與自動品質審核 ===`**！

---

## ⬇️ 每週步驟 4：下載週報與 PPT，以及改錯字重跑

![到 output 文件夾下載文件與改錯字重跑](screenshots/10_step4_output_and_download.png)

1. 打開 **`My Drive > PNCC_Weekly_Auto > output`**，下載本週的 `NTW2026_xx_xx.docx`（~700 KB）與 `新城教會主日敬拜 2026-xx-xx.pptx`（~180–220 MB）。
2. **⏳ 還沒看到 `.pptx`？** Colab 打印 `✅ 生成完成` 後，Google Drive 網頁端需約 **30–60 秒**完成 200 MB 大文件同步，請稍等並按 `F5` / `⌘R` 刷新！
3. **教會現場播放**：右鍵 → **`Download`** 下載到電腦，用電腦端 **Microsoft PowerPoint** 打開播放（斷網照常放，勿用網頁版 Google Slides 播 200 MB 視頻）。
4. **改錯字重跑**：直接在 Colab 第 3 步點對應表單按鈕在線改好 → 再點一次 **`🎬 生成正式主日版`** → 約 **1–2 分鐘**出新版，舊版自動歸檔在 `_revisions/`！

---

## 🛠️ 運行耗時速查 & 常見問題 10 秒排查

![運行耗時總表與常見問題排查](screenshots/11_timing_and_troubleshooting.png)

1. **報錯「找不到項目文件夾」**：確認已在 `Shared with me` 添加快捷方式；若放進了子文件夾（如 `Church/`），按步驟 0B 用 Colab 左側 **`Copy path`** 粘貼到第 2 步！
2. **`output/` 裡只有 `.docx`、沒看到 `.pptx`**：確認 Colab 已打印 `✅ 生成完成`，等 **30–60 秒**後按 `F5` 刷新 Google Drive 頁面。
3. **讀經經文報錯**：確認格式為 `書卷名 章:節-節`（例如 `路加福音 10:25-37` 或整章 `詩篇 103`），多段經文用分號 `;` 隔開。
4. **顯示「🔒 系統鎖定中」**：表示另一位同工正在生成，請等對方完成再重試（若對方中途關閉頁面，15 分鐘自動解鎖，或確認沒人在跑後勾選「🔓 強制解除殘留鎖定」）。
5. **YouTube 提示 `Sign in to confirm you're not a bot`**：聯繫管理員更新教會專用 `cookies.txt` 到 `PNCC_Weekly_Auto/cookies.txt`，或把該首詩歌 `.mp4` 改名為歌名（如 `敬拜主.mp4`）拖進 `video_cache/` 再點生成即可！
