# Audio Event Recognition

Audio event recognition (AER) is new in the CRZ tree. It listens to a USB microphone, recognises sounds such as sirens, alarms and breaking glass with the YAMNet model, shows them on the LCD and sends an MQTT notification to user devices on the network. Usage is described in `aer-README.md`. Optimization is described in `aer-optimization.md`.

### audio-event-recognition/src/

- AER is eight separate programs, one C file each, so that a slow or crashed stage doesn't take the others down and each can be scheduled on its own. Audio flows `audio_input` → `preprocess` → `framer` → `inference` → `detector`, and the detector feeds both `display` and `notify`. `notify` publishes to `broker`.
- The socket transport is in `common/socket.c`. Each producing module owns a `SOCK_SEQPACKET` Unix socket in `/run/audio-event` and acts as the server, and the next module connects to it as a client. SEQPACKET keeps message boundaries, so one send is one message. Sends never block: a client whose buffer is full misses that message. A slow stage loses data instead of stalling the stages before it.
- The messages are defined in `common/protocol.h`. Each message is a fixed C struct starting with a type word: raw mic samples, 16 kHz mono PCM, 15,600-sample frames, 521 class scores, a per-frame result (top 5 classes, input level, all scores) and a detected event. All modules run on the same board, so structs are sent as they are.
- `common/config.c` handles configuration. Every module parses the same `config.ini` (`-c` option) with its board name, mic name, model path and thread count, cooldown, watched classes with their thresholds and names, alert duration and MQTT port and topic. Display names of all 521 classes are read from `yamnet_class_map.csv`.
- `audio_input` finds the capture card whose ALSA id or name contains `mic_name`, opens it at 48 kHz stereo with a 250 ms ALSA buffer, and takes the first sample format the device accepts (S16, packed S24 or S32). It streams 1024-frame chunks.
- `preprocess` converts integer samples to float32 in [-1, 1], averages the channels to mono and resamples to the 16 kHz YAMNet expects. The resampler is a rational polyphase filter built from a Kaiser-windowed sinc (16 zero crossings, about 80 dB stopband), so it works for any input rate the mic applies.
- `framer` cuts the 16 kHz stream into YAMNet frames of 0.975 s (15,600 samples) that start every 0.48 s (7,680 samples). Neighbouring frames overlap by about half, so a sound shorter than 0.48 s always lies entirely inside some frame. Each frame carries its RMS level in dBFS for the display.
- `inference` loads the YAMNet `.tflite` model with the TensorFlow Lite C API and runs it on every frame with up to `num_threads` threads. YAMNet outputs one row of 521 scores per internal patch, and the rows are averaged into one score per class. The time of every inference is appended, in microseconds, to `/var/log/audio-event/inference_latency.log`.
- `detector` compares the scores of the watched classes with their thresholds. Of the classes over threshold, the highest-scoring one that isn't cooling down becomes an event with an increasing `event_id`. All the other classes over threshold in that frame also start their cooldown, so one sound that matches several classes (for example Siren, Ambulance and Police car) is reported once. Every frame it also sends the top 5 classes and the input level.
- `display` shows the results in a fullscreen Wayland `xdg-shell` window, drawn with Cairo into shared memory, so it works under both Weston and labwc (see `gpu.md`). The layout is designed on a 2000x1250 canvas and scaled to the window. The default screen shows the top 5 classes (watched classes with their threshold), the input level and the last 5 events, and flags the pipeline as not running when no result arrives for 3 s. An event switches to a red alert screen, which a touch or click dismisses, or which closes after `alert_dismiss_sec`.
- `notify` is an MQTT 3.1.1 client that connects to the board's broker at 127.0.0.1 and publishes each event as one JSON message (`device`, `event_id`, `class`, `score`, `threshold`, `time`) on the configured topic.
- `broker` is a small MQTT 3.1.1 broker listening on `broker_port` on all interfaces, so user devices on the network can subscribe without an external broker. It supports SUBSCRIBE with `+` and `#` wildcards, delivers each PUBLISH at QoS 0 without retain to every matching subscriber, and keeps no sessions.

### audio-event-recognition/Makefile

- Compiles each module with the TI linux-devkit's aarch64 compiler and sysroot, with `config.c` and `socket.c` linked into each module. The display's `xdg-shell` protocol code is generated with the devkit's `wayland-scanner`.
- TFLite is not in the devkit. The first build downloads the TensorFlow 2.14.1 source and cross-compiles `libtensorflowlite_c.so` with the devkit's CMake and Ninja, with XNNPACK and ruy built in. The inference module links to it with an rpath of `/opt/audio-event/lib`.
- `make install DESTDIR=...` puts the binaries in `/opt/audio-event/bin`, the TFLite library (stripped) in `/opt/audio-event/lib`, and `config.ini`, both YAMNet models and the class map in `/opt/audio-event`. The systemd units go to `/etc/systemd/system`, and `aer`, `cpu-partition` and `rt-sched` go to `/usr/local/bin`. `make uninstall` removes exactly those files.

### audio-event-recognition/model/, audio-event-recognition/spec/config.ini

- `YAMNet.tflite` (float) is the model `config.ini` selects by default, and `YAMNet_Quantized.tflite` is used by `aer optimize`. The default `config.ini` watches sirens, breaking sounds and alarms at threshold 0.40, with a 5 s cooldown, a 60 s alert and MQTT on port 1883, topic `audio-event`.

### audio-event-recognition/systemd/

- Each module runs as `mango` from its own service with `Restart=always` and no start limit, so a module that starts before its dependency (for example the display before the compositor) keeps retrying. The services share the `/run/audio-event` runtime directory, which is preserved when one of them stops, so the other modules' sockets are not deleted. `aer-audio-input` runs at nice -10 and `aer-preprocess` at -5 to keep up with the mic, and `aer-inference` at nice 5 to leave CPU time for audio and the display. `aer-display` joins the `render` group to reach the Wayland socket.
- `aer.target` pulls in all eight services, and each is `PartOf` it, so the whole pipeline starts and stops together. Nothing is enabled at install: AER only runs after `aer enable`.

### audio-event-recognition/scripts/aer

- `aer enable|disable|start|stop|restart` acts on `aer.target`, `aer status` shows every service plus the optimization state, and `aer log` follows the AER journal. It re-runs itself with sudo where needed. `aer optimize` and `aer default` are described in `aer-optimization.md`.

### build.sh

- `./build.sh aer` builds AER, uninstalls any older install from `image/custom_datafs`, installs the new one there and repacks the overlay archive, so AER is part of the next SD card. `./build.sh aer-remove` takes it out again, and `./build.sh clean` also removes the AER build, including the TFLite build.
