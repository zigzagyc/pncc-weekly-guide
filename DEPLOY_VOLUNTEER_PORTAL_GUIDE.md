# 🌐 PNCC 全網頁版同工帳號、排班與 Drive 權限門戶 — 3 分鐘部署與測試指南

> **🧪 測試優先原則（暫不掛載至教會公開網站）**  
> 本門戶可先透過 **Google Apps Script 獨立測試連結 (`.../exec`)** 發給管理員與測試同工進行內部測試，**完全不會修改或影響現有教會網站 (`https://sites.google.com/view/newtownchurch`)**。等您與同工測試確認無誤後，再執行最後的選用步驟「掛上教會網站」即可！

---

## 一、全網頁版 4 大分頁功能（管理員免切換 Colab，一個網頁搞定！）

- **🔒 資料庫絕不放在 `PNCC_Public/`**：真實名冊 Google Sheet（`PNCC_Volunteer_Directory`）自動存放在受限的 **`PNCC_Admin/`**，只限管理員讀取；前端全程透過 6 位數 Email 驗證碼與伺服器端 **4 層權限** 嚴格隔離。
- **👤 分頁 1 — 我的資料與服事（全員 `member`）**：
  - 自助註冊／更新姓名、稱謂、電話、個人微信、LINE、多團契歸屬、多事工意願與可服事時段。
  - **🏖️ 休假／不可服事模式（Vacation Mode）**：自行設定出差、旅遊、返鄉或臨時請假日期（支援全天或指定時段，亦可隨時取消）。未來排班會自動避開；若撞上既有已排任務或主日崇拜服事（特別是 **7 天內的短通知 🚨**），系統立刻標記需替補並自動寄信通知該活動負責人與管理員，同時產生微信／LINE 臨時調班協調文案！
  - **預設僅看得到自己**；可直接在卡片上對月度主日排班按 **「✅ 同意接受」** 或 **「💬 提出意見／申請調班」**。
- **👥 分頁 2 — 團契／小組管理與派工（區長 `group_leader` / 事工負責人 `ministry_leader` / `admin`）**：
  - **🚨 休假短通知與急需替補任務處理中心**：即時列出所有休假衝擊的待替補項目（選單自動標示誰「✅ 可服事」vs「🏖️ 休假中」），一鍵替補後即**同步更新線上任務／月度排班表**、寄信通知新舊同工、自動檢查本週是否已有已生成文檔並通知週報／PPT／網站同工刷新，並提供「✅ 標記文檔已同步」與微信調班公告文案！
  - 團契組長僅見自己團契成員（通訊錄同步顯示各同工近期休假標記）；**事工負責人（如愛宴廚師長）額外擁有「任務時間窗自動可見權」（任務前 14 天至後 3 天）**，可直接聯繫當週跨團契排班支援的 5 位幫廚同工，並一鍵只發通知給該日支援同工！
  - **📌 數位製作任務與權限連動派工（DOCX / PPTX / YouTube / 微信 LINE / 網站 / 建表）**：清單已內建 `每週表單建立與總表預填 (Step 1)`、`週報 Word 生成 (DOCX)`、`主日投影片生成 (PPTX)`、`YouTube 直播建立與影音推流`、`個人微信／LINE 週報文案生成與發佈`、`教會網站主日資訊更新` 等可指派任務。派工選單會即時顯示**該任務所需之最小 Google Drive 權限、對應 Colab 腳本與操作指南**；管理員派工（或緊急替補）時勾選「🔑 自動補齊 Drive 最小權限」，系統會**只補齊缺少權限、絕不降級既有高權限**，並在任務通知信附上專屬操作短片連結！
  - 派工內建 **休假＋時間衝突自動偵測**（🏖️ 休假不可服事攔截、🔴 時段重疊攔截、⚠️ 間隔 `<15` 分鐘、ℹ️ 同日 3 項以上提醒），並產生 **個人微信／LINE 一鍵複製文案**。
- **📅 分頁 3 — 月度 8 大主日排班與微信／LINE PNG 圖（排班專人 `ministry_leader` / `admin`）**：
  - 涵蓋 PNCC 全部 8 項主日服事：`講員`、`敬拜帶領`、`敬拜小組`、`報告`、`準備餅杯`（聖餐日）、`分發餅杯`（聖餐日）、`影音`、`網頁及幻燈片支持`（全月共享）。
  - 支援點擊格子編輯、姓名自動配對 Email、一鍵寄送草稿確認信、**專人代簽確認（照顧不習慣用網頁的長輩）**、即時時間衝突警示。
  - **內建高對比排班總表 PNG 生成器（黑底／白底可選）**：
    - 📱 **手機**：一鍵點 **「📤 手機分享 PNG 到微信／LINE」** 喚起系統原生分享選單。
    - 💻 **電腦**：一鍵點 **「📋 電腦一鍵複製 PNG 圖片」** → 切到個人微信或 LINE 聊天框按 `⌘V` / `Ctrl+V` 直接發圖（並附下載 PNG 與繁體文字版按鈕）。
- **🛡️ 分頁 4 — 總管理員後台（含網頁版 Google Drive 權限分配，`admin` 專用）**：
  - **🔑 Google Drive 權限分配／回收＋自動寄送專屬指南**：直接在網頁勾選角色（`form_filler`、`doc_generator`、`av_livestream`、`schedule_admin`、`full_admin` 或 `REVOKE_ALL`），系統自動對 `forms/`、`PNCC_Weekly_Auto/`（唯讀＋僅 `output/` 與 `video_cache/` 可編輯）、`PNCC_YouTube_Auth/`、`PNCC_Admin/` 與教會主服事表套用最小權限、保護擁有者、寄送附角色專屬指南與短片的歡迎信，並寫入 `Drive_Audit_Log` 稽核紀錄！
  - 調整同工服事意願、指派團契組長／事工負責人，並隨時動態新增團契或事工項目（註冊表即時生效，無需改程式碼）。

> 💡 所有原有 Colab 筆記本（`0_`、`1_`、`2_`、`3_`）均**完整保留**，可與本網頁門戶共用同一份 `PNCC_Admin/PNCC_Volunteer_Directory` 資料庫（排班確認完畢後，亦可用 `0_PNCC_All_In_One_Colab.ipynb` 分頁 7 一鍵寫回 `schedule.xlsx` 總表）。

---

## 二、部署步驟（先產生獨立測試連結，約 3 分鐘）

1. 用 **PNCC Google 帳號** 打開 [script.google.com](https://script.google.com) → 點左上角 **New project**，命名為 **`PNCC Volunteer Portal`**。
2. 貼入兩個檔案：
   - 打開 `Code.gs`，全選刪除後貼上 `PNCC_Public/volunteer_portal/Code.gs` 的完整內容。
   - 點擊左側「Files」旁的 **`+`** → **HTML** → 命名為 **`Index`** → 貼上 `PNCC_Public/volunteer_portal/Index.html` 的完整內容。
   - 按 `⌘S` / `Ctrl+S` 儲存。
3. **初始化私密資料庫（自動建立在 `PNCC_Admin/` 內）**：
   - 上方函式下拉選單選擇 **`setupPrivateDirectoryDatabase`** → 點 **`Run`** → 通過一次 Google 授權彈窗（含 Google Sheets、Google Drive 與 MailApp 權限）。
   - 查看下方 Execution log，會印出私密試算表的 **`Private Directory Sheet ID`**（檔案已自動移進 `My Drive/PNCC_Admin/PNCC_Volunteer_Directory`）。
   - *(選填)* 若教會主服事表 ID 有異動，可在左側 **Project Settings → Script Properties** 設定 `MASTER_SCHEDULE_ID`（系統已內建目前主表預設 ID `1xHFhS7ezn_55NUabSVBkDDsgVDdJhU1D`）。
4. **發布為「獨立測試用 Web App」（暫不掛上教會網站）**：
   - 點右上角 **Deploy → New deployment** → 齒輪圖示選 **Web app**：
     - **Description**：`內部測試版 v1`
     - **Execute as**：`Me (PNCC 教會管理員帳號)` *(確保後端以管理員權限安全存取私密名冊與 Drive 權限，前端靠驗證碼與 4 層邏輯嚴格隔離)*
     - **Who has access**：`Anyone` *(讓參與測試的同工用任何瀏覽器或手機點連結都能測試註冊與確認)*
   - 點 **Deploy**，複製產生的 **`Web app URL`**（以 `https://script.google.com/macros/s/.../exec` 結尾）。
   - **✅ 開始內部測試**：直接把這串測試網址透過微信／Email 發給幾位測試同工，測試註冊、個人資料隔離、團契派工、月度排班 PNG 分享與 Drive 權限分配！
5. **（測試確認後才執行）正式掛上教會 Google Sites 網站**：
   - 等內部測試全部滿意後，再打開 `My Drive\新城教会` 網站編輯器，新增一個「同工登記／服事門戶」按鈕或頁面，貼入上一步的 **Web app URL**（建議用按鈕開新分頁，手機原生分享 PNG 到微信／LINE 的相容性最佳！），最後點 **Publish** 即正式上線。

---

## 三、如何更新已部署的程式碼（測試期間修改用）
- 之後若更新了 `Code.gs` 或 `Index.html`，請點右上角 **Deploy → Manage deployments → 編輯（鉛筆圖示）→ Version 選 New version → Deploy**，**原本的測試網址會保持不變**，不需重發連結！

---

## 四、與 `0_PNCC_All_In_One_Colab.ipynb`（分頁 6 & 分頁 7）連動
- 在 `0 號總控台` 第 2 步的 `VOLUNTEER_DIRECTORY_SOURCE` 欄位填入步驟 3 產生的 **Private Directory Sheet ID**（或使用 `PNCC_Admin/PNCC_Volunteer_Directory.xlsx`），即可在 Colab 中同步使用：
  - **分頁 6（👥 同工名冊與任務）**：名冊檢視、稱謂一鍵同步至 `member_titles.csv`。
  - **分頁 7（📅 月度主日排班）**：載入已全員確認的月度排班並 **Dry-Run 預覽差異 → 一鍵寫回教會 `schedule.xlsx` 總表**。
