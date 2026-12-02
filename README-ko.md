# CRZ AM62x 보드 매뉴얼

[English](README.md) | **한국어**

AM62x용 TI Processor SDK를 CRZ 보드에 포팅합니다. 수정하지 않은 SDK 위에 적용한 변경 사항만 담고 있습니다. 스크립트가 이 변경 사항을 원본 SDK에 적용하여 보드용 U-Boot, Linux kernel, Ubuntu 26.04 root filesystem을 빌드합니다.

## Repository 구성

| 디렉터리 | 내용 |
|---|---|
| `patches/` | 원본 SDK 파일에 대한 patch입니다. `apply_change.sh`가 적용합니다. |
| `overlay/` | 원본 SDK에 없는 파일로, `apply_change.sh`가 SDK에 복사합니다. |
| `changed_files/` | 수정되거나 추가된 파일입니다. (참고용) |
| `original_files/` | 원본 SDK 또는 2023 버전에 있던 파일 중 수정된 파일입니다. (참고용) |
| `diffs/` | `original_files/`와 `changed_files/` 사이의 diff입니다. (참고용) |
| `changelog-ko/` | 포팅을 어떻게 구현했는지에 대한 문서입니다. (참고용) |

## 선택 사항: prebuilt 이미지 사용

Linux용 prebuilt 이미지는 https://drive.google.com/file/d/13gMc3Phf6UXaDf1wxTwukxQLitgI7yw5/view?usp=share_link 에서 받을 수 있습니다.
(Linux-rt 이미지: https://drive.google.com/file/d/1MY-jPjhDa9R62rHpDP385txS5_OeqBPc/view?usp=sharing)
두 이미지 모두 falcon mode(6단계)로 부팅하며, audio event recognition(10단계)이 포함되어 있습니다.

prebuilt 이미지를 사용한다면 0-3단계는 건너뛰어도 됩니다.
호스트 PC에서 압축을 풉니다:
```
tar xzf Linux-image.tar.gz
```

압축을 풀면 `image` 디렉터리만 생성됩니다. 이후 4단계부터 진행합니다(eMMC에 설치하는 경우 7단계부터 진행합니다).

## 0. 호스트 설정

호스트 PC는 Ubuntu 22.04 (x86_64)라고 가정합니다.

`setup_host.sh`는 dependency를 설치하는 일회성 설정 스크립트입니다.
sudo 권한과 인터넷 연결이 필요합니다:
```
git clone https://github.com/yoonchulroh/CRZ_AM62x_Linux.git
cd CRZ_AM62x_Linux
./setup_host.sh
```

호스트 PC마다 한 번만 실행하면 됩니다.

## 1. baseline SDK 받기

TI 웹사이트(https://www.ti.com/tool/ko-kr/PROCESSOR-SDK-AM62X)에서 원본 TI SDK를 받습니다.

`ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin`을 다운로드합니다. 이 파일은 Linux와 Linux-RT 모두에 사용할 수 있습니다.
(PROCESSOR-SDK-LINUX-AM62X - Download options - ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin)

파일을 다운로드한 후 installer를 실행합니다.

```
chmod +x ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
./ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
```

installer 프롬프트에서 SDK를 설치할 경로를 선택합니다. 이 경로는 다음 단계에서 사용합니다.

## 2. 적용

다음 스크립트를 실행하여 원본 TI SDK를 target CRZ 보드용으로 변환합니다:
```
./apply_change.sh /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
```

이 스크립트는 SDK를 직접 수정하며, CRZ 보드용 SDK에서 사용하지 않는 부분을 삭제하고 일부 디렉터리의 이름을 변경합니다.
원래 버전이 필요하다면 SDK의 복사본을 보관해 두어야 합니다.

스크립트는 `Rules.make`의 `TI_SDK_PATH`를 지정한 경로로 설정합니다. 나중에 SDK를 옮기면 이 값을 직접 수정해야 합니다.

## 3. 이미지 빌드

```
cd /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
./build.sh all
```

`all`은 다음 순서로 빌드합니다:
1. U-Boot
2. Linux kernel
3. Ubuntu 26.04 root filesystem

전체 빌드 중 일부만 필요하다면 `build.sh uboot`, `build.sh kernel`, 또는 `build.sh rootfs`를 실행합니다.

rootfs 단계에서는 인터넷 연결이 필요합니다.

rootfs 단계에서는 sudo 비밀번호를 입력받은 후, target root filesystem 내부의 shell로 진입합니다.
스크립트를 실행하라는 안내가 나오면 `./create_ubuntu26.04_arm.sh`를 실행합니다.
그러면 지역을 선택하라는 안내가 나옵니다.
종료하라는 안내가 나오면 `exit`를 실행하여 빌드를 마무리합니다.

## 4. SD 카드에 flash

호스트 PC에 SD 카드를 삽입한 후, `image` 디렉터리에서 스크립트를 실행합니다:

```
cd image
sudo ./create-sdcard_ubuntu.sh
```

목록에서 SD 카드의 장치 번호를 선택합니다. 선택한 드라이브의 모든 데이터가 지워지므로, 해당 장치를 지워도 괜찮은지 반드시 다시 확인하십시오.

## 5. 부팅

보드의 SW1을 ON-ON-ON-OFF로 설정합니다. SD 카드를 보드에 넣고 전원 스위치를 켭니다.

다음 명령으로 UART 콘솔을 확인할 수 있습니다:
```
sudo picocom -b 115200 /dev/[UART FILE]
```

`root` / `root` 또는 `mango` / `mango`로 로그인합니다.

`mango` / `mango`로 보드에 SSH 접속할 수도 있습니다.

## 6. 선택 사항: falcon mode

falcon mode에서는 R5 SPL이 A53 SPL과 U-Boot proper를 건너뛰고 Linux를 직접 부팅합니다.
부팅 시간을 줄일 수 있지만, U-Boot 콘솔은 사용할 수 없게 됩니다.

다음 명령을 실행하여 이미지가 falcon mode를 사용하도록 합니다:
```
./build.sh falcon
```
4단계와 같이 SD 카드에 flash합니다.

falcon을 빌드하기 전에 `./build.sh all`(또는 `./build.sh kernel`)을 최소 한 번 실행해야 합니다.

`./build.sh uboot`를 실행한 후 SD 카드에 flash하면 일반 부팅으로 돌아갑니다.

## 7. 선택 사항: eMMC에 설치

eMMC를 flash하는 SD 카드를 만듭니다:

```
cd image
sudo ./make_auto_eMMC_fuse_SD.sh
```
4단계와 같이 목록에서 SD 카드의 장치 번호를 선택합니다.

SD 카드로 부팅하도록 SW1을 ON-ON-ON-OFF로 설정합니다.
UART 콘솔에서 `root`로 로그인합니다. 그러면 `S99_Fusing_eMMC_FS.sh`가 자동으로 실행되어 eMMC에 설치합니다.
이후 전원을 끄고 SD 카드를 제거한 다음, SW1을 OFF-ON-ON-OFF로 설정하고 전원을 켜면 eMMC로 부팅합니다.

## 8. 선택 사항: RT kernel 빌드

PREEMPT_RT kernel을 빌드하려면 2단계 대신(또는 2단계 이후에) `rt_change.sh`를 실행합니다.

```
./rt_change.sh /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
```

`./build.sh kernel-rt`로 kernel을 빌드합니다. RT SDK에서는 kernel 대신 kernel-rt를 사용합니다. `./build.sh all`도 RT kernel을 빌드합니다.

보드에서 `uname -r`을 실행하면 `6.18.38-rt`가 표시됩니다.

## 9. 선택 사항: GPU display mode

이미지는 Weston mode로 부팅합니다. Weston mode에서는 Weston이 CPU로 화면을 그립니다. GPU mode에서는 대신 labwc가 PowerVR GPU로 화면을 그립니다. 두 가지 모두 3단계에서 빌드한 root filesystem에 포함되어 있습니다.

보드에서 GPU display mode로 전환합니다:

```
sudo display-mode gpu
```

전환은 즉시 적용되며 재부팅 후에도 유지됩니다. `sudo display-mode weston`으로 다시 전환할 수 있으며, 인자 없이 `display-mode`를 실행하면 현재 mode를 출력합니다.

각 항목이 렌더링되는 위치:

| | Weston mode | GPU mode |
|---|---|---|
| Compositor | CPU | GPU |
| cairo app | CPU | CPU |
| GLES 2 app | CPU | GPU |
| Vulkan app | CPU | GPU |

GPU가 사용되고 있는지 확인하려면 labwc의 renderer 줄에서 PowerVR을 찾습니다:
```
journalctl -b -t labwc | grep "GL renderer"
```

### 다른 사용자

`mango` 이외의 사용자도 `render` 그룹에 추가되면(다시 로그인한 후) 어느 mode에서든 display socket에 접근할 수 있습니다:

```
sudo usermod -aG render <user>
```

## 10. 선택 사항: audio event recognition

audio event recognition은 USB 마이크 입력을 듣고 사이렌, 경보, 유리 깨지는 소리 등을 인식하여 LCD에 표시하고, subscriber에게 MQTT 알림을 보냅니다. 다음 명령으로 이미지에 포함하여 빌드합니다:

```
./build.sh aer
```

그런 다음 4단계와 같이 SD 카드에 flash합니다. 설치가 된 후 바로 실행되지는 않습니다. 실행 방법, 설정, 알림, `aer optimize`에 대해서는 [aer README](aer-README-ko.md)를 참고하십시오.

## 11. 선택 사항: systemd 서비스 우선순위 지정

다음 스크립트는 선택한 systemd 서비스(custom 서비스 포함)의 평균 latency와 worst-case latency를 낮춥니다:

- `rt-sched`는 서비스를 real-time scheduling으로 실행하여 일반 task를 preempt하도록 합니다.
- `cpu-partition`은 선택한 서비스용으로 CPU를 reserve하고, 다른 모든 프로세스와 인터럽트를 나머지 CPU로 옮깁니다.

이 스크립트들은 audio event recognition과 함께 설치되므로, 10단계와 같이 audio event recognition을 포함하여 이미지를 빌드하고 flash합니다. 보드에서 자신의 서비스에 스크립트를 사용하는 동안에는 audio event recognition을 비활성화해야 합니다:

```
sudo aer default
sudo aer disable
```

그런 다음 서비스에 스크립트를 적용합니다:

```
sudo rt-sched apply my-app.service
sudo cpu-partition apply my-app.service
```

기본적으로 `rt-sched`는 SCHED_FIFO 우선순위 50을 사용하며, `cpu-partition`은 서비스에 CPU 1-3을 할당하고 나머지는 모두 CPU 0에 둡니다. 다른 값은 옵션으로 지정할 수 있습니다:

```
sudo rt-sched --policy rr --priority 30 apply my-app.service
sudo cpu-partition --isolated 2-3 --housekeeping 0-1 apply my-app.service
```

두 스크립트 모두 변경한 서비스를 재시작하며, 즉시 적용되고 재부팅 후에도 유지됩니다.

| 명령 | 효과 |
|---|---|
| `rt-sched status`, `cpu-partition status` | 적용된 내용을 표시합니다 |
| `sudo rt-sched remove <service>`, `sudo cpu-partition remove <service>` | 하나의 서비스에 대해 되돌립니다 |
| `sudo rt-sched reset`, `sudo cpu-partition reset` | 모든 서비스에 대해 되돌립니다 |

## Changelog

포팅의 각 부분을 어떻게 구현했는지에 대한 자세한 내용입니다:

| 파일 | 내용 |
|---|---|
| [patch.md](changelog-ko/patch.md) | SDK에 변경 사항 적용 |
| [build.md](changelog-ko/build.md) | 빌드 스크립트와 설정 |
| [uboot.md](changelog-ko/uboot.md) | CRZ 보드용 U-Boot |
| [linux.md](changelog-ko/linux.md) | CRZ 보드용 Linux kernel |
| [display.md](changelog-ko/display.md) | LCD 패널과 touchscreen |
| [rootfs.md](changelog-ko/rootfs.md) | Ubuntu root filesystem |
| [flashing.md](changelog-ko/flashing.md) | SD 카드와 eMMC에 flash |
| [falcon.md](changelog-ko/falcon.md) | Falcon mode |
| [rt.md](changelog-ko/rt.md) | RT kernel |
| [gpu.md](changelog-ko/gpu.md) | GPU display mode |
| [audio-event-recognition.md](changelog-ko/audio-event-recognition.md) | Audio event recognition |
| [aer-optimization.md](changelog-ko/aer-optimization.md) | Audio event recognition 최적화 |
| [optimization.md](changelog-ko/optimization.md) | systemd 서비스 우선순위 지정 |
