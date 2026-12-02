# Audio Event Recognition 매뉴얼

[English](aer-README.md) | **한국어**

audio event recognition 기능은 USB 마이크 입력을 듣고, YAMNet으로 사이렌, 경보, 유리 깨지는 소리 등을 인식하여 LCD에 표시하고, 네트워크상의 사용자 기기에 MQTT 알림을 보냅니다.

보드에 USB 마이크(UAC)가 연결되어 있어야 하며, 보드에 Ethernet 연결이 필요합니다. 첫 빌드에는 호스트에서 인터넷 연결이 필요합니다.

## 빌드

변환된 SDK에서 다음을 실행합니다:

```
./build.sh aer
```

이 명령은 기능을 빌드하여 이미지에 추가합니다. 첫 빌드에서는 TensorFlow Lite도 다운로드하고 빌드하므로 몇 분 정도 걸립니다. 이미지를 빌드하고 SD 카드에 flash하는 단계는 동일합니다.

이미지에서 기능을 다시 제거하려면 다음을 실행합니다:

```
./build.sh aer-remove
```

## 시작 및 중지

새 이미지에서 audio event recognition은 기본적으로 설치만 되어 있고 실행되지는 않습니다. 보드에서 다음 명령을 사용합니다:

| 명령 | 효과 |
|---|---|
| `sudo aer enable` | 지금 시작하고, 부팅할 때마다 시작합니다 |
| `sudo aer disable` | 지금 중지하고, 부팅할 때도 시작하지 않습니다 |
| `sudo aer start` / `sudo aer stop` | 지금만 시작하거나 중지합니다 |
| `sudo aer restart` | 재시작합니다(예: 설정을 변경한 후) |
| `aer status` | AER의 모든 서비스 상태를 표시합니다 |
| `aer log` | 로그를 실시간으로 확인합니다(현재 부팅의 로그는 `aer log -b`) |

## 설정

`/opt/audio-event/config.ini`를 수정한 다음 `sudo aer restart`를 실행합니다.

| 설정 | 의미 |
|---|---|
| `[board] name` | 화면에 표시되고 알림에 포함되는 보드 이름 |
| `[audio_input] mic_name` | `arecord -l`에 표시되는 마이크 이름의 일부 |
| `[detector] cooldown_sec` | 같은 소리를 다시 알리기까지의 시간(초) |
| `[watched_classes]` | 알릴 소리: `<class index> = <threshold>, <name>` |
| `[display] alert_dismiss_sec` | 경고 화면이 표시되는 시간(초) |
| `[mqtt] broker_port`, `topic` | 사용자 기기가 알림을 받는 port와 topic |

class index 목록은 `/opt/audio-event/yamnet_class_map.csv`에 있습니다. threshold는 0.0에서 1.0 사이의 값입니다.

## 화면

화면에는 지금 들리는 소리, 입력 레벨, 최근 이벤트가 표시됩니다. 감시 중인 소리가 감지되면 빨간색 경고 화면이 나타납니다. 화면을 터치하면 닫히며, 터치하지 않으면 `alert_dismiss_sec` 후에 닫힙니다. 두 display mode(Weston과 GPU)에서 모두 동작합니다.

## 알림

보드에서는 MQTT broker가 실행됩니다. 알림을 받으려면 같은 네트워크에 있는 사용자 기기에서 MQTT 3.1.1 client를 사용하여 보드의 1883 포트, `audio-event` topic을 subscribe합니다.

감지된 각 이벤트는 하나의 JSON 메시지로 전달됩니다:

```json
{"device":"CRZ AM62x (Linux)","event_id":17,"class":"Siren","score":0.873,"threshold":0.4,"time":1795064602}
```

`time`은 1970-01-01 UTC부터 경과한 초 단위 시간입니다.

## 최적화

```
sudo aer optimize
sudo aer default
```

`aer optimize`는 인식을 더 빠르고 안정적으로 만듭니다:

- quantized YAMNet model을 XNNPACK으로 실행합니다.
- inference 메모리를 RAM에 lock하고, inference에 real-time scheduling을 사용합니다.
- 모든 AER 서비스를 CPU 1-3에 두고, 나머지 전부와 인터럽트는 CPU 0에 둡니다.

`aer default`는 이 모든 것을 되돌립니다. 두 명령 모두 즉시 적용되며 재부팅 후에도 유지됩니다. `aer status`로 어느 쪽이 활성화되어 있는지 확인할 수 있습니다.

참고:

- quantized model은 소리의 score를 약간 다르게 매깁니다.
- optimize mode에서는 보드의 다른 프로그램들이 CPU 0만 함께 사용하며, 따라서 느려질 수 있습니다.

모든 inference 시간은 마이크로초 단위로 `/var/log/audio-event/inference_latency.log`에 기록됩니다.
