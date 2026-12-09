# 🌐 PNCC 同工自助註冊、團契派工與時間衝突管理門戶 — 3 分鐘部署指南

本門戶讓弟兄姊妹可以直接從**教會網站（`https://sites.google.com/view/newtownchurch`）**自助註冊帳號、更新個人聯絡方式（Email、電話、個人微信、LINE）與感興趣的事工清單，同時滿足最嚴格的教會隱私隔離：

- **🔒 資料庫絕不放在 `PNCC_Public/`**：真實名冊 Google Sheet（`PNCC_Volunteer_Directory`）自動存放在受限的 **`PNCC_Admin/`**，只限管理員讀取。
- **🛡️ 伺服器端 3 層權限隔離**：
  1. **一般同工（預設 `member`）**：輸入 Email 領 6 位數驗證碼登入，**只看得到並編輯自己的資料與任務**。
  2. **團契／小組組長（`group_leader`）**：由管理員指派負責的團契／小組，**只看得到自己組員的通訊錄**，可派工（內建時間重疊衝突紅／黃警示）並發送小組通知（Email＋個人微信一鍵複製文案）。
  3. **教會總管理員（`admin`）**：可瀏覽並修改所有同工服事意願、指派各團契組長，並隨時動態新增團契或事工項目（註冊頁面即時更新，無需改程式碼！）。

---

## 部署步驟（由 PNCC 管理員帳號執行一次，約 3 分鐘）

1. 用 **PNCC Google 帳號** 打開 [script.google.com](https://script.google.com) → 點左上角 **New project**，命名為 **`PNCC Volunteer Portal`**。
2. 貼入兩個檔案：
   - 打開 `Code.gs`，全選刪除後貼上 `PNCC_Public/volunteer_portal/Code.gs` 的完整內容。
   - 點擊左側「Files」旁的 **`+`** → **HTML** → 命名為 **`Index`** → 貼上 `PNCC_Public/volunteer_portal/Index.html` 的完整內容。
   - 按 `⌘S` / `Ctrl+S` 儲存。
3. **初始化私密資料庫（自動建立在 `PNCC_Admin/` 內）**：
   - 上方函式下拉選單選擇 **`setupPrivateDirectoryDatabase`** → 點 **`Run`** → 通過一次 Google 授權彈窗。
   - 查看下方 Execution log，會印出私密試算表的 **`Private Directory Sheet ID`**（檔案已自動移進 `My Drive/PNCC_Admin/PNCC_Volunteer_Directory`）。
4. **發布為教會網站可嵌入的 Web App**：
   - 點右上角 **Deploy → New deployment** → 齒輪圖示選 **Web app**：
     - **Execute as**：`Me (PNCC 教會管理員帳號)` *(確保後端用管理員權限存取私密名冊，前端則靠驗證碼與 3 層邏輯嚴格隔離)*
     - **Who has access**：`Anyone` *(讓所有弟兄姊妹都能從教會網頁註冊與登入)*
   - 點 **Deploy**，複製產生的 **`Web app URL`**（以 `https://script.google.com/macros/s/.../exec` 結尾）。
5. **掛上教會 Google Sites 網站**：
   - 打開 `My Drive\新城教会` 網站編輯器，新增一個「同工登記／服事門戶」頁面（或按鈕連結），貼入上一步複製的 **Web app URL**（支援直接按鈕跳轉或 **Insert → Embed → By URL** 內嵌），點 **Publish** 即完成！

---

## 與 `0_PNCC_All_In_One_Colab.ipynb`（分頁 6）連動
- 在 `0 號總控台` 第 2 步的 `VOLUNTEER_DIRECTORY_SOURCE` 欄位填入步驟 3 產生的 **Private Directory Sheet ID**（或使用 `PNCC_Admin/PNCC_Volunteer_Directory.xlsx`），即可在 **分頁 6（👥 同工名冊與任務）** 進行名冊檢視、修改服事意願、指派團契組長、跨組派工時間衝突檢查，以及一鍵同步稱謂至 `member_titles.csv`！
