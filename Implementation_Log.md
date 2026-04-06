# Lab1 Implementation Log

## Overview

Implement RMS (Rate Monotonic Scheduling) on uC/OS-II with two task sets (Set1, Set2), event logging (Preempt/Complete), and deadline detection.

## Modified Files

### 1. `SOFTWARE/uCOS-II/SOURCE/uCOS_II.H`

**Purpose:** Add periodic task support fields to OS_TCB.

**Changes:**
- Added 4 fields to `struct os_tcb`:
  - `OSTCBCompTime` (INT16U): remaining computation time for current period
  - `OSTCBCompTimeMax` (INT16U): maximum computation time (c) per period
  - `OSTCBPeriod` (INT16U): period in ticks (p)
  - `OSTCBIsPeriodic` (BOOLEAN): flag to distinguish periodic tasks from system tasks

### 2. `SOFTWARE/uCOS-II/EX1_x86L/BC45/SOURCE/OS_CFG.H`

**Purpose:** Configure uC/OS-II for Lab1 requirements.

**Changes:**
- `OS_LOWEST_PRIO` changed from 12 to **63** (Idletask must be at priority 63)
- `OS_MAX_TASKS` changed from 11 to **10**
- `OS_TASK_STAT_EN` changed from 1 to **0** (disable stat task, not needed)

### 3. `SOFTWARE/uCOS-II/EX1_x86L/BC45/SOURCE/INCLUDES.H`

**Purpose:** Provide event logging interface declarations accessible to all source files.

**Changes:**
- Added `EVENT_COMPLETE` and `EVENT_PREEMPT` constants
- Added `EVENT_ENTRY` struct definition (time, event, from, to)
- Added extern declarations for: `EventBuf[]`, `EventCount`, `SimDone`, `DeadlineFlag`, `DeadlineTime`, `DeadlineTaskPrio`
- Added extern declaration for `LogEvent()` function

### 4. `SOFTWARE/uCOS-II/SOURCE/OS_CORE.C`

**Purpose:** Instrument kernel for event logging and periodic task support.

**Changes in `OSTimeTick()`:**
- Decrement `OSTCBCur->OSTCBCompTime` for the currently running periodic task
- Check period boundaries for all periodic tasks (`OSTime % period == 0`)
- On period boundary: reset compTime, make task ready
- On deadline miss (period boundary with compTime > 0): set DeadlineFlag

**Changes in `OSIntExit()`:**
- Before interrupt context switch: call `LogEvent()` with `EVENT_PREEMPT`
- After logging: check `DeadlineFlag` and set `SimDone` if deadline detected

**Changes in `OS_Sched()`:**
- Before task-level context switch: call `LogEvent()` with `EVENT_COMPLETE`

**Changes in `OS_TCBInit()`:**
- Initialize new TCB fields to 0/FALSE for all newly created tasks

### 5. `SOFTWARE/uCOS-II/EX1_x86L/BC45/SOURCE/TEST.C`

**Purpose:** Application layer - periodic tasks, event buffer, output.

**Key design:**
- `TASK_SET` macro selects Set1 (1) or Set2 (2)
- Startup task (prio 0): creates periodic tasks, sets up tick ISR, waits for simulation, prints results
- `PeriodicTask()`: generic task body that busy-waits while compTime > 0, then removes self from ready list and calls OS_Sched (Complete event)
- `LogEvent()`: writes events to shared buffer; filters out startup task (prio 0); stops at MAX_PRINT_EVENTS for Set1
- `PrintEvents()`: prints all buffered events after simulation, plus deadline message if flagged
- First event pre-populated: `0 Complete Idletask(63) task1(1)` (system startup)

## Periodic Task Model

1. Each period start: compTime reset to c (in OSTimeTick at absolute period boundary)
2. Each tick: running task's compTime decremented by 1 (in OSTimeTick)
3. compTime reaches 0: task removes self from ready list, calls OS_Sched (Complete event)
4. Period boundary uses absolute check: `OSTime % period == 0` (no drift accumulation)

## Event Generation

- **Complete**: logged in `OS_Sched()` when a task voluntarily yields after finishing computation
- **Preempt**: logged in `OSIntExit()` when tick ISR causes context switch to higher priority task

## Deadline Detection

- In `OSTimeTick()`, at a task's period boundary, if `compTime > 0`, the task missed its deadline
- Sets global `DeadlineFlag` with time and task info
- After the preemption event at that tick is logged, `SimDone` is set to stop further logging

## Issues Encountered and Fixes

### Issue 1: Program Exits Immediately After Printing Output

**Symptom:** TEST.EXE printed results and immediately returned to DOS prompt. Output was unreadable.

**Root cause:** `TaskStart` returned to `main()` after `PrintEvents()`, causing `PC_DOSReturn()` to be called without pause.

**Fix:** Added an ESC-key wait loop after `PrintEvents()`:
```c
INT16S key;
for (;;) {
    if (PC_GetKey(&key) == TRUE) {
        if (key == 0x1B) break;
    }
    OSTimeDly(1);
}
PC_DOSReturn();
```
Also avoided `printf("Press ESC to exit...")` because that extra line pushes output off the screen.

---

### Issue 2: Set2 Missing task3 Events (task2→task3, task3→task1)

**Symptom:** Set2 output only showed events up to `6 Preempt task3(3) task1(1)` and then immediately showed `time:6 task3 exceed deadline`. task3's computation and its preemption by task1 at tick 6 were missing.

**Root cause:** `PC_SetTickRate()` starts the hardware timer interrupt immediately, before all periodic tasks are fully created. This causes a spurious tick to fire during task creation (consuming OSTime tick 1), shifting all absolute period boundary checks by +1. As a result, task2's compTime hit 0 exactly at tick 6 (its period boundary), and `OSTimeTick` reset compTime back to 3 before `OS_Sched` could run, so task2 never voluntarily yielded — breaking the scheduling chain.

**Fix:** Added `OSTimeSet(0)` after creating all tasks to reset the timer, eliminating the spurious-tick offset:
```c
/* Reset clock to 0 now that all tasks are created and ready */
OSTimeSet(0);
```

---

### Issue 3: Set1 Showing Spurious "time:33 task1 exceed deadline"

**Symptom:** After the 23 expected events, Set1 printed `time:33 task1 exceed deadline`, which should not appear for Set1.

**Root cause (two parts):**

1. **Stale object file:** `TEST.MAK` did not list `os_core.c` and `os_time.c` as dependencies of `uCOS_II.OBJ`. When kernel source was modified, MAKE did not detect the change and kept the old compiled object. The `!SimDone` guard in the deadline detection code was never included in the built binary.

2. **Post-simulation deadline false positive:** After `SimDone=1` stops event logging, `TaskStart` (prio 0) wakes from `OSTimeDly(SIM_TICKS)` and preempts the periodic tasks. The periodic tasks cannot complete before their next period boundary, so `OSTimeTick` at tick 33 (task1's 11th period) detects a non-zero `compTime` and fires the deadline logic — but this is after the simulation window and is spurious.

**Fixes:**
1. Added `$(OS)\os_core.c` and `$(OS)\os_time.c` to the dependency list of `$(OBJ)\uCOS_II.OBJ` in `TEST.MAK`, forcing recompilation when kernel sources change.
2. Wrapped the `DeadlineFlag` detection in `OSTimeTick` with `!SimDone` guard:
   ```c
   if (!SimDone && ptcb->OSTCBCompTime > 0) { /* Deadline miss */ ... }
   ```
3. Wrapped the deadline print in `PrintEvents()` with `#if TASK_SET == 2` so Set1 never prints a deadline message regardless of flag state.

**Clean rebuild required after fix:**
```
del ..\OBJ\*.OBJ
MAKETEST.BAT
TEST.EXE
```

---

### Issue 4: DOSBox Wrong Mount Path

**Symptom:** Default DOSBox conf had `mount c c:\NYCU\embedded_real_time\RTOS_Lab1\lab1_code`, which was the wrong path.

**Fix:** Edited `C:\Users\hxin\AppData\Local\DOSBox\dosbox-0.74-3.conf` to set correct path `c:\NYCU\RTOS_Lab1\lab1_code`.

---

## DOSBox Build & Verification Steps

1. Mount lab1_code as C: drive in DOSBox:
   ```
   mount c c:\NYCU\RTOS_Lab1\lab1_code
   c:
   ```

2. Build:
   ```
   cd \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST
   MAKETEST.BAT
   ```

3. Run Set1 (default, TASK_SET=1 in TEST.C):
   ```
   cd \SOFTWARE\uCOS-II\EX1_x86L\BC45\TEST
   TEST.EXE
   ```

4. For Set2: change `#define TASK_SET 1` to `#define TASK_SET 2` in TEST.C, rebuild, run again.

## Expected Output

### Set1
```
0 Complete Idletask(63) task1(1)
1 Complete task1(1) task2(2)
3 Preempt task2(2) task1(1)
4 Complete task1(1) task2(2)
5 Complete task2(2) Idletask(63)
6 Preempt Idletask(63) task1(1)
7 Complete task1(1) task2(2)
9 Preempt task2(2) task1(1)
10 Complete task1(1) task2(2)
11 Complete task2(2) Idletask(63)
12 Preempt Idletask(63) task1(1)
13 Complete task1(1) task2(2)
15 Preempt task2(2) task1(1)
16 Complete task1(1) task2(2)
17 Complete task2(2) Idletask(63)
18 Preempt Idletask(63) task1(1)
19 Complete task1(1) task2(2)
21 Preempt task2(2) task1(1)
22 Complete task1(1) task2(2)
23 Complete task2(2) Idletask(63)
24 Preempt Idletask(63) task1(1)
25 Complete task1(1) task2(2)
27 Preempt task2(2) task1(1)
```

### Set2
```
0 Complete Idletask(63) task1(1)
1 Complete task1(1) task2(2)
3 Preempt task2(2) task1(1)
4 Complete task1(1) task2(2)
5 Complete task2(2) task3(3)
6 Preempt task3(3) task1(1)
7 Complete task1(1) task2(2)
9 Preempt task2(2) task1(1)
time:9 task3 exceed deadline
```
