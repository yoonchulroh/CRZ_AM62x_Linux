# 서비스 latency 최적화

[English](../changelog/optimization.md) | **한국어**

`rt-sched`와 `cpu-partition`은 사용자가 선택한 systemd 서비스의 우선순위를 높여, 평균 latency와 tail latency를 줄입니다. 서비스 이름을 지정해 명령을 실행하면 즉시 적용되며, 재부팅 후에도 유지됩니다.

### audio-event-recognition/scripts/rt-sched

`rt-sched`는 지정한 systemd 서비스에 real-time scheduling policy(SCHED_FIFO 또는 SCHED_RR)와 priority를 할당하여, 일반 task를 preempt하도록 합니다. 이를 위해 서비스에 drop-in 파일을 추가합니다.

- `apply`: 별도로 지정하지 않으면 각 서비스를 priority 50의 SCHED_FIFO로 설정하고 재시작합니다. 코드를 변경하지 않아도 서비스의 모든 thread가 이 policy로 실행됩니다.
- `remove`: 서비스를 일반 scheduling으로 되돌립니다.
- `reset`: `rt-sched`가 변경한 모든 서비스에 대해 `remove`를 실행합니다.
- `status`: 변경된 서비스와, 각 서비스의 thread별 policy 및 priority를 표시합니다.

### audio-event-recognition/scripts/cpu-partition

`cpu-partition`은 지정한 systemd 서비스에 CPU isolation을 적용합니다. 해당 서비스는 전용 CPU에서 실행되고, 그 외 프로세스는 나머지 CPU에서 실행됩니다.

- `apply`: 서비스를 isolated CPU(기본값 1-3)에서 실행하고, 다른 모든 프로세스는 housekeeping CPU(기본값 0)에서 실행합니다. 인터럽트와 kernel background 작업(파일 데이터를 디스크에 쓰는 작업 등)도 housekeeping CPU로 옮깁니다.
- `remove`: 해당 서비스를 isolated CPU에서 실행되는 서비스 목록에서 제외합니다. 마지막 서비스가 제거되면 partition이 자동으로 reset됩니다.
- `reset`: partition을 제거하고, 인터럽트와 kernel background 작업을 원래 CPU로 되돌립니다.
- `status`: 선택된 서비스가 실행되는 isolated CPU와, 그 외 프로세스가 사용하는 housekeeping CPU를 표시합니다.

### audio-event-recognition/systemd/cpu-partition.service

- 부팅 시 인터럽트와 kernel background 작업을 다시 housekeeping CPU로 옮깁니다.
