# AER Optimization

**English** | [한국어](../changelog-ko/aer-optimization.md)

`aer optimize` makes inference faster and keeps its latency steady under load. `aer default` undoes it. Both take effect immediately and are kept across reboots.

### audio-event-recognition/scripts/aer

- `optimize`
  - Makes the inference module use the quantized model, XNNPACK and locked memory.
  - Sets the inference module to real-time scheduling policy (SCHED_FIFO with priority 50), using `rt-sched`.
  - Applies CPU isolation to AER. Runs all AER services on CPUs 1-3 and everything else on CPU 0, using `cpu-partition`.
- `default`: Undoes `optimize`, so AER runs normally.
- `status`: Shows whether `optimize` is on, the CPU partition, and the scheduling of the inference module.

### audio-event-recognition/src/inference.c

`aer optimize` turns on the options below through environment variables of the inference service.

- `load_model()`: Runs the model through XNNPACK. Its quantized operators are turned on so that it applies to integer operations of the quantized model.
  - XNNPACK: a library of neural network operators optimized for CPUs, using the ARM NEON vector instructions. It runs many operations faster than TFLite's built-in kernels.
- `main()`: Loads the quantized model, instead of the original model. Locks the module's memory in RAM after loading it.
  - Memory is kept in RAM and never pages out. The model and buffers never have to be read back from disk in the middle of an inference.

### audio-event-recognition/Makefile

- Builds the TensorFlow Lite library with XNNPACK, so the inference module can use it.
- `make install` also installs the quantized model, `cpu-partition` and `rt-sched`.

### audio-event-recognition/model/, audio-event-recognition/spec/config.ini

- `YAMNet_Quantized.tflite` is the quantized YAMNet model used by `aer optimize`. Its path is set in `config.ini`.
