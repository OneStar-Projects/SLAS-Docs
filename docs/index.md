# SLAS 文檔（給客戶版）

## 修改調整總結｜2026-12-07

本次對照 SLAS_UI `p2`（`b7761b00`）及 SLAS_PRO `p2`（`239b7d41`）修訂文檔。**下列「已實作」指這兩個提交的源碼；不代表正式環境已部署或通過驗收。** 正式驗收請先核對部署版本、角色配置和排程。

| 範圍 | 本次修訂與驗收提示 |
| --- | --- |
| [出席更正](activity-attendance-guide.md) | 定稿後在活動報告 Part 4 更正；正式名單在報告批准後更新。管理出席只提供入口，並非另一條審批流程。正式環境切換前須核對部署版本；舊待審申請和草稿須另外核對；「已辦」不等於當輪名單快照。 |
| [活動報告審批](activity-report-submission-design.md) | 對齊多名 Checker 首人完成、Supervisor 退回路由、VPSLA 表態與截止、主席唯讀查看及 SAO 起草交接。VPSLA 截止由排程關閉，不應把截止時間視為提交當刻必然被擋。 |
| [參與者問卷](activity-report-submission-guide.md#2-參與者問卷) | 已有範本、定時／即時發送、匿名答卷和報告統計；第 0 日可在活動結束前發送，已略過與手動重試不同。現行未發催填提醒，逐人追蹤和 EGM 同步須分開驗收；正式環境郵件、排程及 AI 摘要待驗。 |
| [ELAT 同步](activity-report-submission-guide.md#6-elat-同步) | 區分待同步、寫入暫存、ELAT 發布；實際排程依環境，ELAT 鎖定不等於 SLAS 欄位不能儲存。現行從活動編號取學年。v3 首場日期、批准時 SSO 狀態及角色拆分尚未在此 p2 實作。 |
| [學生組織續期](student-org-workflow-flowcharts.md) | 補充由「已辦」打開舊輪次及退回重提的驗收步驟。 |
| [通知](activity-lifecycle-notification-design.md)、[權限](roles-menus-permissions-matrix.md)、[事件](incident-report-guide.md)、[導入](import-modules-guide.md) | 清楚區分歷史入口、現行流程及需要按環境核對的項目；示範使用由管理員分配的測試帳號。 |



> 本倉庫存放 **Student-Led Activities System（SLAS）** 對客戶開放的設計與操作文檔。
> 倉庫內容分為兩大類：**設計文檔**（說明功能與流程的設計邏輯）與 **操作文檔**（步驟化指引，方便讀文檔就能完成測試 / 驗收）。

---

## 📐 設計文檔（功能與流程設計邏輯）

說明系統每個業務環節「為什麼這樣設計、由誰觸發、走哪條路徑、什麼條件分支」。閱讀對象：客戶業務負責人、需要確認流程合規性的人員。

| 文檔 | 範圍 |
| --- | --- |
| [activity-publish-workflow-design.md](activity-publish-workflow-design.md) | 活動發布審批的完整業務流程（NSOA / 非 NSOA、Supervisor / IRG / VP / Dean 多層審批） |
| [student-org-workflow-flowcharts.md](student-org-workflow-flowcharts.md) | 學生組織註冊、申訴與續期的現行流程（含 Exco 認可、續期驗證碼、組織類別申請期） |
| [revised-workflow-flowcharts.md](revised-workflow-flowcharts.md) | 學生組織流程修訂的設計記錄：需求確認、新舊流程對照、實作與原設計的差異及待確認事項 |
| [activity-application-notification-design.md](activity-application-notification-design.md) | 活動申請主流程在「什麼環節、向誰、用什麼方式」發出站內消息 / 郵件 |
| [activity-lifecycle-notification-design.md](activity-lifecycle-notification-design.md) | 活動生命週期（報名、出席、結案等環節）的通知設計 |
| [activity-report-submission-design.md](activity-report-submission-design.md) | 活動總結報告的提交與審批流程（OC 共簽 → Coordinator → Checker → Supervisor → VPSLA／Reviewer），含退回矩陣、並行門控及更正出席的修訂輪次 |
| [roles-menus-permissions-matrix.md](roles-menus-permissions-matrix.md) | 角色 × 菜單 × 權限對照表，便於客戶確認每個角色能看到 / 操作什麼 |

---

## 🛠 操作文檔（步驟化指引，可獨立完成測試）

按系統實際介面寫的步驟化指引。閱讀對象：UAT 測試人、業務培訓人員、未來的最終使用者。每篇都從「進入哪個頁面、點哪個按鈕、填什麼欄位」開始講，不依賴開發人員陪同。

| 文檔 | 涵蓋場景 |
| --- | --- |
| [activity-end-to-end-demo-guide.md](activity-end-to-end-demo-guide.md) | 活動從草稿、OC 認可、Supervisor / IRG / VP / Dean 審批到發布的全鏈路演練 |
| [activity-enrollment-guide.md](activity-enrollment-guide.md) | 學生報名 → 組織者推薦 → 主管審核 → 關閉報名 → 名冊審批 |
| [activity-promotion-guide.md](activity-promotion-guide.md) | 活動推廣的提交、審核與上架；含「導入活動 vs 系統內發布活動」的差異提醒 |
| [activity-attendance-guide.md](activity-attendance-guide.md) | 活動出席（QR 簽到、手動簽到、出席定稿），以及定稿後在活動報告中更正出席、版本記錄 |
| [activity-report-submission-guide.md](activity-report-submission-guide.md) | 活動總結報告操作手冊：參與者問卷 → 起草 → OC 聯署 → Coordinator 分派 → Checker／Supervisor → 最終審批 → ELAT 同步 |
| [incident-report-guide.md](incident-report-guide.md) | 事件報告，包括督導事件報告及翌日 / 兩週事件報告（R00 / R01 / R14）的提交與審核 |
| [import-modules-guide.md](import-modules-guide.md) | 活動成員、社團組織的 Excel 批次導入 |
| [student-org-end-to-end-demo-guide.md](student-org-end-to-end-demo-guide.md) | 學生組織註冊、Exco 認可、審批、申訴與續期全鏈路演練 |

---

## 閱讀順序建議

- **第一次接觸 SLAS**：先讀 [activity-publish-workflow-design.md](activity-publish-workflow-design.md) 了解最核心的活動審批設計，再翻 [activity-end-to-end-demo-guide.md](activity-end-to-end-demo-guide.md) 跑一遍流程。
- **準備 UAT / 培訓**：以「操作文檔」一節的 8 份為主，按業務模組分頭演練。
- **驗收流程合規性**：以「設計文檔」一節為主，重點看 [activity-publish-workflow-design.md](activity-publish-workflow-design.md) 與 [activity-application-notification-design.md](activity-application-notification-design.md)。

## 同步記錄

- **2026-11-06**：同步活動發布（開始日期已過不能認可或提交、Supervisor 意見上限、沿用計劃）、報名詳情姓名、管理出席活動選單與二維碼全屏顯示、我的待辦列表、通知樣本標題及社團導入的最新調整；同步學生組織的申請窗口與申訴期限、主席決定規則、續期選舉記錄、幹事會認可、組織清單匯出、管理註冊審議組、待辦頁籤、通知及角色權限。
- **2026-10-12**：同步學生組織註冊申請表及續期對話框的最新調整。
- **2026-10-09**：按系統最新版本同步活動發布、報名、出席、活動報告、學生組織、通知及角色權限文檔。

## 反饋

如閱讀過程發現流程描述與實際系統行為不一致，請聯絡 SLAS 項目組記錄；我們會在下一輪文檔同步時更新。
