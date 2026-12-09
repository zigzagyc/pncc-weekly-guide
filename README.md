> 🌐 **全部角色指南總入口（手機／個人微信／電腦免登錄即看）：** [https://zigzagyc.github.io/pncc-weekly-guide/](https://zigzagyc.github.io/pncc-weekly-guide/)
> 📕 **下載完整 13 頁高清 PDF 手冊：** [PNCC_User_Guide.pdf](https://zigzagyc.github.io/pncc-weekly-guide/PNCC_User_Guide.pdf)
> 🎬 **觀看 / 下載 8 分 07 秒完整普通話教學視頻：** [PNCC_User_Guide_Walkthrough.mp4](https://zigzagyc.github.io/pncc-weekly-guide/PNCC_User_Guide_Walkthrough.mp4)

### 🎯 按角色快速選擇專屬指南與短片（不用看整本，1–4 分鐘快速上手！）

| 角色 | 在線圖文＋短片 | 專屬普通話短片 | 專屬 PDF |
| :--- | :---: | :---: | :---: |
| 📝 **填表同工**（領會／講員／報告／執事） | [開啟](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_forms.html) | [1 分 01 秒 MP4](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_forms.mp4) | [PDF](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_forms.pdf) |
| 📅 **排班／建表同工**（1 號腳本） | [開啟](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_schedule_prep.html) | [1 分 33 秒 MP4](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_schedule_prep.mp4) | [PDF](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_schedule_prep.pdf) |
| 🎬 **週報／PPT／社群／網站生成**（2 號腳本） | [開啟](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_docs_ppt.html) | [4 分 10 秒 MP4](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_docs_ppt.mp4) | [PDF](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_docs_ppt.pdf) |
| 🔴 **影音 YouTube 直播同工**（3 號腳本） | [開啟](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_youtube_live.html) | [1 分 28 秒 MP4](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_youtube_live.mp4) | [PDF](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_youtube_live.pdf) |
| 🛡️ **管理員與多角色總控台**（0 號 5 分頁總控台） | [開啟](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_admin.html) | [2 分 53 秒 MP4](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_admin.mp4) | [PDF](https://zigzagyc.github.io/pncc-weekly-guide/guides/guide_admin.pdf) |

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
- 🔒 **內置多人並發鎖保護 & 歷史版本備份 (`output/_history/`)**：多人同時操作不會寫壞文件，所有正式輸出覆蓋前自動備份至 `_history/`，改錯別字重跑也能一鍵還原；並支援 `PNCC_Weekly_Auto/` 唯讀保護 (Viewer) 防止誤刪模板或程式碼
- 🎛️ **多角色一體化總控台 (`PNCC_Admin/0_PNCC_All_In_One_Colab.ipynb`)**：給多權限核心同工與管理員 1 個分頁搞定建表＋生成＋YouTube 直播＋同工權限矩陣與歡迎信＋歷史文件清理／歸檔／轉移！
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
| **步驟 5**：🌐 教會網站複製貼上文字產生 | **約 15 – 30 秒** | 顯示「✅ 已產生教會網站複製貼上文字」 | 全選複製貼到主頁＋「崇拜」頁兩處並手動發布 |
| **步驟 6**：🔴 3 號腳本自動建立 YouTube 直播 | **約 30 秒** | 顯示 `🎉 教會 YouTube 直播已建立完成！` | 複用上週 OBS 推流設定並自動帶入微信／LINE 文案 |

---

## 🏛️ 給管理員的一次性分層共享配置 (Admin One-Time Layered Setup)

![管理員一次性分層共享配置](screenshots/02_admin_share_folders.png)

### 唯一正本與 4 大分層權限（最小權限・防誤刪・零密鑰外洩！）
1. **唯一正本原則**：`PNCC_Weekly_Auto`、`forms`、`PNCC_YouTube_Auth` 與 `PNCC_Admin` 皆**只由教會管理員上傳一份到 PNCC 教會 Google Drive 根目錄**；所有同工一律透過 **`Add shortcut to Drive`（捷徑）** 存取，切勿複製獨立副本到個人賬號。
2. **📝 純填表同工（敬拜／講員／報告／執事）**：
   - **只分享 `forms`（`Editor`）**。完全看不到任何 Colab 腳本，100% 不會誤觸程式或模板。
3. **🎬 週報／PPT／文案生成同工（推薦防誤刪配置！）**：
   - 共享 **`forms`（`Editor`）** ＋ **`PNCC_Weekly_Auto`（設為 `Viewer` 唯讀！）**，並僅單獨把裡面的 **`PNCC_Weekly_Auto/output`** 與 **`PNCC_Weekly_Auto/video_cache`** 升級為 **`Editor`**。
   - 裡面只留 **`2_PNCC_Generate_Docs_Colab.ipynb`** 這一個腳本，同工可正常執行與輸出，但**絕無法誤刪或改壞模板、程式碼與腳本**！
4. **🔴 影音／YouTube 直播同工（受限 2–3 位）**：
   - 額外共享獨立頂層 **`PNCC_YouTube_Auth/`（`Editor`）**（內含 **`3_PNCC_Create_YouTube_Live_Colab.ipynb`**、OAuth 憑證、`cookies.txt` 與 OBS 推流密鑰）。**絕不放在 `PNCC_Weekly_Auto/` 裡面**，徹底隔絕向下繼承外洩風險！
5. **🛡️ 排班／核心多權限管理員（受限 1–2 位）**：
   - 額外共享獨立頂層 **`PNCC_Admin/`**（內含 **`0_PNCC_All_In_One_Colab.ipynb`（5 分頁一體化總控台）** 與 **`1_PNCC_Create_Weekly_Form_Colab.ipynb`**），並單獨授予私密服事總表（ID：`1xHFhS7ezn_55NUabSVBkDDsgVDdJhU1D`）**`Viewer`** 權限。
   - **一鍵權限與歡迎信管理**：PNCC／管理員可直接打開 `0_PNCC_All_In_One_Colab.ipynb` **分頁 4（🛡️ 管理員權限台）**，查看全域權限矩陣、偵測安全異常、按同工 Google Email 一鍵分配／調整／回收權限並自動寄出歡迎信與本手冊連結，還可在 **分頁 5（🗂️ 歷史與歸檔台）** 一鍵清空舊歷史檔（只留最終正式版）、壓縮歸檔、還原舊版或轉移檔案！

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

### 情況一（最省事，推薦！）：直接加在 `My Drive` 根目錄**或任意個人第一層子資料夾（如 `My Drive > Church`）**
✨ **已升級自動路徑探測！** 不論您把捷徑放在 `My Drive` 根目錄，還是整齊收進自己新建的一個個人子資料夾（例如 `My Drive > Church` 或 `My Drive > PNCC事工`），**全部腳本在第 2 步都會自動掃描偵測，完全不必手動修改路徑參數！**

### 情況二（進階自訂）：若放在更深層的子資料夾，如何手動修改 Colab 目錄設置？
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

1. 打開 **`My Drive > PNCC_Admin`**，雙擊 **`1_PNCC_Create_Weekly_Form_Colab.ipynb`**（或多權限核心同工直接點瀏覽器書籤開啟 **`0_PNCC_All_In_One_Colab.ipynb`**）。
2. 從上到下依次點擊第 **1 步 → 第 2 步 → 第 3 步** 的 **`▶`** 運行按鈕。
3. 在第 3 步建議直接點擊 **「🗓️ 一次預建未來 4 週表單」** 或 **「📅 一次建立該月全部主日 (各4份)」**（10 秒建好整月！）。若總表臨時調班，更新雲端即時總表後點擊黃色 **「🔄 僅同步總表」**，不會覆蓋已填內容！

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

### 3B. 無代碼純表單界面：依次點擊第 1 步 → 第 2 步 → 第 3 步的 `▶` 運行鍵（約 45–65 秒）

![依次運行第 1 步、第 2 步、第 3 步](screenshots/08_step3_run_cells_1_2_3.png)

- **🙈 全部三支腳本皆默認折疊隱藏代碼**：打開只看到標題、路徑輸入框（進階同工仍可直接修改 `MyDrive/Church/...`）與互動按鈕，**不用再往下翻過數百行代碼**！
- **第 1 步（約 30–50 秒）**：掛載 Drive 並安裝環境，看到 `✅ 環境準備完成！`
- **第 2 步（約 5–15 秒）**：確認路徑並自動顯示彩色**權限預檢卡片**。
- **第 3 步（約 2 秒）**：展開**分項任務儀表板**，自動掃描本週主日 (`⭐ 本週主日`) 各任務就緒狀態！

### 3C. 分項任務儀表板：依賴齊全自動亮燈解鎖，各組獨立生成免等待！

![分項任務依賴儀表板與演練草稿模式](screenshots/09_step3_check_and_generate.png)

2 號腳本第 3 步為**5 個獨立分項任務按鈕**（表單修改後點 **`🔄 重新檢查各任務就緒狀態`** 立即刷新）：
1. **🌐 產生教會網站文字（~1 秒）**：只需**表單 2**（講員／講題／證道經文）齊全即亮燈解鎖！
2. **📄 生成主日週報 `.docx`（~2 秒）** & **💬 生成微信 / LINE 文案（~1 秒）**：只需講道、報告／出席／奉獻、服事表與**詩歌名稱**齊全即亮燈，**不必等 YouTube 連結或讀經經文**！
3. **⚡ 投影片快速版（~10 秒，無影片）**：再補齊**讀經經文**即亮燈！
4. **🎬 投影片正式版（首次 5–10 分鐘／重跑 1–2 分鐘）**：補齊詩歌 YouTube 連結（或 `video_cache/` 快取 MP4）即亮綠燈！
5. **⚠️ 演練／草稿模式（教學訓練用，預設關閉）**：勾選後可試跑尚未齊全的任務，系統自動在檔名加上 **`_DRAFT`**（絕不覆蓋正式檔）並跳出紅框警示「內容不完整，切勿對外分享或用於主日崇拜」。
   - ⚠️ **生成正式版投影片期間請勿關閉標籤頁**，務必等到黑框底部打印綠色的 **`=== ✅ 生成完成與自動品質審核 ===`**！

---

## ⬇️ 每週步驟 4：下載週報與 PPT，以及改錯字重跑

![到 output 文件夾下載文件與改錯字重跑](screenshots/10_step4_output_and_download.png)

1. 打開 **`My Drive > PNCC_Weekly_Auto > output`**，下載本週的 `NTW2026_xx_xx.docx`（~700 KB）與 `新城教會主日敬拜 2026-xx-xx.pptx`（~180–220 MB）。
2. **⏳ 還沒看到 `.pptx`？** Colab 打印 `✅ 生成完成` 後，Google Drive 網頁端需約 **30–60 秒**完成 200 MB 大文件同步，請稍等並按 `F5` / `⌘R` 刷新！
3. **教會現場播放**：右鍵 → **`Download`** 下載到電腦，用電腦端 **Microsoft PowerPoint** 打開播放（斷網照常放，勿用網頁版 Google Slides 播 200 MB 視頻）。
4. **改錯字重跑與歷史清理**：直接在 Colab 第 3 步點對應表單按鈕在線改好 → 再點一次 **`🎬 生成正式主日版`** → 約 **1–2 分鐘**出新版，舊版自動備份在 **`output/_history/`**；生成個人微信／LINE 文案後還可點 **「📋 一鍵複製」** 或手機上的 **「📤 手機系統分享」** 直接叫出微信／LINE 貼群！日後想釋放雲端空間，可到 `0_PNCC_All_In_One_Colab.ipynb` **分頁 5（🗂️ 歷史與歸檔台）** 一鍵清空歷史舊版（嚴格保留所有最終正式版）。

---

## 🌐 教會網站兩處更新（主頁＋崇拜頁 — 一鍵產生繁體複製貼上文字，確認後手動發布）

![教會網站兩處更新：自動產出繁體講道與完整經文，複製貼上再發布](screenshots/11_step5_website_draft_publish.png)

1. **過渡期・複製貼上（現行預設，不改動原 Google Site）**：在 2 號腳本生成週報或點 **`📋 僅產生教會網站複製貼上文字（主頁＋崇拜頁）`**，會自動從和合本聖經庫查好「日期、講員（含稱謂）、講題、經文與完整逐節經文」顯示於複製框並另存為 `output/website_copy_<日期>.txt`；全選複製貼到 `My Drive\新城教会` 的「主頁 (`教会`)」與「崇拜頁 (`崇拜`)」兩處，核對無誤後手動按右上角「發布」即可！
2. **未來可選升級**：專案已保留 `cloud/website_widget/Code.gs` 與 `cloud/GOOGLE_SITES_AUTO_UPDATE_GUIDE.md`，日後想改為免手動內嵌同步時可隨時啟用。

---

## 🔴 3 號腳本自動建立 YouTube 直播 ＋ 🛡️ 全腳本權限預檢與防破壞保護

![3 號腳本自動建 YouTube 直播與全腳本權限預檢](screenshots/12_step6_youtube_live_and_preflight.png)

- **YouTube 直播一鍵建立（`PNCC_YouTube_Auth/3_PNCC_Create_YouTube_Live_Colab.ipynb`）**：授權影音同工透過獨立受限的 `PNCC_YouTube_Auth/` 共享憑證管理同一個教會頻道，自動讀取本週講員／講題／經文、可選複用或每週換新 OBS 推流金鑰並自動記錄於 `PNCC_YouTube_Auth/`，同時支援同日重複執行時「原地更新」或「刪除舊排程重建」。
- **🎛️ 多角色一體化總控台（`PNCC_Admin/0_PNCC_All_In_One_Colab.ipynb`）**：專為多權限核心同工與管理員設計——1 個分頁、1 次掛載即可自動依權限解鎖 **① 建表與同步（含未來 4 週）＋ ② 週報/PPT/文案（含一鍵全跑＋即時深色終端與全域忙碌鎖定）＋ ③ YouTube 直播 ＋ ④ 管理員同工權限與歡迎信控制台 ＋ ⑤ 歷史與歸檔控制台 ＋ ⑥ 同工名冊・團契任務・時間衝突控制台**！
- **🌐 教會網站同工自助註冊與 4 層分權門戶（`PNCC_Public/volunteer_portal/`）**：腳本置於公開唯讀區並可掛載於教會網站，而真實名冊資料庫永遠鎖在 `PNCC_Admin/` 絕不外洩！預設同工透過 Email 驗證碼僅見自己資料；團契組長僅見本團契成員；**事工負責人（如愛宴廚師長）在任務時間窗內（前 14 天～後 3 天）自動臨時看到當期排班支援同工聯絡方式並可發送臨時變動通知，過期自動隱藏**；跨組指派任務自動偵測時間重疊衝突！
- **全腳本啟動前權限預檢與防破壞保護**：全部腳本在第 2 步都會自動探測捷徑並顯示彩色預檢卡片——缺必備權限立刻鎖定按鈕；若偵測到舊版 `PNCC_Weekly_Auto/youtube_auth` 殘留也會主動發出紅色安全警示；表單覆寫前自動備份至 `_backups/` 並使用原子寫入，絕不寫壞已填內容！

---

## 🛠️ 運行耗時速查 & 常見問題 10 秒排查

![運行耗時總表與常見問題排查](screenshots/13_timing_and_troubleshooting.png)

1. **預檢顯示「🛑 缺少權限」或按鈕變灰**：照紅框中的「→」步驟確認已從 `Shared with me` 加入 `PNCC_Weekly_Auto` 與 `forms` 捷徑（或聯繫管理員授予權限）後重跑第 2 步即可。
2. **`output/` 裡只有 `.docx`、沒看到 `.pptx`**：確認 Colab 已打印 `✅ 生成完成`，等 **30–60 秒**後按 `F5` 刷新 Google Drive 頁面。
3. **讀經經文報錯**：確認格式為 `書卷名 章:節-節`（例如 `路加福音 10:25-37` 或整章 `詩篇 103`），多段經文用分號 `;` 隔開。
4. **顯示「🔒 系統鎖定中」**：表示另一位同工正在生成，請等對方完成再重試（若對方中途關閉頁面，15 分鐘自動解鎖，或確認沒人在跑後勾選「🔓 強制解除殘留鎖定」）。
5. **YouTube 提示 `Sign in to confirm you're not a bot`**：請管理員更新 PNCC 獨立受限目錄 `My Drive/PNCC_YouTube_Auth/cookies.txt`（無需複製到個人帳號），或把該首詩歌 `.mp4` 改名為歌名（如 `敬拜主.mp4`）拖進 `video_cache/` 再點生成即可！
