XV6 Scheduler Implementation Report
===================================

This report details the implementation and performance analysis of two new scheduling policies, First-Come-First-Serve (FCFS) and a simplified Completely Fair Scheduler (CFS), within the xv6-riscv operating system. The schedulers are selectable at compile time via a Makefile flag.

**Implementation Details**
--------------------------

To support the new schedulers and to accurately measure performance, several changes were made to the kernel's core process management structures.

### **Core Data Structure: struct proc**

The primary changes were made to the process control block, struct proc, located in kernel/proc.h. The following fields were added:

*   **For FCFS Scheduling:**
    
    *   uint64 ctime: Stores the system tick value at the moment of process creation, used to determine arrival order.
        
*   **For Completely Fair Scheduling (CFS):**
    
    *   int nice: An integer to set process priority.
        
    *   uint64 vruntime: Tracks the virtual runtime of a process to ensure fairness.
        
    *   uint ticks\_ran: Counts the number of ticks a process has run in its current time slice.
        
    *   uint time\_slice: Stores the calculated duration for the current time slice.
        
*   **For Performance Measurement:**
    
    *   uint64 creation\_time: Records when the process was created.
        
    *   uint64 exit\_time: Records when the process calls exit.
        
    *   uint64 running\_time: A counter for total ticks spent in the RUNNING state.
        
    *   uint64 waiting\_time: A counter for total ticks spent in the RUNNABLE state (i.e., waiting for the CPU).
        

These fields are initialized in the allocproc() function in kernel/proc.c. The performance counters are updated on every system tick within the clockintr() function in kernel/trap.c, and the final statistics are printed upon process termination in the kexit() function in kernel/proc.c.

**Scheduling Policies**
-----------------------

### **First-Come-First-Serve (FCFS)**

FCFS is a non-preemptive scheduling algorithm where the process that requests the CPU first is allocated the CPU first. Processes are executed to completion in the order of their arrival.

*   **Implementation:** The scheduler() function in kernel/proc.c was modified. When compiled with the SCHEDULER=FCFS flag, it iterates through the process table to find the RUNNABLE process with the lowest ctime (creation time). This process is then run until it either finishes its execution or voluntarily gives up the CPU (e.g., for I/O), at which point the scheduler finds the next process in line.
    

### **Completely Fair Scheduler (CFS)**

CFS is a preemptive scheduling algorithm designed to provide a fair share of CPU time to all processes. It achieves this by always giving the CPU to the process that has had the least amount of time on the processor so far.

*   **Implementation:** When compiled with SCHEDULER=CFS, the scheduler() function selects the RUNNABLE process with the minimum vruntime. The process's time\_slice is calculated dynamically based on a target latency (48 ticks) and the number of runnable processes. In the timer interrupt handler in trap.c, the running process's vruntime is increased, and it is preempted if its time\_slice is exhausted, ensuring fairness.

**Performance Analysis**
------------------------

The performance of the default Round Robin (RR), FCFS, and CFS schedulers was measured using a test program that launches 10 CPU-intensive child processes on a single CPU.

*   **Running Time:** The total ticks a process spent executing on the CPU.
    
*   **Waiting Time:** The total ticks a process was ready to run but waiting for the CPU.
    
*   **Turnaround Time:** The total ticks from process creation to its completion.
    

| Scheduler                | Total Completion Time (ticks) | Average Running Time (ticks) | Average Waiting Time (ticks) | Average Turnaround Time (ticks) |
|--------------------------|------------------------------|------------------------------|------------------------------|---------------------------------|
| **Default (Round Robin)**| 125                          | 12.3                         | 108.0                        | 120.3                           |
| **FCFS**                 | 153                          | 15.3                         | 72.7                         | 88.0                            |
| **CFS**                  | 135                          | 13.6                         | 119.6                        | 133.2

### **Analysis of Results**

*   **Default (Round Robin):** This scheduler achieved the **fastest overall completion time (125 ticks)**. Its simple preemptive nature ensures all processes make progress concurrently, making it highly responsive. However, this comes at the cost of a **very high average waiting time (108.0 ticks)**, as each process spends most of its life waiting for its next turn. This confirms its design for responsiveness and preventing starvation, rather than optimizing for batch job completion.
    
*   **First-Come-First-Serve (FCFS):** This non-preemptive scheduler had the **slowest completion time (153 ticks)** due to the "convoy effect," where processes must wait for all preceding jobs to finish. This leads to the **lowest average waiting time (72.7 ticks)**, although this average is skewed; the first process waits 0 ticks while the last waits 139 ticks. The longer average running time (15.3 ticks) reflects the lower context-switching overhead.
    
*   **Completely Fair Scheduler (CFS):** The CFS scheduler's performance sits between RR and FCFS, with a total completion time of **135 ticks**. Its goal of fairness results in frequent preemptions, similar to Round Robin, leading to the **highest average waiting time of all three schedulers (119.6 ticks)**. This demonstrates that while CFS successfully prevents starvation and provides fair CPU access, the overhead of its more complex vruntime calculations makes it slightly less efficient for this specific workload than the simpler Round Robin algorithm.