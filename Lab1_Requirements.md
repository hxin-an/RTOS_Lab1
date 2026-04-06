# Lab1 Agent 任務規格書

## 1. 受文者與目的

本文件受文者是 Agent。
你將只拿到：
1. `Lab1_code` 資料夾（內含標準 uC/OS-II 原始碼）
2. 本文件

你不會拿到任何既有 Lab1 程式碼，必須從零完成 Lab1。

## 2. 固定流程 (不可改)

1. 第一階段：你必須直接在 lab1_code 內修改實作，並持續維護 Implementation_Log.md。
2. 第一階段：你必須把 DOSBox 驗證步驟與結果寫入 Implementation_Log.md。
3. 第一階段：委託方在 DOSBox 驗證是否正確。
4. 第二階段：只有在 DOSBox 驗證通過後，你才可以交付 VM/板子用資料夾。
5. 第二階段：你必須提供可直接執行的 VM/板子燒錄指引，並引導委託方完成燒錄。

註：板子與燒錄動作不由你執行。

補充：未通過 DOSBox 驗證前，不得進入第二階段交付。

## 3. 功能需求

### FR-1 啟動

程式需正常啟動並進入多工，不可一開始就黑屏卡死。

### FR-2 Periodic Task 模型 (明確定義)

每個 periodic task 必須遵守：
1. 每個 period 起點將 compTime 重設為 c。
2. 每個 tick 只要該 task 正在執行就消耗 1 單位 compTime。
3. compTime 歸零後才視為本 period 計算完成。
4. 下一個週期起點必須用絕對 period 邊界推進，不可用會累積漂移的相對推進。

### FR-2.1 Task Set 固定定義

Set1 使用以下任務集合：
1. task1(1): (c=1, p=3)
2. task2(2): (c=3, p=6)
3. Idletask(63)
4. task3(3) 在 Set1 必須關閉

Set2 使用以下任務集合：
1. task1(1): (c=1, p=3)
2. task2(2): (c=3, p=6)
3. task3(3): (c=4, p=9)
4. Idletask(63)

### FR-3 事件欄位 (必含)

每筆事件必須包含且僅包含：
1. Time
2. Event
3. From
4. To

### FR-4 Event 類型限制

Event 僅允許：
1. Preempt
2. Complete

### FR-5 合法 Task/優先權限制

From/To 欄位以「優先權數值」為準，不以名稱字串為準。

固定對應：
1. task1(1)
2. task2(2)
3. task3(3)
4. Idletask(63)

Set1 時，From/To 只允許出現：
1. task1(1)
2. task2(2)
3. Idletask(63)

Set2 時，From/To 只允許出現：
1. task1(1)
2. task2(2)
3. task3(3)
4. Idletask(63)

### FR-6 輸出格式

事件行格式固定為：
`<time> <Event> <from> <to>`

deadline 行格式固定為：
`time:<t> task<n> exceed deadline`

### FR-7 停止條件

跑完一頁即可停止。

具體停止點：
1. Set1：印完本文件第 5.1 節最後一行即停止。
2. Set2：印出 deadline 行後即停止。

## 4. 技術限制 (由 Lab1_Notes 提煉)

1. 不可在 ISR 直接呼叫 printf。
2. 事件需先寫入共享緩衝區，再由輸出任務印出。
3. 緩衝區讀寫需用臨界區保護。
4. 核心插樁至少涵蓋：
   - OSTimeTick: 遞減 compTime
   - OSIntExit: 記錄 Preempt
   - OS_Sched: 記錄 Complete
5. 任務控制塊需有 compTime 與 period 欄位，必要時加入 startTime 用於週期邊界控制。

## 5. 標準答案 (必須完全一致)

### 5.1 Set1 目標輸出

1. 0 Complete Idletask(63) task1(1)
2. 1 Complete task1(1) task2(2)
3. 3 Preempt task2(2) task1(1)
4. 4 Complete task1(1) task2(2)
5. 5 Complete task2(2) Idletask(63)
6. 6 Preempt Idletask(63) task1(1)
7. 7 Complete task1(1) task2(2)
8. 9 Preempt task2(2) task1(1)
9. 10 Complete task1(1) task2(2)
10. 11 Complete task2(2) Idletask(63)
11. 12 Preempt Idletask(63) task1(1)
12. 13 Complete task1(1) task2(2)
13. 15 Preempt task2(2) task1(1)
14. 16 Complete task1(1) task2(2)
15. 17 Complete task2(2) Idletask(63)
16. 18 Preempt Idletask(63) task1(1)
17. 19 Complete task1(1) task2(2)
18. 21 Preempt task2(2) task1(1)
19. 22 Complete task1(1) task2(2)
20. 23 Complete task2(2) Idletask(63)
21. 24 Preempt Idletask(63) task1(1)
22. 25 Complete task1(1) task2(2)
23. 27 Preempt task2(2) task1(1)

### 5.2 Set2 目標輸出

1. 0 Complete Idletask(63) task1(1)
2. 1 Complete task1(1) task2(2)
3. 3 Preempt task2(2) task1(1)
4. 4 Complete task1(1) task2(2)
5. 5 Complete task2(2) task3(3)
6. 6 Preempt task3(3) task1(1)
7. 7 Complete task1(1) task2(2)
8. 9 Preempt task2(2) task1(1)
9. time:9 task3 exceed deadline

## 6. 驗收規則

1. Set1 與 Set2 必須逐行對齊事件順序與內容；時間欄位允許整體平移（固定 offset）。
2. 欄位不可缺漏，不可增加額外欄位。
3. From/To 不可出現規格外 task。
4. 必須在 FR-7 規定時機停止。
5. Set2 在 `time:9 task3 exceed deadline` 之後不得再輸出任何事件行或額外訊息。
6. 若無完整 Implementation_Log.md 更新紀錄，視為未完成第一階段。
7. 若未先通過 DOSBox 驗證即交付 VM/板子資料，視為不合格交付。

## 7. 交付內容 (精簡版)

只需要交三樣：
1. lab1_code/（已修改完成的程式碼）
2. Implementation_Log.md（開發歷程）
3. REPORT.md（給委託方操作與驗證）

其中 REPORT.md 必須包含：
1. 修改檔案清單與修改目的
2. Set1/Set2 的 DOSBox 驗證步驟與結果
3. 要貼到初始化專案的檔案對應表（來源路徑 -> 目標路徑）
4. 板子流程的 PDF 章節對照與最少必要補充

## 8. 板子流程 (PDF 優先)

板子操作以以下文件為主：
`uCOS2 NIOS2 on altera+VM 環境操作步驟.pdf`

Agent 必須先閱讀 PDF，再在聊天框引導委託方操作。

REPORT.md 至少需補充以下項目（PDF 未必直接寫清楚的部分）：
1. 預設專案型態：test + test_bsp
2. 本次交付檔案要貼到 test / test_bsp 的具體路徑
4. Build 與 Run 的最終檢查點（看到什麼算成功）

## 9. 建議修改檔案範圍 (避免亂改)

優先在以下位置修改：
1. 應用層 task 檔案（例如 TEST.C）
2. uC/OS 核心中與 Lab1 相關的檔案：
   - OS_CORE.C
   - OS_TIME.C
   - uCOS_II.H

除非必要，不要改與 Lab1 無關的子系統。

## 10. 禁止事項

1. 不可要求委託方提供既有 Lab1 實作
2. 不可用假資料印出標準答案
3. 不可跳過 DOSBox 驗證
4. 不可只交說明不交可貼上的已修改檔案
