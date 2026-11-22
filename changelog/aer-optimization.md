# AER Optimization

`aer optimize` makes inference fast and keeps it steady under load. `aer default` undoes it. Both take effect immediately and are kept across reboots.

### audio-event-recognition/scripts/aer

- `aer optimize` writes the drop-in `aer-inference.service.d/60-aer-optimize.conf`, which selects the quantized model, turns on `mlockall` and XNNPACK through environment variables and sets `LimitMEMLOCK=infinity`. It then runs `rt-sched` to give `aer-inference` SCHED_FIFO priority 50, and `cpu-partition` to put all AER services on CPUs 1-3 and everything else on CPU 0. Both restart the affected services, so the drop-in is picked up immediately.
- `aer default` removes the drop-in, runs `cpu-partition reset` and `rt-sched reset`, and restarts `aer-inference` in case nothing else did. Because all inference settings live in one drop-in, removing it restores the `config.ini` model, built-in kernels and unlocked memory.
- `aer status` reports the CPU partition, the scheduling policy of every inference thread, whether the optimize drop-in is present, and the inference process's locked and resident memory (`VmLck`, `VmRSS`).

### audio-event-recognition/src/inference.c

- `AER_INFERENCE_MODEL` replaces `model_path` from `config.ini`. `aer optimize` uses it to load `yamnet_quantized.tflite`, so the configured model stays untouched.
- With `AER_INFERENCE_XNNPACK=1`, the interpreter is created with the XNNPACK delegate, using the same thread count. The signed and unsigned 8-bit quantized operator flags are turned on, because the default options of CMake builds leave them off and XNNPACK would then take almost none of the quantized model.
- With `AER_INFERENCE_MLOCKALL=1`, the module calls `mlockall(MCL_CURRENT | MCL_FUTURE)` after loading the model, which locks the loaded model, interpreter and buffers and anything allocated later, so none of it can be swapped out under memory pressure.
- Every inference time (input copy, invoke and output read) is appended in microseconds to `/var/log/audio-event/inference_latency.log`, so the two modes can be compared on the board.

### audio-event-recognition/Makefile

- XNNPACK can only be attached through the C API if the TFLite C library is built with it. The Makefile therefore cross-compiles `libtensorflowlite_c.so` from the TensorFlow 2.14.1 source with `TFLITE_ENABLE_XNNPACK=ON` (see `audio-event-recognition.md`). The C API never applies XNNPACK by itself, so default mode still runs the built-in kernels.
