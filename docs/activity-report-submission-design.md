# 活動報告提交與審批流程

> 本文檔描述 SLAS 系統中「活動報告」（活動結束後的總結報告）提交與審批的完整業務流程，覆蓋 NSOA 與非 NSOA 兩種場景。
> 內容以 **2026-12-09 的實際運作狀況（as-built）** 為準，已納入 2026-12-02 客戶意見及 2026-12-08 客戶答覆的全部調整（步驟名稱、退回去向、VPSLA 重新審閱、多人編輯、流程外調整人選、按屆別的檢視權限、按託管單位分派）；與 2026-07 初版設計稿及 2026-09 需求批註有出入之處已直接改寫，不另註記；2026-09 需求批註的落實情況見 §8.4。
> **核對基線：SLAS p2（UI `7d873724`／PRO `0d9a81d6`）。** 本文說明程式行為，並非上線或 UAT 記錄。操作步驟見[操作指引](activity-report-submission-guide.md)。
> 文中角色稱呼一律採用系統角色的正式名稱（見 [roles-menus-permissions-matrix.md](roles-menus-permissions-matrix.md)）。
> 步驟化的操作指引見 [activity-report-submission-guide.md](activity-report-submission-guide.md)。

---

## 1. 流程概覽

### 1.1 業務目標

活動結束後，由 Group Leader 代表全體 OC（活動籌備委員會）提交活動總結報告，經全體 OC 共簽後進入審批：Coordinator 分派角色 → Checker 檢查（可選）→ 全體 Supervisor 推薦 →

- **NSOA 活動**：VPSLA Secretary 選組傳閱 → VPSLA Members 審閱 → VPSLA Secretary 共識確認 → VPSLA Chairperson 審批；
- **非 NSOA 活動**：跳過 VPSLA 各環節，由 Activity Application Reviewer 或其 Delegate 直接審批。

報告**獲批准之後**，如須更正出席記錄，由 Group Leader 開啟一輪**報告修訂**：在報告中更正出席記錄、全體 OC 重新共簽、沿用首次分派的 Checker / Supervisors 重新審批；出席更正隨報告獲批准而生效（§1.9）。

### 1.2 觸發條件與前置門檻

流程**不是由填寫報告觸發**，而是由「最後一位 OC 完成共簽」觸發。起草與發起共簽的門檻分開（2026-09 調整）：**活動獲批准即可起草，活動結束後才可發起共簽**。門檻依序是：

| # | 門檻 | 適用於 | 不滿足時 |
|:--|:--|:--|:--|
| 1 | 活動申請已獲批准 | 建立、預載、儲存草稿、發起共簽 | 全部拒絕 |
| 2 | 該活動尚無報告（一活動一報告） | 建立 | 不能重複建立 |
| 3 | 操作者屬於該活動的**籌委會**（見門檻 3 說明） | 建立 / 編輯 / 發起與撤回共簽 | 拒絕 |
| 4 | 活動結束日期已過 | 發起共簽 | 不能發起共簽（草稿仍可編輯與儲存） |
| 5 | §10「照片 / 短片已取得相關人士同意」已勾選 | 發起共簽 | 不能發起共簽 |
| 6 | OC 名單非空，且每位 OC 都有系統帳號（無帳號者系統嘗試自動建立） | 發起共簽 | 不能發起共簽 |
| 7 | 手工新增（非預載）的 OC 須是活動已登記的 OC 成員，否則必須填寫**差異備註** | 發起共簽 | 不能發起共簽 |
| 8 | 本輪快照名單內的 OC **全部**完成簽署 | 流程啟動 | 流程不啟動 |

> **§11 聲明不是發起共簽的門檻。** §11 的真實性聲明由每位 OC 在簽署對話框中閱讀並勾選「我已審閱報告，並同意簽署本聲明」後才能簽署；發起共簽時檢查的是 §10 的媒體同意。
>
> **出席依據在發起共簽時固定。** 發起共簽的同時，系統記錄本輪報告所引用的各活動日正式出席名單版本及出席更正，OC 簽署的就是這一份依據；共簽與審批期間出席記錄不能更正（見 §1.9）。

> **門檻 3 的認定範圍（2026-12 按屆別調整，見 §1.12）。** 下列任一身分可建立、編輯與發起共簽：
>
> 1. **該活動的建立人**（申請人）；
> 2. **該活動的 OC 成員**——同時涵蓋系統在申請存檔時登記的名冊與申請人自行填寫的名單，兩者取聯集（SAO 轉移起草權時，接手學生亦會加入此名冊）；
> 3. **主辦學生組織在活動所屬屆別的 ExCo（Group Leaders）**——即該組織註冊名單上該屆的全體幹事，不限主席等職位。
>
> 其他可檢視報告的人（報告 OC 名單、協辦單位 ExCo、主辦單位其後各屆 ExCo）只有**唯讀**權限，詳見 §1.12。
>
> 演進過程：最初只認組長；2026-08 加入建立人；2026-09 加入活動 OC 成員；2026-12 起「組長」改為按屆別判斷的主辦組織 ExCo，並把唯讀檢視放寬至協辦單位及其後各屆。
>
> 文中其餘章節為行文簡潔，仍以「Group Leader」代稱這一組人。

### 1.3 報告狀態總覽

| 狀態 | 業務含義 | Group Leader 後續操作 |
|:--|:--|:--|
| 草稿（Draft） | 內容可自由編輯 | 編輯、發起共簽 |
| 共簽中（Pending Endorsement） | 內容與 OC 名單鎖定 | 撤回共簽（回草稿；修訂輪則回「需要修訂」） |
| 已提交（Submitted） | 審批流程進行中 | 只能查看 |
| 已退回（Returned） | 已退回 Group Leader | 修改後**重新共簽**再提交 |
| 已批准（Approved） | 審批通過 | — |
| 需要修訂（Change Requested） | 已批准的報告由 Group Leader 開啟修訂輪，以更正出席記錄（§1.9） | 修訂後**重新共簽**再提交 |

另有一個僅存在於「管理活動報告」列表的顯示狀態「未開始（Not Started）」，表示該活動可以報告但尚未建立報告。

> 畫面上的中文狀態標籤依次為：草稿、待聯署、審批中、已退回、已批准、需要修訂、未開始。
>
> 「已批准」不再是絕對的終局：其後如須更正出席記錄，報告會轉入「需要修訂」，但原已批准的版本與記錄保持不變，直至修訂輪獲批准為止。

**流程內部各環節不改動主狀態**——報告在整個審批期間都是「已提交」，當前所處環節由待辦任務呈現（與活動發布審批一致）。

### 1.4 NSOA 與非 NSOA 路徑差異

| 環節 | NSOA | 非 NSOA |
|:--|:--|:--|
| Coordinator 分派 | ✓ | ✓ |
| Checker 檢查 | 可選 | 可選 |
| Supervisors 推薦（會簽） | ✓ | ✓ |
| VPSLA Secretary 選組傳閱 | ✓ | — |
| VPSLA Members 審閱 | ✓ | — |
| VPSLA Secretary 共識確認 | ✓ | — |
| VPSLA Chairperson 審批 | ✓ | — |
| Activity Application Reviewer / Delegate 審批 | — | ✓ |

分支由活動本身的 NSOA 屬性在流程啟動時決定，中途不會改變。

### 1.5 退回矩陣

| 發起環節 | 可選退回目標 | 實際去向 | 報告狀態 |
|:--|:--|:--|:--|
| Coordinator | **只有 Group Leader** | 流程結束 | 已退回 |
| Checker | **只有 Group Leader**（要交回 Supervisor 則按「確認檢查完成」） | 流程結束 | 已退回 |
| Supervisor | Checker（本輪有 Checker 時才可選）/ Group Leader | 回 Checker 檢查，之後重開一輪 Supervisor 推薦 / 流程結束 | 已提交 / 已退回 |
| Activity Application Reviewer | 無選項 | 重跑 Supervisor 推薦輪次 | 已提交 |
| VPSLA Secretary（選組） | 無選項 | 重跑 Supervisor 推薦輪次 | 已提交 |
| VPSLA Secretary（共識） | VPSLA Members（重新審閱）/ Supervisor | 回選組環節重新傳閱 / 重跑 Supervisor 推薦輪次 | 已提交 |
| VPSLA Chairperson | 無選項 | 回 VPSLA Secretary 共識環節 | 已提交 |
| VPSLA Members | 可投 Return（不是流程退回） | 由 Secretary 彙總後決定 | 已提交 |

所有「退回」都**必須填寫審批意見**：意見欄在可退回時標示為必填，未填寫時退回按鈕不可按；繞過畫面直接送出同樣會被系統拒絕。

要點：

1. **只有「退回 Group Leader」會結束整個審批流程**並把報告轉為「已退回」；其餘退回都在同一輪審批之內流轉，報告維持「已提交」，Group Leader 不需要也不能介入。
2. **審批後段（Reviewer / VPSLA 選組）的退回一律回到 Supervisor 推薦環節**，而不是退回 Group Leader；VPSLA 共識環節的退回可選 Supervisor 或 VPSLA Members（見第 7 點）。重跑時如果 Checker 已完成檢查，不會再次拉起 Checker 任務，只重建 Supervisor 會簽。
3. **Supervisor 可選 Checker 或 Group Leader**（2026-12 客戶決定）。本輪沒有 Checker 時只能退回 Group Leader；任何一位 Supervisor 確認退回即時生效，由其選擇的去向決定路由，其他尚未處理的 Supervisor 任務不再繼續。
4. **退回 Checker**：本輪指定的**全部 Checker** 都會再收到檢查待辦，任何一位處理即可。Checker 只能「確認檢查完成」（交回 Supervisors，重開一輪推薦，上一輪的推薦不沿用）或「退回 Group Leader」；Checker 不能修改報告內容。
5. **不再設「退回 Coordinator」**：人選有問題時，由 SAO 管理員或 Coordinator 在流程外增減 Checker / Supervisor（§1.11），不必退回。舊版流程中已在運行的審批同樣只提供上述去向。Coordinator 本身在分派環節仍可退回 Group Leader（見上表）。
6. **退回 Group Leader 之後**：報告上 OC 名單內的全體 OC 須重新簽署；重新提交後，若有 Checker，Checker 須**重新檢查**，不沿用上一輪的檢查結論。
7. **VPSLA 重新審閱**（2026-12 客戶決定）：Secretary 在共識環節退回時須選去向。選「VPSLA Members」會回到選組環節，**預先選好上一輪的小組**（Secretary 可改選 Secretary 面板中設定的其他小組），須重新設定截止時間；成員重新表態，上一輪的意見保留在審批記錄中但不再計算。選「Supervisor」維持原有做法。只有 2026-12 之後版本的流程提供重新審閱；之前已在運行的舊版流程，共識環節只能退回 Supervisor。主席的唯讀查看不變（選組後才可查看）。
8. **更換未回應的成員**：成員審閱期間，VPSLA Secretary 可在報告的唯讀頁（從已辦的選組任務打開）把**尚未表態**成員的審閱任務轉交另一位 VPSLA 成員（任一啟用小組中的 MEMBER，且不在本輪名單內、不是主席），須填原因。此操作不經流程，記入 BPM 審核日誌（操作人、時間、原成員、新成員、原因），並在頁面上列出；新成員收到一般待辦通知，統計表改由新成員佔位。

### 1.6 Checker 與 Supervisor 的並行門控

可指派多名 Checker；任一 Checker 確認通過後，此檢查節點完成，其他 Checker 的待辦結束。若以往輪次已有 Checker 處理，重新分派不可省略 Checker。

- **Coordinator 指定了 Checker**：Checker 任務與 Supervisors 會簽任務**同時**建立，但在 Checker 完成之前，**Supervisor 的待辦是隱藏的**（2026-09 調整，見下）。
- **Coordinator 未指定 Checker**：不建立 Checker 任務，門控直接視為已完成，Supervisors 會簽立即可辦。
- **Supervisor 必須等 Checker 完成才能提交**：這是**系統層強制校驗**，不只是畫面上的按鈕禁用——繞過介面直接送出同樣會被拒絕。

> **待辦可見性（2026-09 調整）。** 原先兩個任務同時出現在各自待辦，Supervisor 點進去只會看到一個被鎖住的提交按鈕——一條**看得到卻辦不了**的待辦。現在系統會把「本輪尚待 Checker」的 Supervisor 待辦整條隱藏，Checker 送出檢查結果後自動重現，中間不需要任何補償動作。待辦列表、任務計數、統計與「能否操作」四處採同一判斷，不會出現數字對不上的情況。

### 1.7 會簽規則與輪次

- Supervisors 為**多人會簽**：**全員推薦**才算通過；**任一位確認退回**立即中止本輪，其餘 Supervisor 的未辦任務一併取消。
- 每次進入「檢查 + 推薦」環節都會先做**輪次初始化**：把上一輪的聚合結果與各人單票重置為中性值、輪次號 +1。這保證重入後的新一輪不會被上一輪的殘留決策影響。
- 共簽同樣分輪次：報告被退回之後重新提交會令共簽輪次 +1，並要求**全體 OC 重新簽署**——內容已變更，原簽署失效。
- 撤回共簽時，已收集的簽署**保留於歷史**，不再刪除；報告詳情只顯示本輪的簽署情況。

### 1.8 歷次審批的可追溯性

一份報告可以經歷多輪審批。每次啟動都會登記一筆審批記錄（含共簽輪次、起訖時間、結果）。報告詳情頁的審批歷史，是把**歷次審批**的意見合併呈現，因此退回重提之後仍能往回翻閱首輪的意見與 Supervisor 推薦記錄。表單 §12「Supervisor 認可」區塊即由這批記錄渲染，不另存簽名。

### 1.9 出席更正與報告修訂輪（2026-11 改為在報告中更正）

> 按 2026-11-19 客戶意見調整（2026-11-26 上線）：出席記錄的更正不再經獨立的「出席記錄變更」審批，改為隨活動報告一併審批。

活動出席名單在每個活動日**確認**後成為正式名單（OC 於活動當日按「確認記錄」，或當日 23:59 由系統自動確認；見 [activity-attendance-guide.md](activity-attendance-guide.md) §4.3）。之後的更正由活動建立人 / OC 在報告第四部分的「出席」直接修改（見 [activity-attendance-guide.md](activity-attendance-guide.md) §4.6），更正隨報告提交、隨報告審批，**報告獲批准時才寫入正式名單**。能否更正取決於報告當時的狀態：

| 報告狀態 | 能否更正出席記錄 | 報告狀態變化 |
|:--|:--|:--|
| 尚未建立報告 | 可以；建立報告時自動帶入 | — |
| 草稿 / 已退回 / 需要修訂 | 可以；隨下一次共簽提交 | 不變 |
| 共簽中 | 不可以（內容鎖定）；Group Leader 撤回共簽後可再修訂 | 不變 |
| 已提交（審批中） | 不可以；如需修改，待審批人退回 | 不變 |
| 已批准 | 須由 Group Leader **開啟報告修訂輪**；原已批准輪次及其簽署、意見、出席依據保持不變，仍是有效版本，直至修訂輪獲批准 | 需要修訂 |

修訂輪尚未發起共簽前，Group Leader 可取消修訂輪：捨棄所有出席更正，報告回到已批准。

**修訂輪的路徑：**

1. Group Leader 在「管理出席」按「開啟報告修訂」並確認；報告轉「需要修訂」，系統通知全體 OC 及首次分派的 Checker 與 Supervisors。
2. Group Leader 在報告中更正出席記錄（及報告其他內容），發起共簽。
3. **全體 OC 重新簽署**——上一輪的簽署不能沿用。
4. 末簽啟動審批時，系統核對首次 Coordinator 分派的人選是否仍然有效：
   - **全部有效**：**跳過 Coordinator**，直接沿用原 Checker 與 Supervisors；原有 Checker 的必須**重新檢查**（不沿用上一輪的檢查結論），Supervisors 的待辦同樣在檢查完成前隱藏。
   - **任一失效**：仍交 Coordinator 重新分派，審批頁說明原因（沒有可沿用的分派記錄 / 原督導員已不是本活動督導員 / 原督導員帳號已停用 / 原初審員已不再持有角色 / 原初審員帳號已停用），並預填仍然有效的 Checker。
5. 其後的檢查、Supervisors 會簽、NSOA 的 VPSLA 四環節或非 NSOA 的 Reviewer 審批，與首次提交**完全相同**，退回矩陣（§1.5）亦相同。
6. 修訂輪被退回 Group Leader 時，報告轉「已退回」，出席更正保留；修訂後重新共簽，仍屬同一修訂輪，再次按第 4 步判斷是否跳過 Coordinator。
7. 修訂輪獲批准後成為報告新的有效版本，各場次的出席更正同時寫入正式名單（版本 +1）；歷次輪次均可在審批歷史中追溯。

**畫面上如何辨認修訂輪：** 待辦類型顯示「活動報告（變更輪）」；審批頁標題旁有「報告修訂」標籤及提示「請核對本輪的出席更正及報告內容，再繼續審批」；審批頁「出席」一節按場次列出名單，並標示新增、排除與改動過的欄位。


### 1.10 多人編輯同一份報告（2026-12）

可以編輯報告的人（OC、活動建立人、Group Leader）可能同時打開同一份報告。系統採用**輪流編輯**：不設編輯鎖，任何一位都可以修改和儲存，但**不支援即時共同編輯**。

- **在儲存時檢查。** 每份報告有一個內容版本號，每次儲存草稿（以及 SAO 轉移起草權時加入 OC）加一。頁面儲存、發起聯署或 OC 簽署時，會帶上自己打開時的版本號；若期間已有人儲存，系統拒絕這次操作，不會覆蓋別人剛儲存的內容。系統**不做即時偵測**，只在按下按鈕時檢查。
- **自己的內容不會遺失。** 被拒絕時頁面彈出提示，說明是誰在甚麼時間儲存了報告，並把自己改過的文字段落與最新版本**並排顯示**，每段可「複製我的內容」。按「重新載入最新版本」後，之前的內容仍可從頁面提示中再次打開，直至關閉提示；名單、財務、附件等表格部分只列出名稱，需於重新載入後再輸入。
- **簽署前看到最新內容。** OC 打開報告後，如報告被撤回聯署、修改再重新發起，該 OC 的簽署會被拒絕，頁面自動載入最新內容，請閱讀後再簽署。
- **最後編輯人。** 報告頁標題下顯示「最後由 X 於 HH:mm 編輯」（非當天時另顯示日期），讓其他人在動手前知道有人剛改過。
- 出席更正（Part 4）沿用其本身的草稿衝突檢查，不受此版本號影響。
- 資料：`ACTIVITY_REPORT.CONTENT_VERSION`、`LAST_EDITED_BY`、`LAST_EDITED_AT`（patch 0004_114）。不提供版本號的舊版頁面仍按原有「後存者覆蓋」行為運作。

### 1.11 流程外調整 Checker 與 Supervisor（2026-12）

按 2026-12-02 客戶意見，人員調動時不必退回報告重來：**SAO 管理員與 Coordinator** 可於「查閱活動清單」每行的「活動指導及審查員」按鈕打開對話框，分兩部分調整（Coordinator 只限負責單位涵蓋主辦組織託管單位的活動；無人符合時全體 Coordinator 均可，見 §1.13）。每次調整都須填寫原因，並記入對話框下方的「變更記錄」（操作人、時間、新增 / 移除的人、原因）。

**A. 審批中的活動報告**（只在該活動有報告正在審批時出現；Coordinator 尚未分派時只顯示提示）

- **新增 Supervisor / Checker**：若本輪對應步驟正在進行（例如 Supervisors 推薦中），新增的人**立即收到待辦**，與其他人並行處理；若該步驟本輪已過或未到，新增的人**由下一輪開始參與**，系統提示操作人，並通知新增的人可唯讀查看該報告。
- **移除 Supervisor / Checker**：其未完成的待辦即時取消（審批歷史顯示「已取消」及原因），之後的輪次不再指派給他；他**已處理過的歷史仍可查看**。若移除的是該步驟最後一位未處理的人，步驟按已有的決定繼續（例如其餘 Supervisor 均已推薦，即進入下一環節）。
- 移除全部 Checker 即結束本輪檢查步驟；審批中的報告**至少要保留一位 Supervisor**。
- 舊版流程（單一 Checker）中，若同時移除原 Checker 並新增另一位，待辦直接轉交新的 Checker。
- 名單同時寫入本輪記錄，之後的修訂輪沿用調整後的名單。
- **事故報告提醒**：調整後只剩一位 Supervisor，或唯一的 Supervisor 被換人時，系統檢查該活動的事故報告：翌日報告（R01）或兩星期報告（R14）已到期仍未提交，或有事故報告正等待 Supervisor 處理，會彈出提醒，**不阻止調整**。

**B. 活動本身的 Supervisor / Checker 名單**

- 活動的 Supervisor 名單即活動申請中確認的 Supervisors；Checker 名單新存於 `ACTIVITY_CHECKER`（patch 0004_115，已按各活動最近一次活動申請中 Checker 檢查任務的處理人回填）。活動申請中 Coordinator 指派 Checker 時，名單同步更新。
- 此名單決定出席的手動補簽權限（見《活動出席》§2），以及 Checker 在「查閱活動清單」中可見的活動。名單一經保存即以名單為準，清空後不會回退到申請歷史。
- 調整活動名單**不影響**正在進行中的活動申請審批，也不影響報告審批；報告審批中的人員須在 A 部分另行調整。
- 新增的 Supervisor 須持有 Supervisor 角色，新增的 Checker 須持有 Activity Application Checker 角色。

### 1.12 報告的檢視與編輯權限（按屆別，2026-12）

按 2026-12-02 客戶意見（放寬報告詳情的檢視權限，並考慮換屆後的權限），報告的權限按**活動所屬的屆別**判斷：

| 身分 | 檢視（唯讀） | 編輯、儲存、發起 / 撤回共簽 |
|:--|:--|:--|
| 活動建立人 | ✓ | ✓ |
| 活動 OC 成員（含 SAO 轉移起草權的接手學生） | ✓ | ✓ |
| 主辦組織**活動所屬屆別**的 ExCo | ✓ | ✓ |
| 報告 OC 名單上的成員 | ✓ | — |
| 協辦單位（申請表「協辦單位一 / 二」）**同一屆別**的 ExCo | ✓ | — |
| 主辦組織**其後各屆**的 ExCo（以活動所屬學年起計，加其後 6 個學年內開始的屆別） | ✓ | — |
| 屆中被移除的 ExCo 成員 | — | — |

- **檢視範圍**包括報告全文、附件及詳細出席（含出席更正的內容與證明文件）。唯讀人士在「管理活動報告」列表中只看到**已開始撰寫**的報告，按鈕顯示「查看」；報告頁不顯示儲存、發起共簽等按鈕。
- **新一屆不能修改舊屆的報告**：換屆後，新 ExCo 只能檢視上一屆活動的報告；報告仍由該屆 ExCo、活動建立人及活動 OC 負責。需要換人起草時，由 SAO 使用「轉移起草權」。Part 4 出席更正同樣只限可編輯報告的人（以及 Supervisor / SAO）。
- **活動所屬屆別**：主辦組織中任期（Terms of Office，未填時以註冊期代替）涵蓋活動開始日期的那一屆；歷屆記錄來自換屆時存檔的 ExCo 名單（`STUGROUP_EXCO_TERM`，patch 0004_099），現屆即組織目前的 ExCo 名單。活動日期落在已存檔各屆之後，算作現屆；比所有記錄都早的活動不屬任何屆別，只有活動建立人及活動 OC 可以存取。
- **學年**：每年 9 月 1 日至翌年 8 月 31 日。例如 2025 年 6 月的活動屬 2024/25 學年，2031 年 8 月 31 日或之前開始的屆別仍可檢視。
- **屆中移除**：SAO 移除或成員自行退出時，成員記錄不再刪除，改記為「已移除」並保留移除日期及操作人（`STUDENT_GROUP_MEMBER.STATUS = 'removed'`、`REMOVED_AT`、`REMOVED_BY`，patch 0004_116）。已移除的成員不屬現屆 ExCo，換屆時亦不會存檔，故失去按屆別取得的權限；作為活動建立人或活動 OC 的權限不受影響。Group Leader 角色本身不會因移除而撤銷（權限以名單判斷，不以角色判斷）。
- **換屆交接**：換屆時舊屆 ExCo 先存檔再進入三個月交接期；交接期結束時，系統先確認該成員的屆別已存檔（2026-12 之前已開始的交接，若未存檔則按「交接開始前一年」推算任期補存），再結束交接。
- **協辦單位資料**：協辦單位原本只存於申請表內容中，現另存於 `ACTIVITY.CO_ORG_GROUP_ID_ONE / _TWO`（patch 0004_116 已從申請表回填），每次儲存申請時更新。
- 審批人員（Coordinator、Checker、Supervisor、VPSLA 等）仍經審批頁查看，不受本節影響。

### 1.13 按託管單位分派 Coordinator 與 Reviewer（2026-12）

按 2026-12-08 客戶答覆（第 3.1 項），報告的 Coordinator 及 Activity Application Reviewer / Delegate 按**主辦組織的託管單位**分派：

| 環節 | 候選人 | 無人符合時 |
|:--|:--|:--|
| ① Coordinator 分派 | 持有 Coordinator 角色，且其負責單位涵蓋主辦組織託管單位（該單位本身或其任何上級單位）的人 | 全體 Coordinator |
| ④ Reviewer 審批（非 NSOA） | 持有 Activity Application Reviewer 或 Delegate 角色，且其負責單位涵蓋託管單位**所屬學院**（或其上級）的人 | 全體 Reviewer / Delegate |
| 流程外調整 Checker / Supervisor（§1.11） | SAO 管理員；Coordinator 只限負責單位涵蓋該託管單位的人 | 全體 Coordinator |

**資料來源**

1. **託管單位**：學生組織的 `STUDENT_GROUP.DEPT_ID`。註冊或匯入組織時，由學院代碼（`FACULTY_PREFIX`）、部門代碼（`DEPT_PREFIX`）或 SAO 小組代碼（`SAO_TEAM_PREFIX`）決定：有 SAO 小組取 SAO 之下該小組的單位，否則取部門，否則取學院；顯示名稱另存於 `ORGANISING_UNIT_CUSTODIAN_EN / TC / SC`。組織未有託管單位時，改用活動申請時記下的 `ACTIVITY.DEPT_ID`（同樣抄自主辦組織）。
2. **部門樹**：`SYSTEM_DEPT`，以 `PARENT_ID` 連接上下級；根節點為 EdUHK。**所屬學院**即託管單位在根節點之下的那一層（學院、學系以外的單位如 SAO、各中心亦在此層）；託管單位本身在此層時即為其本身。例：SAO 小組 HMS 的單位 → 所屬學院為 SAO。
3. **負責單位**：用戶每個角色各自的數據範圍 `SYSTEM_USER_ROLE.SCOPE`（部門編號的 JSON 陣列，RM-266），由 SAO 於「管理中心 → 協調員及審核員負責單位」（Management Centre → Coordinator and Reviewer Units）維護（見下文）。Coordinator、Activity Application Reviewer、Delegate 三個角色均為「自定義數據範圍」角色。所選單位**包括其所有下級單位**；系統**不會**自動加入用戶本人所屬的部門。選了 EdUHK（根節點）即涵蓋所有單位。
4. **無人符合時退回全體**：沒有任何人的負責單位涵蓋該單位（包括所有人均未設定負責單位），候選人即為該角色的全體人員，與以往相同。過渡期如由 SAO 同事以 Coordinator 身分處理所有單位，只需把其負責單位設為 EdUHK；他們便與該單位的 Coordinator 一同收到待辦。
5. **計算時點**：Coordinator 待辦在流程啟動時、Reviewer 待辦在該環節開始時，按當時的設定計算候選人；之後修改負責單位不會改動已建立的待辦。其後才獲授角色的人，只在同一規則下符合時才加入已開啟的待辦。
6. **適用範圍**：本規則適用於活動報告審批（`activity_report_approval` 第 8 版起；第 7 版或以前已啟動的報告維持原有的全體候選）。活動申請（`activity_publish`）不受影響，仍沿用其原有做法：待辦按 `ACTIVITY.DEPT_ID` 過濾，已設負責單位而不涵蓋該單位者看不到待辦。

**如何設定負責單位（SAO）**

SAO 管理員（及 SuperAdmin）在「管理中心 → 協調員及審核員負責單位」（Management Centre → Coordinator and Reviewer Units）維護負責單位，無須進入 User Management。

1. **協調員**／**活動審核員**頁籤：列出持有 Coordinator，或 Activity Application Reviewer／Delegate 角色的人（姓名及職員編號），負責單位以標籤顯示，滑鼠停留可見完整部門路徑；可按姓名或職員編號搜尋。未設定的顯示「未設定」。
2. 按該行「編輯」，在部門樹勾選負責單位（可多選，可搜尋；選上級即包括所有下級；選 EdUHK 即全部單位），按「儲存」即生效：之後開始的 Coordinator／Reviewer 環節、以及該用戶的活動清單數據範圍，即時按新設定計算。至少要選一個單位。
3. **單位覆蓋**頁籤：列出學生組織實際使用的託管單位（按所屬學院分組，連同學院本身）及各組織數，並顯示涵蓋每個單位的 Coordinator（按單位，包括經上級單位繼承）及 Reviewer／Delegate（按所屬學院）。無人涵蓋的顯示「全體協調員」／「全體活動審核員」（黃色），即該單位的待辦會發給該角色全體；可切換「只看無人負責」。
4. 此頁只改負責單位，不會授予或移除角色；伺服器只接受上述三個角色，其他角色一律拒絕。授予或移除角色仍由系統管理員於「User Management → User Accounts → Assign Role」處理（該頁亦可修改負責單位）。
5. 每次修改都記入系統操作日誌（類型「SYSTEM Reviewer Units」，記錄修改前後的單位）。

---

## 2. 角色與職責

**本流程不新增系統角色**，全部複用既有角色。

| 角色 | 流程環節 | 指派方式 | 可做的動作 |
|:--|:--|:--|:--|
| Group Leader | 流程外 | 活動建立人、活動 OC 成員，或主辦組織在活動所屬屆別的 ExCo（見 §1.2 門檻 3、§1.12） | 建立 / 編輯報告、發起與撤回共簽 |
| OC 成員 | 流程外 | 活動成員中角色屬於 OC 者 | 簽署；末簽觸發流程啟動 |
| Coordinator | 分派 | 負責單位涵蓋主辦組織託管單位的 Coordinator；無人符合時全體 Coordinator（§1.13） | 分派 / 退回 |
| Activity Application Checker | 檢查 | Coordinator 可指定多人 | 檢查通過 / 退回 Group Leader |
| Supervisor | 推薦 | 由 Coordinator 確認或調整審批者 | 推薦 / 退回 Checker（本輪有 Checker 時）或 Group Leader |
| VPSLA Secretary | 選組傳閱、共識確認 | 全體 VPSLA Secretary 為候選人 | 選組傳閱、共識確認 / 退回 |
| VPSLA Members | 審閱 | 由所選 VPSLA 審批小組載入，**主席自動排除在審閱名單外** | Approve / Neutral / Return；Return 要填寫意見 |
| VPSLA Chairperson | 審批 | 所選小組的主席 | 成員表態期間唯讀；進入主席環節後批准 / 退回 |
| Activity Application Reviewer／Delegate | 審批（非 NSOA） | 負責單位涵蓋託管單位所屬學院的 Reviewer / Delegate；無人符合時全體（§1.13） | 批准 / 退回 |
| SAO 管理員、Coordinator | 流程外 | SAO 管理員；負責單位涵蓋託管單位的 Coordinator（無人符合時全體 Coordinator） | 隨時增減報告審批中的 Checker / Supervisor，以及活動本身的 Supervisor / Checker 名單（§1.11） |

**分派時的系統校驗**：

- 被指定為 Checker 的人**必須持有 Activity Application Checker 角色**，否則拒絕分派；
- Coordinator 可調整 Supervisor 名單；名單不得為空；若新增並非該活動原有的 Supervisor，對方須已持有 Supervisor 角色。
- Supervisors 不得為空。
- Coordinator 分派之後，Checker / Supervisor 仍可由 SAO 管理員或 Coordinator 在流程外調整（§1.11），不必退回重來。

---

## 3. 流程圖

```mermaid
flowchart TD
    S([共簽完成，由系統啟動流程]) --> AG{修訂輪且首次分派<br/>仍然有效?}
    AG -- 否（首次提交或分派已失效） --> C[Coordinator 分派<br/>指定 Checker（可選）+ 確認 Supervisors]
    AG -- 是：沿用原 Checker / Supervisors --> SUB
    C -- 退回 Group Leader --> RET([結束：已退回])
    C -- 分派 --> SUB
    subgraph SUB [檢查 + 推薦（可重入）]
      INIT[輪次初始化<br/>重置上一輪決策、輪次 +1] --> G1{有 Checker<br/>且尚未檢查?}
      G1 -- 是 --> FORK((並行))
      FORK --> CHK[Checker 檢查]
      FORK --> SUP[Supervisors 推薦（會簽）<br/>全員推薦才通過<br/>一人退回即中止]
      G1 -- 否：無 Checker 或重入時已檢查 --> SUP
      CHK -- 檢查通過 --> DONE[標記檢查完成] --> JOIN((並行匯合))
      SUP --> G2{本輪是否並行}
      G2 -- 是 --> JOIN
      G2 -- 否 --> AGG[會簽聚合]
      JOIN --> AGG
    end
    SUB -. 環節內退回 .-> RG{退回目標}
    RG -- Checker（僅 Supervisor 可選，本輪須有 Checker）<br/>重設檢查、重開一輪 --> SUB
    RG -- Group Leader（Checker 或 Supervisor） --> RET
    SUB --> NS{NSOA?}
    NS -- 否 --> REV[Activity Application Reviewer<br/>／Delegate 審批]
    REV -- 批准 --> OK([結束：已批准])
    REV -- 退回 --> SUB
    NS -- 是 --> VPS[VPSLA Secretary 選組傳閱<br/>設定投票截止時間]
    VPS -- 退回 --> SUB
    VPS --> LOAD[載入小組成員<br/>主席可唯讀、不投票] --> VPM[VPSLA Members 審閱<br/>Approve / Neutral / Return；未投票逾期作 Neutral]
    VPM --> VPC[VPSLA Secretary 共識確認]
    VPC -- 退回 Supervisor --> SUB
    VPC -- 退回 VPSLA Members<br/>預選上一輪小組、重設截止、重新表態 --> VPS
    VPC -- 有共識 --> CH[VPSLA Chairperson 審批]
    CH -- 批准 --> OK
    CH -- 退回 Secretary --> VPC
```

---

## 4. 步驟詳述

### ① Coordinator 分派

- **誰**：負責單位涵蓋主辦組織託管單位的 Coordinator；無人符合時全體 Coordinator（§1.13）。共用同一待辦，先取者處理。
- **動作**：
  - **分派** — 指定 Checker（可多人；以往已有 Checker 處理時不可留空），並確認或調整 Supervisors 名單。
  - **退回** — 唯一去向是 Group Leader，流程結束、報告轉「已退回」。
- **校驗**：見 §2 的分派校驗三條。

### ② Checker 檢查（可選）

- **誰**：Coordinator 指定的 Activity Application Checkers；首位完成檢查後結束該節點。
- **動作**：檢查通過（Supervisor 的待辦隨即出現）／ 退回 Group Leader。Checker 只檢查，不能修改報告。
- **被 Supervisor 退回時**：全部 Checker 再次收到待辦（任何一位處理即可），檢查通過後重開一輪 Supervisor 推薦。
- 未指定 Checker 時本環節不存在，門控直接視為已完成。

### ③ Supervisors 推薦（會簽）

- **誰**：Coordinator 確認的全體 Supervisor，並行處理。
- **動作**：推薦／退回。退回 Checker（本輪有 Checker 時才可選）時保持「已提交」；退回 Group Leader 時流程結束，報告轉「已退回」。
- **門控**：有 Checker 而尚未檢查完成時，Supervisor 的待辦不會出現；即使繞過介面直接送出，系統層仍會拒絕。
- **聚合**：全員推薦 → 進入下一階段；任一人退回 → 立即中止本輪並依退回目標路由。

### ④ 非 NSOA：Reviewer 審批

- **誰**：負責單位涵蓋託管單位所屬學院的 Activity Application Reviewer／Delegate；無人符合時全體（§1.13）。
- **動作**：批准（流程結束、報告轉「已批准」）／ 退回（重跑 Supervisor 推薦輪次）。

### ⑤ NSOA：VPSLA 選組傳閱

- **誰**：全體 VPSLA Secretary。
- **動作**：選定傳閱小組 + 設定表態截止時間（**兩者皆必填**）／ 退回（重跑 Supervisor 推薦輪次）。

### ⑥ NSOA：VPSLA Members 審閱

- **誰**：所選小組的成員（**主席不列入審閱名單**），多人並行。
- **動作**：Approve／Neutral／Return；Return 須寫意見，並不直接退回流程。
- **更換成員**：審閱期間 Secretary 可把尚未表態成員的任務轉交另一位 VPSLA 成員（須填原因，記入審核日誌）。
- **截止**：截止排程關閉投票時，未投票者按 Neutral 結算，交 Secretary 確認共識。現行提交動作未另外按時間拒絕；排程尚未關閉時，不保證逾時提交會被阻止。Chairperson 同期可唯讀查看，不參與投票。

### ⑦ NSOA：VPSLA 共識確認

- **誰**：全體 VPSLA Secretary。
- **動作**：確認有共識（送交主席）／ 退回，須選去向：VPSLA Members（回 ⑤ 重新選組傳閱，預選上一輪小組，上一輪意見不計）或 Supervisor（重跑 Supervisor 推薦輪次）。舊版流程只有 Supervisor 一項。

### ⑧ NSOA：VPSLA Chairperson 審批

- **誰**：所選小組的主席。
- **動作**：批准（流程結束、報告轉「已批准」）／ 退回（回到 ⑦ 共識確認）。

### ⑨ 流程結束後的回寫

| 結束方式 | 報告狀態 | 附帶處理 |
|:--|:--|:--|
| 批准 | 已批准 | 清空退回原因；把本輪的出席更正寫入各場次正式名單（§1.9） |
| 退回 Group Leader | 已退回 | 記錄退回原因；**共簽狀態一併重置**，重新提交須全體 OC 再簽一輪；出席更正保留，由下一輪採用 |

兩種結束都會回寫該輪審批的結果與結束時間，供 §1.8 的跨輪次追溯使用。

---

## 5. 通知設計

待辦與通知中的環節名稱，按 2026-09 需求批註統一改稱 **Activity Report**（不再使用 Post-event Evaluation Report），並於 2026-12 按客戶提供的名稱改寫，提供三語翻譯：Coordinator Assigns Report / Checker Reviews Report / Supervisor Reviews Report / Activity Reviewer Decision / VPSLA Secretary Selects Group / VPSLA Member Reviews Report / VPSLA Secretary Checks Consensus / VPSLA Chairperson Decision（繁體依次為：協調員分派報告、審查員審核報告、活動指導審核報告、活動審核員決策、活動審核組秘書選擇小組、活動審核組成員審閱報告、活動審核組秘書檢查共識、活動審核組主席決策）。新名稱只影響顯示，不改變流程。

> 需求文檔的第一個步驟名 **Post-event Evaluation Report Submission**（現稱 Activity Report Submission）對應流程的起點（共簽完成觸發），不是待辦任務，因此不會出現在待辦列表中，也未納入上述任務名翻譯。

| 觸發點 | 接收人 |
|:--|:--|
| 發起共簽 | 全體 OC 成員（含直達簽署頁的連結） |
| 全員簽署完成、流程啟動 | Group Leader + Coordinator |
| 各審批環節到達 | 對應角色（**Checker 與 Supervisors 同時**收到） |
| 退回 Group Leader（流程結束） | 報告 OC 名單上的全體 OC、提交人，以及曾在本次審批中處理過任務的所有職員（退回者本人除外）（「活動報告已退回」） |
| 退回前一環節（Supervisor 退回 Checker、Reviewer / VPSLA Secretary 退回 Supervisor、Secretary 退回 VPSLA Members 重新審閱、Chairperson 退回 Secretary） | 曾在本次審批中處理過任務的所有人（提交人及退回者本人除外）（「活動報告已退回至前一步驟」，列明退回人、退回至的環節及原因）；被退回的環節另收一般待辦通知 |
| 審批通過 | Group Leader + 全體 OC |
| VPSLA 表態截止 | 未投票者以 Neutral 結算，流程進入 Secretary 共識確認；不是單純催辦 |
| Group Leader 開啟報告修訂輪 | 全體 OC，另加首次分派的 Checker 與 Supervisors（「活動報告需要修訂」） |

---

## 6. 權限與菜單

菜單「管理活動報告」掛在**組織者中心**下，預設授予 Group Leader 角色。功能權限分為五級，可按角色分別開放：查看報告與列表、建立草稿、儲存草稿、發起 / 撤回共簽與簽署、審批端動作。菜單權限只決定能否打開頁面；每份報告能否檢視或編輯，再按 §1.12 的名單規則判斷。

---

## 7. 與需求文檔 2.2 節的逐條對應

| 需求條目 | 落實方式 |
|:--|:--|
| 1 Group Leader 代表提交 | 建立 / 編輯 / 發起共簽三處均校驗操作者為主辦組織在活動所屬屆別的 ExCo、活動建立人或活動 OC 成員（§1.2 門檻 3、§1.12） |
| 2 全體 OC 共簽 | 分輪次的共簽快照，末簽即時啟動流程，不會出現「簽完但流程沒起」的中間態（§1.2、§1.7） |
| 3 Coordinator 角色分派 | §4① |
| 4 Checker 可選 | 未指定 Checker 時不建立該任務，門控直接放行（§1.6） |
| 5 Checker / Supervisor 同時待辦 | 並行建立兩個任務（§1.6） |
| 6 Supervisor 需待 Checker 完成 | 系統層強制門控（§1.6） |
| 7 一名 Supervisor 即可確認退回 | 會簽即時中止，其餘任務一併取消（§1.7） |
| 8 全員推薦才通過 | 會簽聚合 + 每輪重置（§1.7） |
| 9 NSOA 走 VPSLA 四環節 | §4⑤–⑧ |
| 10 非 NSOA 由 Reviewer / Delegate 審批 | §4④ |
| 11 OC 名單預載 + 差異備註 | 預載自活動成員，逐行保留「是否預載」標記與差異備註欄；手工新增而非活動登記 OC 者，差異備註必填（§1.2 門檻 7） |
| 12 PDF 匯出 | **範圍外**，見 §8 |

---

## 8. 範圍外、待確認與已知限制

### 8.1 範圍外（明確不做）

- **PDF 匯出**（需求第 12 條）：長期需求，本期不實作。
- **VPSLA 環節的 AI 摘要**：活動發布審批有，報告流程需求未要求，結構預留可後加。（多輪成員審閱已於 2026-12 加入，見 §1.5 第 7 點。）

### 8.2 待需求方確認

1. **VPSLA 表態截止**：已按上述規則實作；在目標環境驗證逾時結算、任務關閉及通知。
2. **§11 聲明的簡體中文措辭**：模板僅提供英文與繁體原文（實作時逐字沿用），簡體為新譯本。該聲明涉及學生紀律處分與法律責任，正式上線前須經需求方確認。

### 8.3 已知限制

- **NSOA 端到端待在目標環境重驗**：至少覆蓋選組、三種意見、截止結算、主席唯讀與最終決定，以及各條內部退回。
- **VPSLA 投票歷史**：中立和退回分別以 RESERVE、RETURN 記錄，不能當成批准。
- **Coordinator 的退回只有一個去向**（Group Leader），介面不提供其他選項。
- **出席依據來自已確認的名單**：報告「出席」一節只採用已確認活動日的正式名單。活動日於當日由 OC 確認或 23:59 由系統自動確認，因此活動結束後一般已全部確認；如排程曾暫停而仍有未確認的活動日，該日不會計入；若所有活動日都未確認，改以舊有方式（簽到記錄、已批准報名與嘉賓）組成，該輪的出席依據在系統內記為無法核實。

### 8.4 2026-09 需求批註的落實情況

2026-09 的需求批註（Activity Report Submission Design 20260906）中，截至 2026-10-09 已落實：

| 批註 | 落實方式 |
|:--|:--|
| 審批通過即可起草，活動結束後才可發起共簽 | §1.2 門檻 1、4 |
| 統一稱 Activity Report，並預載第 04 節活動目標 | §5 環節名稱；活動目標預載自活動申請的「活動目標闡述」，重新開啟草稿不會覆蓋已編輯內容 |

目前 p2 已併入多名 Checker、Supervisor 退回 Checker 或 Group Leader（2026-12 起不再設退回 Coordinator）、VPSLA 三選與截止、主席唯讀查看及 SAO 轉移起草權。請按第 1–5 節及操作指引驗證。SAO 轉移會把接手學生加入 OC 名單；不會自動移除原 OC。報告審批中的流程內退回與退回 Group Leader 後重新提交，應分開驗收；適用的修訂輪仍需 Checker 重新檢查。
