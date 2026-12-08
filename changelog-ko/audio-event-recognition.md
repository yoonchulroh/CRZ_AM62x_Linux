# 오디오 이벤트 인식(AER)

[English](../changelog/audio-event-recognition.md) | **한국어**

Audio event recognition(AER)은 USB 마이크 입력을 듣고, YAMNet model로 사이렌/경보 등의 소리를 인식하여 화면에 표시하고, 네트워크상의 사용자 기기로 MQTT 알림을 보냅니다.

### audio-event-recognition/src/

AER은 여덟 개의 독립된 프로그램으로 구성되며, 프로그램마다 C 파일이 하나씩 있습니다. 입력받은 오디오 데이터는 audio_input - preprocess - framer - inference - detector 순서로 전달됩니다. detector는 display 모듈과 notify 모듈 모두에 데이터를 전달합니다. notify는 broker 모듈에 이벤트를 publish하여 사용자 기기로 전달되도록 합니다.

#### common/socket.c

각 모듈은 `/run/audio-event`에 위치한 Unix socket을 하나씩 생성하며 server 역할을 합니다. 다음 모듈은 client로서 이 socket에 연결합니다.

- `listen_on_socket()`: 모듈의 socket을 생성합니다. 나중에 socket을 사용할 수 있도록 `server_t`를 반환합니다.
  - `server_t`: listening socket, 연결된 client, socket 경로.
- `accept_clients()`: 연결을 요청한 모듈을 accept하고 `server_t`에 추가합니다.
- `send_to_socket()`: `server_t`의 모든 client에게 non-blocking으로 메시지를 보냅니다.
- `connect_to_socket()`: 이전 모듈의 socket에 연결합니다.
- `receive_on_socket()`: 이전 모듈로부터 메시지 하나를 받습니다.

#### common/config.c

- `config_parse()`: `config.ini`를 parse하여 `app_config_t`에 저장합니다.
  - `app_config_t`: 마이크 이름, model 경로, 감시 대상 class, threshold 및 기타 설정.

#### audio_input.c

audio input 모듈은 USB 마이크에서 오디오를 읽어 preprocess로 보냅니다.

- `find_device_name()`: `config.ini`의 마이크 이름을 사용하여 USB 마이크의 ALSA device 이름을 찾습니다.
- `open_mic()`: 마이크를 열고, 적용된 format을 `mic_reader_t`에 저장합니다.
  - `mic_reader_t`: ALSA handle, 적용된 sample format, rate, channel 수.
- `read_mic()`: 마이크에서 지정한 수의 sample을 읽습니다.

#### preprocess.c

preprocess 모듈은 마이크 오디오를 YAMNet이 요구하는 16 kHz mono float32 format으로 변환하여 framer로 보냅니다.

- `convert_to_mono_f32()`: `sample_format_t`로 지정된 format의 마이크 sample을 float32 mono로 변환합니다.
  - `sample_format_t`: 마이크의 sample 타입(16, 24 또는 32-bit).
- `create_resampler()`: 마이크 rate에서 16 kHz로 변환하는 `resampler_t`를 생성합니다.
  - `resampler_t`: 입력/출력 rate와 resampler 상태.
- `resample()`: `resampler_t`를 사용하여 mono sample을 16 kHz로 resample합니다.

#### framer.c

framer 모듈은 16 kHz 오디오를 0.975초 길이의 frame으로 잘라 inference로 보냅니다. Frame은 0.48초 간격으로 만들어지므로 서로 겹칩니다.

- `add_samples_to_buffer()`: preprocess에서 받은 sample을 `framer_t`의 buffer에 추가합니다.
  - `framer_t`: sample buffer, frame 크기와 hop 크기.
- `get_frame()`: frame이 완성되면 이를 반환하고, buffer를 hop 하나만큼 앞으로 이동합니다.

#### inference.c

inference 모듈은 각 frame에 대해 YAMNet을 실행하고, 521개 class 전체의 score를 detector로 보냅니다.

- `load_model()`: YAMNet model을 로드하고, TFLite interpreter를 설정하여 `model_t`에 저장합니다.
  - `model_t`: TFLite model, interpreter, 입력/출력 tensor.
- `run_model()`: frame 하나에 대해 YAMNet을 실행하고, 521개 class 전체의 score를 반환합니다.

#### detector.c

detector 모듈은 score를 바탕으로 감시 대상 소리가 들렸는지 판단하고, 이벤트와 frame별 결과를 display와 notify로 보냅니다.

- `check_event()`: `detector_t`의 threshold와 cooldown 상태를 사용하여, 감시 대상 class가 threshold를 넘고 cooldown 중이 아닐 때 `event_t`를 생성합니다.
  - `detector_t`: 감시 대상 class의 threshold와 cooldown 상태.
  - `event_t`: 감지된 이벤트(class, score, 시간 등).
- `find_top_n()`: frame에서 score가 가장 높은 N개 class를 골라 `frame_result_t`에 저장합니다.
  - `frame_result_t`: frame의 상위 N개 class와 score.

#### display.c

display 모듈은 현재 결과와 감지된 이벤트를 LCD에 표시합니다.

- `create_window()`: Wayland compositor에 연결하고, fullscreen window를 생성하여 `ui_t`에 저장합니다.
  - `ui_t`: Wayland 연결, window, shared buffer.
- `update_display_state()`: detector의 결과로 `display_state_t`를 갱신합니다.
  - `display_state_t`: 화면 mode(default/alert), 최신 score, 최근 이벤트.
- `render_default()`: `cairo_t`로 기본 화면을 그립니다. 상위 5개 class, 입력 레벨, 최근 이벤트를 표시합니다.
  - `cairo_t`: Cairo drawing handle.
- `render_alert()`: 감지된 이벤트에 대한 경고 화면을 그립니다.
- `redraw()`: `display_state_t`의 화면 mode에 따라 `render_default()` 또는 `render_alert()`를 호출하여 shared-memory buffer에 그립니다. 그런 다음 그 buffer를 compositor에 넘깁니다.
- `main()`: 사용자가 화면을 터치하거나 `config.ini`에 설정된 경고 표시 시간이 지나면 경고 화면을 닫습니다.

#### notify.c

notify 모듈은 감지된 각 이벤트를 MQTT 메시지로 보드의 broker에 보냅니다.

- `connect_to_broker()`: 보드의 broker에 연결하고 `mqtt_connection_t`를 반환합니다.
  - `mqtt_connection_t`: broker 연결 상태.
- `build_json()`: `event_t`에 대한 JSON 메시지를 만듭니다.
- `send_to_broker()`: 설정된 topic에 메시지를 publish합니다.
- `main()`: keepalive 시간 동안 아무것도 보내지 않았으면 PINGREQ를 보내 broker 연결을 유지합니다.

#### broker.c

broker 모듈은 보드에서 동작하는 작은 MQTT broker로, 네트워크상의 사용자 기기가 이벤트를 subscribe할 수 있게 합니다.

- `handle_packet()`: client로부터 받은 `mqtt_packet_t` 하나를 처리하고, 해당 client의 `session_t`를 갱신합니다. publish된 메시지는 `broker_t`의 client들에게 전달됩니다.
  - `broker_t`: 연결된 client 목록.
  - `session_t`: client 하나의 연결 상태와 subscribe한 topic.
  - `mqtt_packet_t`: 수신한 packet의 타입과 내용.
- `broadcast_to_subscribers()`: publish된 메시지를 해당 topic을 subscribe한 모든 client에게 보냅니다.

### audio-event-recognition/model/, audio-event-recognition/spec/config.ini

- `YAMNet.tflite`는 inference 모듈이 실행하는 YAMNet model입니다.
- `config.ini`는 기본 설정을 지정합니다.

### audio-event-recognition/systemd/

- 각 모듈은 별도의 systemd 서비스로 실행되며, 중지되면 자동으로 재시작됩니다.
- `aer.target`은 여덟 개의 서비스를 모두 묶어, pipeline이 함께 시작되고 중지되도록 합니다.

### audio-event-recognition/scripts/aer

- `aer`는 `aer.target`을 통해 AER 서비스를 제어합니다.
  - `enable`: AER을 시작하고, 부팅 시 자동으로 시작되도록 설정합니다.
  - `disable`: AER을 중지하고, 부팅할 때 자동으로 시작하지 않도록 합니다.
  - `start`, `stop`: 부팅 시 시작 여부는 바꾸지 않고, AER을 시작하거나 중지합니다.
  - `restart`: AER을 중지한 후 다시 시작합니다.
  - `status`: AER이 부팅 시 시작되는지, 각 서비스가 실행 중인지 표시합니다.

### audio-event-recognition/Makefile

- TI linux-devkit으로 각 모듈을 AArch64용으로 cross-compile합니다.
- TensorFlow Lite library를 다운로드하고 빌드합니다.
- `make install`은 모듈, TFLite library, `config.ini`, YAMNet model, systemd unit, `aer` 스크립트를 보드 file system으로 사용될 디렉터리에 설치합니다. `make uninstall`은 이들을 제거합니다.

### build.sh

- `./build.sh aer`는 AER을 빌드하여 이미지에 설치합니다. `./build.sh aer-remove`는 이를 제거합니다.
