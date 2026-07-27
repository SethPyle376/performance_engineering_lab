# Week 01 Performance Tool Study

## vmstat

- Virtual Memory Statistics
- Information about processes, memory, paging, block IO, traps, and CPU activity.
- First sample gives averages since the last reboot. Additional samples give information on a sampling period of time.
- Process Reporting
    - r: processes waiting for run time
    - b: processes in uninterruptible sleep
- Memory Reporting
    - swpd: amount of swap memory used
    - free: amount of idle memory
    - buff: amount of memory used as buffers
        - what are buffers in this context?
            - Block device metadata/filesystem bookkeeping
            - Small on modern linux because old buffer-cache role is now handled by page cache
    - cache: amount of memory used as cache
        - what is cache in this context?
            - Page cache for files read from disk
    - default unit is kilobytes
- vmstat {delay} {count}
    - delay: time in seconds between updates
    - count: number of updates to display
        - defaults to 1 if delay isn't specified, defaults to infinite if it is
- I captured a number of vmstat samples
    - I observed about 2Gb being used for cache with about 400Mb memory free
    - I observed about 3% of cpu time spent in user space, 1% in system space, and 96% idle
        - 1 sample reported 1% of cpu time spent in iowait
    - Samples showed no swap activity
    - Some samples showed 1-3 processes waiting for run time, but most samples showed 0

## pidstat

- Process Statistics
- Information about CPU, memory, and IO usage for processes
- Takes interval and count arguments like vmstat
- Can be given a command to execute and monitor
- Can monitor all processes with a given command name
- I captured a number of pidstat samples of the liquidsoap server running on worker-node-3
    - On average it used 15% of 1 logical core (system has 8 logical cores, so really about 1.8% total)
        - 14.19% of cpu time was spent in user space
        - 1% of cpu time was spent in system space
        - 0% of cpu time was spent in wait
    - 33.37 context switches per second, 0.7 involuntary context switches per second

## /proc/{pid}/stat
- Observed:
    - Command Name
    - PID
    - State
    - Thread Count
    - Voluntary/Involuntary Context Switch counts

## perf
- Ran perf against the liquidsoap server on worker-node-3
    - Observed:
        - About 0.148 CPUs utilized on average
            - 2.173B cycles on 1.47GHZ reported CPU frequency
        - Instruction count
        - Instruction per cycle (IPC)
        - Branch instruction count
            - Branch misses (2.69% of branches)
        - Context Switches (401)
        - CPU Migrations (19)
        - Page Faults (0)
