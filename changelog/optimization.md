# Optimization

`rt-sched` and `cpu-partition` prioritize chosen systemd services, including custom ones, to reduce their average and tail latencies. `rt-sched` gives a service real-time scheduling, so it preempts normal tasks. `cpu-partition` reserves CPUs for chosen services and moves every other process, interrupts and kernel background work off those CPUs. Both act on services by name, take effect immediately and are kept across reboots.

### audio-event-recognition/scripts/rt-sched

- `rt-sched [--policy fifo|rr] [--priority 1-99] apply SERVICE...` writes a drop-in `50-rt-sched.conf` with `CPUSchedulingPolicy` and `CPUSchedulingPriority` (default SCHED_FIFO, priority 50) for each service, reloads systemd and restarts the service if it is running. systemd sets the policy before dropping privileges to the service's `User=`, and every thread the service creates inherits it, so an unprivileged service runs in real time without code changes.
- `remove SERVICE...` deletes the drop-in and restarts the service, which returns to its own scheduling (normally SCHED_OTHER). `reset` does this for every managed service. The managed services are found by their drop-in file, so no other state is kept.
- `status` lists the managed services with their configured policy and the actual policy and priority of each running thread.

### audio-event-recognition/scripts/cpu-partition

- `cpu-partition [--isolated CPUS] [--housekeeping CPUS] apply SERVICE...` splits the CPUs into isolated CPUs (default 1-3) and housekeeping CPUs (default 0). It adds a drop-in that puts each service in a new `isolated.slice` with `AllowedCPUs` set to the isolated CPUs, and limits every other top-level cgroup (`system.slice`, `user.slice`, `init.scope`, ...) to the housekeeping CPUs with `systemctl set-property`. The chosen services then have the isolated CPUs to themselves, and all other processes run on the housekeeping CPUs. Running services are restarted to enter the slice.
- Every movable interrupt, the default affinity for new interrupts and the unbound workqueue cpumask are also set to the housekeeping CPUs, so device interrupts (for example Ethernet under network load) and kernel background work don't interrupt the isolated services. The original affinities are saved in `/var/lib/cpu-partition` before the first apply.
- The cgroup limits are persisted by systemd itself. Interrupt affinities are lost at reboot, so `apply` enables `cpu-partition.service`, which runs `cpu-partition boot` after drivers and the network are up. It saves the new boot's affinities, moves the interrupts again, and limits top-level cgroups that only exist after boot.
- `remove SERVICE...` returns services to their normal slice, and the partition is reset when the last one leaves. `reset` removes all CPU limits and the slice, and restores the saved interrupt and workqueue affinities. `status` shows the split, the CPUs each isolated service may use, the effective cpuset of each housekeeping cgroup and the default interrupt affinity.

### audio-event-recognition/systemd/cpu-partition.service

- This oneshot unit re-applies the interrupt and workqueue part of the partition at boot by running `cpu-partition boot` when `/var/lib/cpu-partition/config` exists. It is enabled by `cpu-partition apply` and disabled by `reset`.
