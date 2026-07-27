# Systems Performance Chapter 4 Observability Tools

## Static Performance Tools
Examine attributes of system at rest rather than under load.

## Crisis Tools
Tools good to have installed in the event of a system failure. Can be difficult to install after a system failure. ps, vmstat, top, etc...

## Tool Types

### System Wide

Monitor stats of the entire system. Examples include: vmstat, iostat, sar

### Per Process

Monitor stats of individual process(es). Examples include: ps, top, pidstat

### Counter Based vs Event Based

Event based tools work by reacting to events that occur in the system or taking samples of the system at regular intervals.

Counter based tools work by counting the number of occurrences of specific events over time. These are typically just unsigned integers that are incremented when events occur.

## Profiling

Profiling typically involves sampling the system at regular intervals to snapshot its behavior.

CPU profilers collect the current instructino pointer to determine where the cpu is spending its time.

Profiling can also be based on untimed events.

Some system wide profiling tools: perf, profile

Some per process profiling tools: gprof, cachegrind, Java Flight Recorder

## Tracing

Instruments every occurence of an event. Stores event based details for later analysis.

Similar to profiling but with the intent of capturing ever occurence of an event rather than sampling.

System wide tracing tools: tcpdump, execsnoop, perf, ftrace

Per process tracing tools: gdb, strace

## Monitoring

Record statistics continuously over time.

Think Prometheus/Grafana

## Observability Sources

- /proc for per process counters
- /proc, /sys for system wide counters
- /sys device config and counters

## /proc/{pid}

File system interface for kernel stats by pid. Each pid has a number of files with info/stats about the process.

```
sudo ls /proc/3898311
arch_status  auxv	cmdline	 cpu_resctrl_groups  environ  fdinfo	ksm_merging_pages  loginuid   mem	mountstats  numa_maps	oom_score_adj  personality  sched      setgroups     stack  status   timens_offsets  uid_map
attr	    cgroup	comm		 cpuset	     exe      gid_map	ksm_stat	  map_files  mountinfo  net	    oom_adj	pagemap        projid_map   schedstat  smaps	    stat   syscall  timers	    wchan
autogroup    clear_refs  coredump_filter  cwd		     fd       io	limits		  maps       mounts	ns	    oom_score	patch_state    root	   sessionid  smaps_rollup  statm  task     timerslack_ns
```


## /sys

Originally designed for driver stats but evolved over time to include any stats that the kernel wants to expose to userspace. Can be used for both system wide and per process stats.


## Delay Accounting

Linux systems using CONFIG_TASK_DELAY_ACCT will track time in different states for each process.

Those states are:
- Scheduler delay: time spent waiting to be scheduled
- I/O delay: time spent waiting for I/O to complete
- Swapping delay: time spent waiting for memory to be swapped in/out
- Memory Reclamation delay: time spent waiting for memory to be reclaimed

Stats can be fetched with taskstats

## netlink

Special socket address family for fetching kernel info. Used by opening a socket with AF_NETLINK and using send/recv to communicate with the kernel.

More efficient than using /proc or /sys and supports notifications.

## Tracepoints

Hard code instrumentation points in the kernel that can be used to trace events. Stable api.

Add a small amount of cpu overhead to the system when used.

## kprobes

Dynamic instrumentation points in the kernel for tracing events. Can trace any kernel function or instruction. Unstable api.

Involve modifying instructions in the kernel to add instrumentation. Typically a last resort but are very powerful.

Can attach to a kernel function and run a handler with the context of the kernel function. (params, current task, return value, etc...)

## uprobes

Like kprobes but for user space processes. uprobe can use symbol table or debug info to find the address of a function in user space and attach a handler to it.

## Hardware Counters

Counters that are implemented in hardware to track events like cache misses, branch mispredictions, etc... Can be used for profiling and tracing.

## sar Monitoring

Provides broad coverage on the kernel and devices.
