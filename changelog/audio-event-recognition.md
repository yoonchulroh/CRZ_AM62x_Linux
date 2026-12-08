# Audio Event Recognition (AER)

**English** | [한국어](../changelog-ko/audio-event-recognition.md)

Audio event recognition (AER) listens to a USB microphone, recognizes sounds such as sirens/alarms with the YAMNet model, shows them on the LCD, and sends an MQTT notification to user devices on the network.

### audio-event-recognition/src/

AER is composed of eight separate programs, one C file each. Audio flows audio_input - preprocess - framer - inference - detector. The detector feeds both display and notify modules. Notify publishes to broker module.

#### common/socket.c

Each module owns a Unix socket, placed in `/run/audio-event`, and acts as the server. The next module connects to it as a client.

- `listen_on_socket()`: Creates the socket for the module. Returns `server_t` for later use of the socket.
  - `server_t`: the listening socket, connected clients, and socket path.
- `accept_clients()`: Accepts the modules waiting to connect, and adds them to `server_t`.
- `send_to_socket()`: Sends a message to every client in `server_t` without blocking.
- `connect_to_socket()`: Connects to the previous module socket.
- `receive_on_socket()`: Receives one message from the previous module.

#### common/config.c

- `config_parse()`: Parses `config.ini` into `app_config_t`.
  - `app_config_t`: mic name, model path, watched classes, thresholds and other settings.

#### audio_input.c

Audio input module reads audio from the USB mic and sends it to preprocess.

- `find_device_name()`: Finds the USB mic's ALSA device name using the mic name in `config.ini`.
- `open_mic()`: Opens the mic, and stores its applied format in `mic_reader_t`.
  - `mic_reader_t`: ALSA handle, applied sample format, rate and channel count.
- `read_mic()`: Reads the given number of samples from the mic.

#### preprocess.c

Preprocess module converts the mic audio to the 16 kHz mono float32 format, which is what YAMNet expects, and sends it to framer.

- `convert_to_mono_f32()`: Converts the mic samples, in the format given by `sample_format_t`, to float32 mono.
  - `sample_format_t`: sample type from the mic (16, 24 or 32-bit).
- `create_resampler()`: Creates `resampler_t` from the mic rate to 16 kHz.
  - `resampler_t`: input/output rates and resampler state.
- `resample()`: Resamples mono samples to 16 kHz using `resampler_t`.

#### framer.c

Framer module cuts the 16 kHz audio into overlapping 0.975 s frames, one every 0.48 s, and sends them to inference.

- `add_samples_to_buffer()`: Adds samples from preprocess to the buffer in `framer_t`.
  - `framer_t`: sample buffer, and frame and hop sizes.
- `get_frame()`: Returns a frame when one is complete, and moves the buffer forward by one hop.

#### inference.c

Inference module runs YAMNet on each frame, and sends the scores of all 521 classes to detector.

- `load_model()`: Loads the YAMNet model and sets up its TFLite interpreter in `model_t`.
  - `model_t`: TFLite model, interpreter, and input/output tensors.
- `run_model()`: Runs YAMNet on one frame, and returns the scores of all 521 classes.

#### detector.c

Detector module decides from the scores whether a watched sound was heard, and sends events and per-frame results to display and notify.

- `check_event()`: Using the thresholds and cooldown state in `detector_t`, creates `event_t` when a watched class passes its threshold and is not under cooldown.
  - `detector_t`: thresholds of the watched classes and cooldown state.
  - `event_t`: a detected event (class, score, time, etc.).
- `find_top_n()`: Picks the N highest-scoring classes of a frame into `frame_result_t`.
  - `frame_result_t`: top N classes and scores of a frame.

#### display.c

Display module shows the current results and detected events on the LCD.

- `create_window()`: Connects to the Wayland compositor, and creates a fullscreen window in `ui_t`.
  - `ui_t`: Wayland connection, window and shared buffers.
- `update_display_state()`: Updates `display_state_t` with the detector's results.
  - `display_state_t`: screen mode (default/alert), latest scores and recent events.
- `render_default()`: Draws the default screen with `cairo_t`: top 5 classes, input level and recent events.
  - `cairo_t`: Cairo drawing handle.
- `render_alert()`: Draws the alert screen for the detected event.
- `redraw()`: Calls `render_default()` or `render_alert()` depending on the screen mode in `display_state_t`, drawing into a shared-memory buffer. It then hands that buffer to the compositor.
- `main()`: Closes the alert screen on a touch or after the alert duration set in `config.ini`.

#### notify.c

Notify module sends each detected event as an MQTT message to the board's broker.

- `connect_to_broker()`: Connects to the board's broker, and returns `mqtt_connection_t`.
  - `mqtt_connection_t`: broker connection state.
- `build_json()`: Builds the JSON message for an `event_t`.
- `send_to_broker()`: Publishes the message on the configured topic.
- `main()`: Keeps the broker connection alive by sending a PINGREQ when nothing has been sent for keepalive.

#### broker.c

Broker module is a small MQTT broker on the board, so user devices on the network can subscribe to events.

- `handle_packet()`: Handles one `mqtt_packet_t` from a client, and updates its `session_t`. A published message is forwarded to the clients in `broker_t`.
  - `broker_t`: list of connected clients.
  - `session_t`: one client's connection state and subscribed topics.
  - `mqtt_packet_t`: type and contents of a received packet.
- `broadcast_to_subscribers()`: Sends a published message to every client subscribed to its topic.

### audio-event-recognition/model/, audio-event-recognition/spec/config.ini

- `YAMNet.tflite` is the YAMNet model the inference module runs.
- `config.ini` sets the default configurations.

### audio-event-recognition/systemd/

- Each module runs as its own systemd service, which is restarted whenever it stops.
- `aer.target` groups all eight services, so the pipeline starts and stops together.

### audio-event-recognition/scripts/aer

- `aer` controls the AER services through `aer.target`:
  - `enable`: starts AER now and at every boot.
  - `disable`: stops AER now and no longer starts it at boot.
  - `start`, `stop`: starts or stops AER now, without changing whether it starts at boot.
  - `restart`: stops AER and starts it again.
  - `status`: shows whether AER starts at boot and whether each service is running.

### audio-event-recognition/Makefile

- Cross-compiles each module for AArch64 with the TI linux-devkit.
- Downloads and builds the TensorFlow Lite library.
- `make install` installs the modules, TFLite library, `config.ini`, YAMNet model, systemd units and `aer` script into a directory that becomes the board's file system. `make uninstall` removes them.

### build.sh

- `./build.sh aer` builds AER and installs it into the image. `./build.sh aer-remove` takes it out.
