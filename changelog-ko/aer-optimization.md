# AER 최적화

`aer optimize`는 inference를 더 빠르게 하고, 부하가 걸린 상태에서도 latency를 안정적으로 유지합니다. `aer default`는 이를 되돌립니다. 두 명령 모두 즉시 적용되며 재부팅 후에도 유지됩니다.

### audio-event-recognition/scripts/aer

- `optimize`
  - inference 모듈이 quantized model, XNNPACK, locked memory를 사용하도록 합니다.
  - `rt-sched`를 사용하여 inference 모듈을 real-time scheduling policy(priority 50의 SCHED_FIFO)로 설정합니다.
  - AER에 CPU isolation을 적용합니다. `cpu-partition`을 사용하여 모든 AER 서비스는 CPU 1-3에서, 나머지는 모두 CPU 0에서 실행합니다.
- `default`: `optimize`를 되돌려 AER이 일반 상태로 실행되도록 합니다.
- `status`: `optimize`가 켜져 있는지, CPU partition, inference 모듈의 scheduling을 표시합니다.

### audio-event-recognition/src/inference.c

`aer optimize`는 inference 서비스의 환경 변수를 통해 아래 옵션을 켭니다.

- `load_model()`: quantized operator를 켠 상태로 XNNPACK을 통해 model을 실행합니다.
  - XNNPACK: ARM NEON vector instruction을 사용하는, CPU에 최적화된 neural network operator library입니다. 많은 연산을 TFLite의 내장 kernel보다 빠르게 실행합니다.
- `main()`: 원래 model 대신 quantized model을 load합니다. load한 후 모듈의 메모리를 RAM에 lock합니다.
  - 메모리가 RAM에 유지되며 page out되지 않습니다. inference 도중에 model과 buffer를 디스크에서 다시 읽어올 필요가 없습니다.

### audio-event-recognition/Makefile

- inference 모듈이 사용할 수 있도록 TensorFlow Lite library를 XNNPACK과 함께 빌드합니다.
- `make install`은 quantized model, `cpu-partition`, `rt-sched`도 설치합니다.

### audio-event-recognition/model/, audio-event-recognition/spec/config.ini

- `YAMNet_Quantized.tflite`는 `aer optimize`가 사용하는 quantized YAMNet model입니다. 경로는 `config.ini`에 설정되어 있습니다.
