# Service Latency Optimization

**English** | [한국어](../changelog-ko/optimization.md)

`rt-sched` and `cpu-partition` prioritize systemd services chosen by the user, to reduce their average and tail latencies. They take effect when run with the names of the services, and are kept across reboots.

### audio-event-recognition/scripts/rt-sched

`rt-sched` assigns a real-time scheduling policy (SCHED_FIFO or SCHED_RR) and priority to the given systemd services, so they preempt normal tasks. It does this by adding a drop-in file to the service.

- `apply`: Sets each service to SCHED_FIFO with priority 50 by default, and restarts it. Every thread of the service runs with this policy, without code changes.
- `remove`: Returns the service to normal scheduling.
- `reset`: Runs `remove` for every service `rt-sched` has changed.
- `status`: Shows the changed services and the policy and priority of each of their threads.

### audio-event-recognition/scripts/cpu-partition

`cpu-partition` applies CPU isolation to the given systemd services: they get CPUs of their own, and everything else runs on the remaining CPUs.

- `apply`: Runs the services on the isolated CPUs (1-3 by default), and every other process on the housekeeping CPUs (0 by default). Interrupts and kernel background work (for example writing file data to disk) are also moved to the housekeeping CPUs.
- `remove`: Returns the services to normal CPU use. When the last one is removed, the partition is automatically reset.
- `reset`: Removes the partition, and restores the interrupts and kernel background work to their original CPUs.
- `status`: Shows which CPUs the services and the other processes may use.

### audio-event-recognition/systemd/cpu-partition.service

- Moves interrupts and kernel background work to the housekeeping CPUs again at boot.
