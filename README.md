# xv6-riscv: Compile-Time Schedulers (FCFS, CFS-style) and a `getreadcount` System Call

Modifications to the [xv6-riscv](https://github.com/mit-pdos/xv6-riscv) teaching kernel that add two selectable CPU scheduling policies, per-process timing statistics, and a new system call that counts bytes read by `read()`.

The work was done in the Monsoon 2025 Operating Systems course at IIIT Hyderabad, as a hands-on exercise in kernel scheduling, system calls and kernel/user interaction.

## Overview

xv6 is a small Unix-like teaching OS from MIT, a re-implementation of Unix v6 for RISC-V. Out of the box it has processes, `fork`/`exec`/`wait`, a file system, pipes, a console, and a **round-robin scheduler**: each CPU loops over the process table and runs every `RUNNABLE` process, and a timer interrupt forces a `yield()` so each process gets a turn.

This project changes that in three ways:

1. **Selectable schedulers**: `make SCHEDULER=FCFS` or `make SCHEDULER=CFS` (default build stays round robin).
2. **Per-process accounting**: running, waiting and turnaround ticks, printed when a process exits.
3. **`getreadcount()` system call**: returns a global total of bytes successfully read through `sys_read`, exercised by `user/readcount.c`.

All changes live in [`xv6_modifications.patch`](xv6_modifications.patch) (a `git diff` against xv6-riscv). The upstream base commit is `996f6ee` ("fix start() args"); see [Obtaining the base OS](#obtaining-the-base-os).

## Repository structure

| Path | Description |
|---|---|
| `xv6_modifications.patch` | The complete change set (source of truth for this README). |
| `readcount.c` | Copy of `user/readcount.c` as added by the patch (user-space test program). |
| `report.md` | Original write-up with a 10-process benchmark of RR / FCFS / CFS. |
| `xv6-riscv.zip` | Snapshot of an xv6-riscv working tree on `996f6ee` with the patch applied, **including build artifacts** (see [Notes](#repository-notes)). |

## Patch walkthrough

### Files changed

| File | Change | Why |
|---|---|---|
| `Makefile` | `SCHEDULER=FCFS` / `CFS` add `-DFCFS` / `-DCFS` to `CFLAGS`; adds `_readcount` and `_schedulertests` to `UPROGS`. | Compile-time policy selection; build the new user programs into `fs.img`. |
| `kernel/proc.h` | Adds scheduler and accounting fields to `struct proc`; `extern struct proc proc[NPROC]`. The original struct definition is left in as a commented-out copy. | Per-process state for the policies. |
| `kernel/proc.c` | `allocproc()` initializes new fields; `kexit()` prints stats; `scheduler()` rewritten with `#if defined(FCFS)` / `#elif defined(CFS)` / `#else` (round robin); defines `total_read_bytes`. | Core of the scheduling work. |
| `kernel/trap.c` | `usertrap()` changed to `void` and now ends by calling a newly added `usertrapret()`; timer branch implements per-policy tick behaviour and CFS `vruntime` update; `clockintr()` rewritten to also update per-process counters. | Preemption policy and accounting. |
| `kernel/defs.h` | Declares `total_read_bytes` and `usertrapret()`. | Shared declarations. |
| `kernel/syscall.h`, `kernel/syscall.c` | `SYS_getreadcount` = 22 and dispatch-table entry. | Register the new syscall. |
| `kernel/sysproc.c` | `sys_getreadcount()` returns `total_read_bytes`. | Syscall body. |
| `kernel/sysfile.c` | `sys_read()` adds bytes returned by `fileread()` to `total_read_bytes` when `n > 0`. | The counting point. |
| `user/user.h`, `user/usys.pl` | Prototype `uint64 getreadcount(void)` and stub generator entry. | User-space side of the syscall. |
| `user/readcount.c` (new) | Test program for the syscall. | See below. |
| `user/schedulertests.c` (new) | Forks 10 CPU-bound children and prints per-child and total times. Contains large commented-out older versions. | Workload used for the benchmark in `report.md`. |

### New `struct proc` fields

| Field | Used by | Meaning |
|---|---|---|
| `ctime` | FCFS | Tick count at creation (arrival order). |
| `nice`, `vruntime`, `ticks_ran`, `time_slice` | CFS | Priority, virtual runtime, ticks used in the current slice, slice length. |
| `creation_time`, `exit_time`, `running_time`, `waiting_time` | Accounting | Ticks at creation/exit; ticks spent `RUNNING` / `RUNNABLE`. |

`creation_time` duplicates `ctime`. All fields are zero/tick-initialized in `allocproc()`; `nice` is always 0 because nothing in the patch lets user space change it.

### Scheduling implementation

All three policies are inside `scheduler()` in `kernel/proc.c`, chosen at compile time.

| Policy | Selection | Slice / preemption (as written) |
|---|---|---|
| **Round robin** (default) | Walk the table, run each `RUNNABLE` process in index order. | `usertrap()` calls `yield()` on every timer tick. |
| **FCFS** | Scan for the `RUNNABLE` process with the smallest `ctime`; run it. | Timer branch does nothing for FCFS (see limitations). |
| **CFS-style** | Scan for the `RUNNABLE` process with the smallest `vruntime`. Slice = `48 / num_runnable`, minimum 3 ticks. Prints runnable PIDs and their `vruntime` on every scheduling decision. | On each timer tick the running process's `vruntime += (1024*100)/weight`; `weight` starts at 1024 and is scaled by 4/5 (or 5/4) per `nice` step. `yield()` when `ticks_ran >= time_slice`. |

Note `ticks_ran` is incremented only in the CFS branch, and `time_slice`/`ticks_ran` are reset in `scheduler()` each time a process is picked. With `nice == 0`, `vruntime` grows by 100 per tick for every process, so the policy reduces to "lowest accumulated ticks first".

```mermaid
flowchart TD
    A[scheduler loop on each CPU] --> B{compile-time policy}
    B -->|default| C[next RUNNABLE in table order]
    B -->|FCFS| D[RUNNABLE with min ctime]
    B -->|CFS| E[RUNNABLE with min vruntime<br/>set time_slice = 48 / N, min 3]
    C --> F[state = RUNNING, swtch to process]
    D --> F
    E --> F
    F --> G[timer interrupt -> usertrap]
    G --> H{policy}
    H -->|CFS| I[vruntime += ..., ticks_ran++]
    I --> J{ticks_ran >= time_slice?}
    J -->|yes| K[yield: RUNNABLE, swtch to scheduler]
    J -->|no| L[return to user]
    H -->|RR| K
    H -->|FCFS| L
    K --> A
```

### Process accounting

`clockintr()` runs on each timer interrupt; under `tickslock` it increments `ticks`, then walks the whole process table and increments `running_time` for `RUNNING` processes and `waiting_time` for `RUNNABLE` ones. `kexit()` records `exit_time` and prints:

```
Process <pid> stats: Running=<n>, Waiting=<n>, Turnaround=<n>
```

Turnaround = `exit_time - creation_time`. Accounting is in timer ticks (the timer is programmed for about 1,000,000 cycles, roughly 0.1 s under QEMU).

### Trap-path changes

`usertrap()` was rewritten: it returns `void`, uses `p->killed` directly instead of `killed()`/`setkilled()`, drops the lazy-allocation page-fault branch (`vmfault`), and finishes with `usertrapret()`, a new function in `trap.c` that duplicates the logic of the upstream `prepare_return()` and jumps to `userret`. It also adds `#include <stdlib.h>` (not a kernel header). Upstream's trampoline returns the user `satp` from `usertrap()`; these edits depart from that convention (see limitations).

## `readcount.c`

A **user-space test program** (the same code as `user/readcount.c` in the patch). It is the only consumer of the new `getreadcount` system call.

Flow:

1. `getreadcount()` and print the initial value.
2. Create `dummyfile.txt` and write 100 `.` characters.
3. Reopen it and `read(fd, buf, 100)`.
4. `getreadcount()` again; print `SUCCESS: Read count increased by 100!` if `final == initial + 100`, otherwise `FAILURE: ...` on stderr.

Kernel path: `getreadcount()` stub (from `usys.pl`) → `ecall` with syscall number 22 → `syscall()` dispatch → `sys_getreadcount()` returns `total_read_bytes`. That variable is incremented in `sys_read()` by the return value of `fileread()`. It is a single global, so it counts all processes' reads system-wide, not just the caller's, and it is incremented without a lock. The test demonstrates the syscall plumbing (number, table, stub, handler) and kernel/user data flow. The exact `+100` check can fail if another process reads concurrently (for example the shell reading console input).

## Concepts demonstrated

Process states and the `RUNNABLE`→`RUNNING` transitions; context switching via `swtch`; per-CPU scheduler loop; preemption via timer interrupt and `yield()`; non-preemptive vs. preemptive policies; virtual-runtime fair-share idea; turnaround/waiting/running time accounting; adding a system call across kernel and user space; the RISC-V trap path.

## Prerequisites

- RISC-V GCC toolchain (`riscv64-unknown-elf-gcc` or `riscv64-linux-gnu-gcc`), `make`, `perl`
- `qemu-system-riscv64`

See the upstream xv6-riscv README for exact package names.

## Obtaining the base OS

The patch is a `git diff` whose paths are relative to the xv6-riscv root. The bundled zip shows it was made on upstream commit `996f6ee` ("fix start() args"); other upstream versions may not apply cleanly.

```bash
git clone https://github.com/mit-pdos/xv6-riscv.git
cd xv6-riscv
git checkout 996f6ee
git apply --check ../xv6_modifications.patch   # dry run
git apply ../xv6_modifications.patch
```

I have not re-run these steps while writing this documentation; the commit hash comes from the bundled zip's `.git` history.

## Build and run

```bash
make qemu                    # default round robin
make qemu SCHEDULER=FCFS     # FCFS
make qemu SCHEDULER=CFS      # CFS-style
make clean                   # when switching policy
```

The Makefile defaults to 3 CPUs (`CPUS := 3`); `report.md` states its measurements used a single CPU, so use `make qemu CPUS=1 SCHEDULER=...` to reproduce that setup. Inside xv6:

```
$ readcount
$ schedulertests
```

`readcount` should print the initial and final counts and the SUCCESS line. `schedulertests` prints each child's start/finish, its runtime in ticks, the kernel's per-process stats lines, and the total time. `report.md` reports (10 children): total completion 125 / 153 / 135 ticks for RR / FCFS / CFS, with average waiting 108.0 / 72.7 / 119.6 ticks. These are the original author's measurements and I did not reproduce them.

## Known limitations and implementation concerns

Found by source inspection only; nothing was built or run, and none of it was fixed.

- **FCFS is not actually non-preemptive.** `usertrap()` ends with an unconditional `if(which_dev == 2) yield();`, which applies to every policy, so a timer tick also yields under FCFS (and also after CFS's own check). `kerneltrap()` is unchanged from upstream and may yield too. Conclusions about FCFS vs. CFS behaviour should be treated cautiously.
- **FCFS and CFS never `wfi`.** The upstream idle path (`intr_off()` / `wfi`) was removed; idle CPUs busy-spin. The CFS branch also prints on every scheduling decision, which is expensive and affects timing.
- **Multi-CPU behaviour.** The selection scans read `state` without holding `p->lock`, and state is re-checked only after locking. `clockintr()` lost the `cpuid() == 0` guard, so with several CPUs `ticks` advances once per CPU per interval. `clockintr()` takes `p->lock` while holding `tickslock`, and `allocproc()` takes `tickslock` while holding `p->lock`: a possible lock-order inversion.
- **CFS simplifications.** `nice` is never settable; new processes start at `vruntime = 0` (they can monopolize the CPU until they catch up); the weight arithmetic is integer approximations rather than Linux's weight table; no red-black tree (linear scan). Starvation-freedom and fairness are not demonstrated by the evidence here.
- **Trap path divergence.** `usertrap()` no longer returns `satp` to the trampoline, `vmfault` handling was removed, `<stdlib.h>` is included in kernel code, and `usertrapret()` duplicates `prepare_return()` (still declared). Whether this builds cleanly on every toolchain is unverified.
- **`getreadcount`**: global, unsynchronized counter; counts all processes.
- `report.md`'s claims about CFS overhead are the author's interpretation, not profiled.
- Leftover clutter in the patch: a commented-out duplicate `struct proc`, a duplicated comment block, large commented-out blocks in `schedulertests.c`.

## Repository notes

- `xv6-riscv.zip` (about 20 MB) contains compiled objects (`*.o`), `fs.img`, and an embedded `.git` directory. It is redundant with the patch plus upstream; consider removing it from version control.
- No credentials or personal data were found in the tracked files.


