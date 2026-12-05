# CPU Scheduling Simulation

A small C++ program that simulates CPU scheduling algorithms on a fixed set of processes. For
each process it computes completion time, turnaround time and waiting time, and prints a
Gantt-style timeline showing when each process starts (or resumes) running on the CPU. It was
written as a learning exercise in operating-system scheduling and modern C++ (lambdas, structured
bindings, `std::priority_queue` with `std::greater<>`).

## Algorithms

All three are implemented in `main.cpp`:

| Function | Algorithm |
|---|---|
| `simulating_FDFS` | First-Come, First-Served (non-preemptive, ties broken by PID) |
| `preemptive_SJF` | Preemptive Shortest Job First (Shortest Remaining Time First), using a min-heap on remaining burst time |
| `preemptive_priority` | Preemptive priority scheduling, using a min-heap on priority (lower number = higher priority) |

The preemptive algorithms advance time in 1-unit steps and re-pick the best ready process each
step.

## Tech stack

- C++17 (uses structured bindings and `<bits/stdc++.h>`, so GCC is the expected compiler)

## Project structure

```
main.cpp            Process struct, the three schedulers, result printing and main()
run.sh              Compiles main.cpp with g++ and runs it
what_i_learnt.txt   Personal notes from building the project
```

## Build and run

```bash
g++ -std=c++17 main.cpp -o cpu_schedule_simulation
./cpu_schedule_simulation
```

Or use the script, which compiles to `a.out` and runs it:

```bash
./run.sh
```

## Usage

The process list and the algorithm to run are hard-coded in `main()`. Each process is
`{pid, arrival_time, burst_time, burst_orig, priority}` (`burst_orig` should equal
`burst_time`; it keeps the original burst while the preemptive schedulers count it down):

```cpp
vector<Process> processes = {
    {1, 0, 5, 5, 2},
    {2, 1, 3, 3, 1},
    {3, 2, 8, 8, 4},
    {4, 3, 6, 6, 3}
};
preemptive_SJF(processes);
```

To try another algorithm, replace the call with `simulating_FDFS(processes)` or
`preemptive_priority(processes)` and recompile.

### Example output (preemptive SJF)

```
Simulating Preemptive SJF Scheduling Algorithm
processes
PID	AT	BT	PRI	CT	TAT	WT
1	0	5	2	8	8	3
2	1	3	1	4	3	0
3	2	8	4	22	20	12
4	3	6	3	14	11	5
waiting time
 P1 =0
 P2 =1
 P1 =4
 P4 =8
 P3 =14
```

Columns: AT = arrival time, BT = burst time, PRI = priority, CT = completion time,
TAT = turnaround time (CT − AT), WT = waiting time (TAT − BT). The list after the table is the
timeline: each line is a process and the time it started or resumed running.

## Limitations

- Processes and the algorithm choice are hard-coded; there is no input file or CLI.
- Only one algorithm runs per execution (the functions modify the process list in place).
- The timeline section is labelled "waiting time" but actually shows start/resume times.
- Average turnaround and waiting times are summed in `print_result` but not printed.
- No Round Robin or non-preemptive SJF implementation yet.

## Author

Adnan Waasi
