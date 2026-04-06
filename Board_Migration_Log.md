# Board Migration Log (Nios II / uC-OSII)

## 文件目的

這份文件專門記錄「從 DOSBox 版本移植到 Nios II 板子」過程中的困難、根因、修正方式與驗證結果。

---

## 環境與前提

- Workspace: `C:\NYCU\RTOS_Lab1`
- 目標專案型態: `test` (application) + `test_bsp` (BSP)
- 核心來源: DOSBox 可運作版本 (`Lab1_code`)
- 板端工具鏈: Nios II IDE (Eclipse) + BSP auto-generated from `.sopcinfo`

---

## 目前移植策略

1. 以 Nios II 原生 BSP 結構為主。
2. 僅移植 Lab1 必要差異（TCB 欄位、OS 核心插樁、應用層任務模型）。
3. 避免整包覆蓋 DOSBox 檔案到 BSP（會破壞 Nios 相容性）。

---

## 問題記錄

### [BM-001] 直接覆蓋 BSP 核心檔導致編譯大量錯誤

- 現象:
  - `alt_exit.c` 出現 `OS_FALSE undeclared`
  - `os_cfg.h` 大量 `redefined` 警告
  - make 連鎖失敗（`make: *** ... Error 1`）
- 根因:
  - 把 DOSBox 版本的 `uCOS_II.H / OS_CFG.H / OS_CORE.C` 直接覆蓋到 Nios BSP。
  - Nios BSP 與 DOSBox 版設定/巨集來源不同，導致 HAL 與 OS 設定衝突。
- 修正:
  - 改成「Nios 原生檔為底 + 精準移植 Lab1 差異」：
    - 在 `ucos_ii.h` 增加 Lab1 週期欄位與 LogEvent 介面。
    - 在 `os_core.c` 只插入 `OSTimeTick / OSIntExit / OS_Sched / OS_TCBInit` 的 Lab1 邏輯。
    - 保留 Nios 版 `os_cfg.h` 結構（避免重新定義衝突）。
- 狀態: 已解

### [BM-002] 執行結果提早 deadline（`time:6 task1 exceed deadline`）

- 現象:
  - 輸出只到：
    - `0 Complete Idletask(63) task1(1)`
    - `1 Complete task1(1) task2(2)`
    - `3 Preempt task2(2) task1(1)`
    - `time:6 task1 exceed deadline`
  - 與目標 Set2 不符（應先出現 `4 Complete ...`、`5 Complete ...`、`6 Preempt ...`）。
- 根因:
  - `PeriodicTask` 用 busy-wait 直接讀 `OSTCBCur->OSTCBCompTime`。
  - 在 Nios GCC 最佳化下，該讀值可能被暫存/重排，造成 task completion 時機錯亂。
- 修正:
  - 建 task 時以 `pdata` 帶入自身 prio（1/2/3）。
  - `PeriodicTask` 內改抓自己的 TCB (`me = OSTCBPrioTbl[prio]`)。
  - 迴圈判斷改為 `volatile` 讀取 `me->OSTCBCompTime`。
  - 自行從 ready list 移除也改用 `me`，避免依賴 `OSTCBCur`。
- 狀態: 已修正，需再次板上驗證

### [BM-003] Set2 輸出序列與預期不一致風險

- 現象:
  - 目前曾出現提早 deadline，顯示週期邊界與完成事件先後可能被破壞。
- 可能根因:
  - task context 與 tick context 對 compTime 的讀寫競態。
  - 初始化時序造成起始 tick 偏移。
- 已採措施:
  - `OSTimeSet(0)` 於任務建立完後重設系統時間。
  - deadline 判斷受 `SimDone` 保護，避免結束後假陽性。
- 狀態: 監控中

### [BM-004] Set1 在 time=5 多一筆事件（顯示 task(?)）

- 現象:
  - Set1 輸出在 `5 Complete task2(2) Idletask(63)` 前後出現額外事件：
    - `5 Complete task2(2) task(?)`
    - `5 Complete task(?) Idletask(63)`
- 根因:
  - Nios BSP 啟用了系統背景任務（常見為統計 task，priority 62）。
  - Lab1 事件記錄原本未過濾背景任務，導致背景任務切換也被記錄。
- 修正:
  - 在 `hello_ucosii.c` 的 `LogEvent()` 增加 priority 白名單過濾：
    - Set1 只接受 `1, 2, 63`
    - Set2 只接受 `1, 2, 3, 63`
  - 新增 `IsTrackedPrio()`，過濾所有非 Lab 任務切換事件。
- 驗證結果:
  - 額外 `task(?)` 事件可被濾除，但先前版本會連 `5 Complete task2(2) Idletask(63)` 一起濾掉。
- 狀態: 已修正（進一步優化）

### [BM-005] Set1 的 time=5 事件被誤濾除

- 現象:
  - Set1 輸出中 `5 Complete task2(2) Idletask(63)` 消失。
- 根因:
  - 過濾邏輯僅接受 from/to 皆為追蹤任務。
  - 當實際切換是 `task2 -> 系統任務 -> idle` 時，兩筆都被丟棄。
- 修正:
  - 在 `LogEvent()` 加入「橋接模式」：
    - 若 `tracked -> untracked`，暫存 from/time/event。
    - 若同時間同事件出現 `untracked -> tracked`，合併成 `tracked -> tracked`。
  - 這樣可隱藏系統任務，同時保留規格要求的 Lab 事件。
- 驗證結果:
  - 待重新 Build/Run 確認 `time=5` 恢復，且無 `task(?)`。
- 狀態: 已修正，待驗證

---

## 目前可直接覆蓋檔案

- `NIOS2_Board_Migration_Package/to_test/hello_ucosii.c` -> `test/hello_ucosii.c`
- `NIOS2_Board_Migration_Package/to_test_bsp/UCOSII/inc/ucos_ii.h` -> `test_bsp/UCOSII/inc/ucos_ii.h`
- `NIOS2_Board_Migration_Package/to_test_bsp/UCOSII/src/os_core.c` -> `test_bsp/UCOSII/src/os_core.c`
- `NIOS2_Board_Migration_Package/to_test_bsp/UCOSII/inc/os_cfg.h` -> `test_bsp/UCOSII/inc/os_cfg.h`

---

## 驗證流程（每次覆蓋後都做）

1. Generate BSP
2. Build `test_bsp`
3. Build `test`
4. Run As -> Nios II Hardware
5. 比對 Console 與目標輸出

---

## 目標輸出（Set2）

1. `0 Complete Idletask(63) task1(1)`
2. `1 Complete task1(1) task2(2)`
3. `3 Preempt task2(2) task1(1)`
4. `4 Complete task1(1) task2(2)`
5. `5 Complete task2(2) task3(3)`
6. `6 Preempt task3(3) task1(1)`
7. `7 Complete task1(1) task2(2)`
8. `9 Preempt task2(2) task1(1)`
9. `time:9 task3 exceed deadline`

---

## 待辦

- [ ] 用最新四檔重新覆蓋並執行一次完整板上測試
- [ ] 貼上最新 Console 結果到本文件
- [ ] 若仍偏差，記錄偏差行號與時間點後回推 `OSTimeTick` 與 `OS_Sched` 先後順序

---

## 維護規範（之後每次新增一筆）

每次新增請用以下格式：

- 編號: `BM-xxx`
- 日期: `YYYY-MM-DD`
- 現象:
- 根因:
- 修正:
- 驗證結果:
- 狀態: `已解 / 追蹤中 / 待處理`
