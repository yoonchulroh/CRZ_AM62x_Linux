# Audio Event Recognition 매뉴얼

[English](aer-README.md) | **한국어**

audio event recognition 기능은 USB 마이크 입력을 받아 YAMNet으로 사이렌, 경보, 유리 깨지는 소리 등을 인식합니다. 특정 소리가 인식되면 LCD에 표시하고, 네트워크상의 사용자 기기에 MQTT 알림을 보냅니다.

보드에 USB 마이크(UAC)가 연결되어 있어야 하며, 이더넷을 통해 사용자 기기가 보드에 접근할 수 있어야 합니다. 첫 빌드에는 호스트에서 인터넷 연결이 필요합니다.

아래 명령에서 `user@host:<SDK>$`는 호스트 PC의 SDK 디렉터리([메인 매뉴얼](README-ko.md) 1단계에서 선택한 경로)를, `mango@mango:~$`는 보드를 나타냅니다. `$` 뒤의 부분만 입력하면 됩니다.

## 1. 빌드

`./build.sh all`을 실행한 뒤, SD 카드에 플래시 하기 전 다음 명령을 실행하여 이 기능을 이미지에 추가시킬 수 있습니다. 이렇게 만들어진 이미지를 SD 카드에 flash하면 보드에서 이 기능을 사용할 수 있게 됩니다. 

```
user@host:<SDK>$ ./build.sh aer
```

이미지에서 기능을 제거하려면 다음을 실행합니다.

```
user@host:<SDK>$ ./build.sh aer-remove
```

## 2. 마이크 설정

보드에 USB 마이크를 연결한 뒤, 보드에서 다음 명령을 실행하여 마이크 이름을 확인합니다.

```
mango@mango:~$ arecord -l
```

출력에서 USB 마이크에 해당하는 줄을 찾습니다. 대괄호 안에 있는 이름이 마이크 이름입니다.

```
card 1: <id> [<마이크 이름>], device 0: USB Audio [USB Audio]
```

확인한 이름을 `/opt/audio-event/config.ini`의 `[audio_input]` 항목에 있는 `mic_name`에 적습니다. 이 파일은 root 소유이므로 `sudo`로 수정해야 합니다.

```
[audio_input]
mic_name = <마이크 이름>
```

## 3. 시작 및 중지

보드를 처음 부팅했을 때 audio event recognition 기능은 비활성화된 상태입니다. 보드에서 다음 명령을 사용하여 기능을 실행할 수 있습니다.

| 명령 | 효과 |
|---|---|
| `sudo aer enable` | 지금 시작하고, 부팅할 때마다 시작합니다. |
| `sudo aer disable` | 지금 중지하고, 부팅할 때도 시작하지 않습니다. |
| `sudo aer start` / `sudo aer stop` | 지금만 시작하거나 중지합니다. 다음 부팅 시 반영되지 않습니다. |
| `sudo aer restart` | 재시작합니다. |
| `aer status` | AER을 구성하는 모든 서비스 상태를 표시합니다. |
| `aer log` | 로그를 확인합니다. (현재 부팅의 로그는 `aer log -b`) |

시작 명령을 실행하면 화면에 지금 들리는 소리, 입력 레벨, 최근 이벤트가 표시됩니다. 감시 중인 소리가 감지되면 빨간색 경고 화면이 나타납니다. 화면을 터치하면 원래의 화면으로 돌아가며, 터치하지 않으면 `alert_dismiss_sec` 후에 돌아갑니다.

## 4. 알림

보드에서는 알림을 전송하기 위한 MQTT broker가 실행됩니다. 알림을 받으려면 같은 네트워크에 있는 사용자 기기에서 MQTT 3.1.1 client를 사용해야 합니다. 사용자 기기의 client가 보드의 1883 포트에 연결하여 "audio-event" topic을 subscribe하도록 합니다.

특정 소리가 인식되어 이벤트가 발생하면 사용자 기기가 broker로부터 메시지를 받게 됩니다. 그 형식은 아래의 JSON과 같습니다.

```json
{"device":"CRZ AM62x (Linux)","event_id":17,"class":"Siren","score":0.873,"threshold":0.4,"time":1795064602}
```

`time`은 1970-01-01 UTC부터 경과한 초 단위 시간입니다.

## 5. 선택 사항: 설정

`/opt/audio-event/config.ini`는 오디오 이벤트 인식 기능의 설정을 담고 있습니다. 이 파일을 수정한 다음 `sudo aer restart`를 실행하면 반영됩니다.

| 설정 | 의미 |
|---|---|
| `[board] name` | 화면에 표시되고 알림에 포함되는 보드 이름 |
| `[audio_input] mic_name` | `arecord -l`에 표시되는 마이크 이름 |
| `[detector] cooldown_sec` | 같은 종류의 소리가 연속적으로 알림을 만들지 않도록 하는 cooldown (초) |
| `[watched_classes] <class index> = <threshold>, <name>` | 감시할 소리 클래스와, 그 기준 및 사용자가 지정한 이름 |
| `[display] alert_dismiss_sec` | 경고 화면이 표시되는 시간 (초) |
| `[mqtt] broker_port`, `topic` | 사용자 기기가 알림을 받기 위해 접속하는 port와 topic |

class index 목록은 `/opt/audio-event/yamnet_class_map.csv`에 있습니다. 총 521개 클래스가 있기 때문에 class index는 0부터 520까지 있습니다. threshold는 0.0에서 1.0 사이의 값입니다. 낮은 threshold는 소리 인식을 더 예민하게 만듭니다.

## 6. 선택 사항: 최적화

```
mango@mango:~$ sudo aer optimize
mango@mango:~$ sudo aer default
```

`aer optimize`는 인식을 더 빠르고 안정적으로 만듭니다.

- quantized YAMNet model을 XNNPACK으로 실행합니다.
- inference 메모리를 DRAM에 고정시킵니다.
- inference에 real-time scheduling을 사용합니다.
- 모든 AER 서비스를 CPU 1-3에 두고, 다른 프로세스와 인터럽트는 CPU 0에 둡니다.

`aer default`는 이러한 최적화를 되돌립니다. 두 명령 모두 즉시 적용되며 재부팅 후에도 유지됩니다. `aer status`로 현재 최적화가 적용되어 있는지 확인할 수 있습니다.

아래는 최적화를 적용했을 때 발생할 수 있는 문제입니다.
- quantized model은 원래 모델보다 다소 부정확할 수 있습니다.
- optimize mode에서는 보드의 다른 프로그램들이 CPU 0만 사용하기 때문에 느려질 수 있습니다.

각 프레임의 YAMNet Inference에 걸린 시간은 마이크로초 단위로 `/var/log/audio-event/inference_latency.log`에 기록됩니다.
