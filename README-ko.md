# CRZ AM62x 보드 매뉴얼

[English](README.md) | **한국어**

CRZ AM62x 보드에서 Linux(Ubuntu 26.04)를 실행하기 위한 가이드입니다. 아래 단계를 순서대로 따라 하면 보드에서 Ubuntu를 부팅할 수 있습니다. 보드에 BSD101WX1-300 LCD 패널을 연결하면 화면 출력과 터치 입력도 사용할 수 있습니다. USB, Ethernet 등 보드의 주변 장치도 Linux에서 바로 사용할 수 있습니다.

이 프로젝트는 2026년 7월에 배포된 최신 TI Processor SDK(12.01.00.05.03)를 기준으로 합니다. repository에는 SDK 전체가 아니라 CRZ 보드용으로 수정한 부분만 들어 있습니다. 따라서 원본 SDK는 별도로 설치해야 합니다([1단계](#1-baseline-sdk-받기)). 함께 제공되는 스크립트는 이 변경 사항을 원본 SDK에 적용한 뒤([2단계](#2-sdk에-변경-사항-적용)), 보드용 U-Boot, Linux kernel, Ubuntu root filesystem을 빌드합니다([3단계](#3-이미지-빌드)). 빌드한 이미지를 SD 카드에 flash한 뒤([4단계](#4-sd-카드에-flash)), SD 카드를 보드에 연결해 부팅합니다([5단계](#5-부팅)).

SDK를 받아 직접 빌드하지 않고 prebuilt 이미지를 사용할 수도 있습니다([선택 사항: prebuilt 이미지 사용](#선택-사항-prebuilt-이미지-사용)). 이 경우 SDK 다운로드와 빌드 과정을 거치지 않아도 됩니다.

## 목차

- [준비물](#준비물)
- [명령 표기](#명령-표기)
- [선택 사항: prebuilt 이미지 사용](#선택-사항-prebuilt-이미지-사용)
- [0. 호스트 설정](#0-호스트-설정)
- [1. baseline SDK 받기](#1-baseline-sdk-받기)
- [2. SDK에 변경 사항 적용](#2-sdk에-변경-사항-적용)
- [3. 이미지 빌드](#3-이미지-빌드)
- [4. SD 카드에 flash](#4-sd-카드에-flash)
- [5. 부팅](#5-부팅)
- [6. 선택 사항: falcon mode](#6-선택-사항-falcon-mode)
- [7. 선택 사항: eMMC에 설치](#7-선택-사항-emmc에-설치)
- [8. 선택 사항: RT kernel 빌드](#8-선택-사항-rt-kernel-빌드)
- [9. 선택 사항: GPU display mode](#9-선택-사항-gpu-display-mode)
- [10. 선택 사항: audio event recognition](#10-선택-사항-audio-event-recognition)
- [11. 선택 사항: systemd 서비스 최적화](#11-선택-사항-systemd-서비스-최적화)
- [Changelog](#changelog)
- [Repository 구성](#repository-구성)

## 준비물

- CRZ AM62x 보드
- SD 카드: 16GB 이상이어야 합니다.
- 호스트 PC: Ubuntu 22.04 LTS, 인터넷 연결이 필요합니다.
- UART 모듈과 케이블: UART로 보드 콘솔에 접속할 때 사용합니다.
- Ethernet 케이블: 보드를 로컬 네트워크에 연결해야 하는 경우에 필요합니다.
- BSD101WX1-300 LCD 패널과 케이블: 화면 출력과 터치 입력을 사용하는 경우에 필요합니다.

## 명령 표기

각 명령 앞의 프롬프트는 명령을 실행하는 위치를 나타냅니다. `$` 뒤의 부분만 입력하면 됩니다.

| 프롬프트 | 실행 위치 |
|---|---|
| `user@host:~$` | 호스트 PC의 홈 디렉터리 |
| `user@host:~/Downloads$` | 호스트 PC의 다운로드한 파일이 있는 디렉터리 |
| `user@host:~/CRZ_AM62x_Linux$` | 호스트 PC의 clone된 repository |
| `user@host:<SDK>$` | 호스트 PC의 SDK 디렉터리 |
| `user@host:<SDK>/image$` | 호스트 PC의 SDK 디렉터리 안의 `image` 디렉터리 |
| `mango@mango:~$` | 보드의 UART 콘솔 또는 SSH |

`<SDK>`는 1단계에서 선택한 SDK 설치 경로입니다. prebuilt 이미지를 사용하는 경우에는 압축을 푼 디렉터리입니다. 명령에 있는 `<SDK>`는 실제 경로로 바꿔서 입력해야 합니다.

## 선택 사항: prebuilt 이미지 사용

Linux용 prebuilt 이미지는 [Linux 이미지 (Google Drive)](https://drive.google.com/file/d/13gMc3Phf6UXaDf1wxTwukxQLitgI7yw5/view?usp=share_link) 에서 받을 수 있습니다.
(Linux-RT: [Linux-RT 이미지 (Google Drive)](https://drive.google.com/file/d/1MY-jPjhDa9R62rHpDP385txS5_OeqBPc/view?usp=sharing))

prebuilt 이미지를 사용한다면 1-3단계는 건너뛰어도 됩니다.
호스트 PC에서 압축을 풉니다.
```
user@host:~/Downloads$ tar xzf Linux-image.tar.gz
```

압축을 풀면 `image` 디렉터리만 생성됩니다. 이후 4단계부터 진행합니다(eMMC에 설치하는 경우 7단계부터 진행합니다).

두 이미지 모두 falcon mode(6단계)로 부팅하며, audio event recognition(10단계)이 포함되어 있습니다.

## 0. 호스트 설정

호스트 PC는 Ubuntu 22.04 (x86_64)라고 가정합니다.

[setup_host.sh](setup_host.sh)는 필요한 패키지를 설치하는 일회성 설정 스크립트입니다.
sudo 권한과 인터넷 연결이 필요합니다.
```
user@host:~$ git clone https://github.com/yoonchulroh/CRZ_AM62x_Linux.git
user@host:~$ cd CRZ_AM62x_Linux
user@host:~/CRZ_AM62x_Linux$ ./setup_host.sh
```

호스트 PC마다 한 번만 실행하면 됩니다.

## 1. baseline SDK 받기

[TI 웹사이트](https://www.ti.com/tool/ko-kr/PROCESSOR-SDK-AM62X)에서 원본 TI SDK를 받습니다.

`ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin`을 다운로드합니다. (PROCESSOR-SDK-LINUX-AM62X > Download options > ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin)

이 파일은 Linux와 Linux-RT 모두에 사용할 수 있습니다.

파일을 다운로드한 후 installer를 실행합니다.

```
user@host:~/Downloads$ chmod +x ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin

user@host:~/Downloads$ ./ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
```

installer 프롬프트에서 SDK를 설치할 경로를 선택합니다. 이 경로는 다음 단계에서 사용합니다.

## 2. SDK에 변경 사항 적용

다음 스크립트를 실행하여 원본 TI SDK를 CRZ 보드용으로 변환합니다. 이 스크립트는 CRZ 보드용 SDK에서 사용되지 않는 부분을 삭제하는 등 SDK를 직접 수정합니다. 따라서 원래 버전이 필요하다면 SDK의 복사본을 보관해 두어야 합니다.

```
user@host:~/CRZ_AM62x_Linux$ ./apply_change.sh <SDK>
```

스크립트는 `Rules.make`의 `TI_SDK_PATH`를 지정한 경로로 설정합니다. 나중에 SDK를 옮기면 이 값을 직접 수정해야 합니다.

## 3. 이미지 빌드

```
user@host:~/CRZ_AM62x_Linux$ cd <SDK>
user@host:<SDK>$ ./build.sh all
```

`all`은 다음 순서로 빌드합니다.
1. U-Boot
2. Linux kernel
3. Ubuntu 26.04 root filesystem

전체 빌드 중 일부만 필요하다면 `build.sh uboot`, `build.sh kernel`, 또는 `build.sh rootfs`를 실행합니다.

rootfs 단계에서는 sudo 비밀번호를 입력받은 후, target root filesystem 내부의 shell로 진입합니다.
스크립트를 실행하라는 안내가 나오면 [./create_ubuntu26.04_arm.sh](overlay/ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh)를 실행합니다. 이 단계에서는 인터넷 연결이 필요합니다.
이후 지역을 선택하라는 안내가 나오며, 종료하라는 안내가 나오면 `exit`를 실행하여 빌드를 마무리합니다.

## 4. SD 카드에 flash

호스트 PC에 SD 카드를 연결한 후, `image` 디렉터리에서 스크립트를 실행합니다. 이때 sudo로 스크립트를 실행해야 합니다. 주어진 저장 장치 목록에서 SD 카드의 장치 번호를 선택합니다. 선택한 드라이브의 모든 데이터가 지워지므로, 해당 장치를 지워도 괜찮은지 반드시 다시 확인하십시오.

```
user@host:<SDK>$ cd image
user@host:<SDK>/image$ sudo ./create-sdcard_ubuntu.sh
```

## 5. 부팅

보드의 SW1을 ON-ON-ON-OFF로 설정합니다. SD 카드를 보드에 넣고 전원 스위치를 켭니다.

Host PC에 보드가 UART 모듈을 통해 연결되어 있다면, 보드의 UART 콘솔에 접속할 수 있습니다. Picocom을 사용할 경우 다음 명령을 실행하면 됩니다.
```
user@host:~$ sudo picocom -b 115200 /dev/[UART FILE - ttyUSB0 등]
```

부팅이 끝나면 로그인 프롬프트가 나타납니다. `root` / `root` 또는 `mango` / `mango`로 로그인하면 보드의 Linux shell을 사용할 수 있습니다.

보드가 이더넷을 통해 로컬 네트워크에 연결되어 있다면, `mango` / `mango`로 보드에 SSH 접속할 수도 있습니다.

## 6. 선택 사항: falcon mode

falcon mode에서는 R5 SPL이 A53 SPL과 U-Boot를 건너뛰고 Linux를 직접 부팅합니다.
U-Boot를 거치는 것에 비해 부팅 시간을 줄일 수 있습니다. 다만 U-Boot 콘솔은 사용할 수 없게 됩니다.

다음 명령을 실행하여 이미지가 falcon mode를 사용하도록 합니다. falcon을 빌드하기 전에 `./build.sh all`(또는 `./build.sh kernel`)을 최소 한 번 실행해야 합니다.
```
user@host:<SDK>$ ./build.sh falcon
```
4단계와 같이 SD 카드에 flash하고 보드를 부팅합니다.

`./build.sh uboot`(또는 `./build.sh all`)를 실행한 후 SD 카드에 flash하면 U-Boot를 거치는 일반 부팅으로 돌아갑니다.

## 7. 선택 사항: eMMC에 설치

eMMC를 flash하는 SD 카드를 만듭니다. 4단계와 같이 목록에서 SD 카드의 장치 번호를 선택합니다.

```
user@host:<SDK>$ cd image
user@host:<SDK>/image$ sudo ./make_auto_eMMC_fuse_SD.sh
```

SD 카드로 부팅하도록 SW1을 ON-ON-ON-OFF로 설정합니다.
SD 카드가 연결된 보드를 부팅한 뒤 UART 콘솔에서 `root`로 로그인합니다. 그러면 [S99_Fusing_eMMC_FS.sh](overlay/image/custom_datafs/root/S99_Fusing_eMMC_FS.sh)가 자동으로 실행되어 eMMC에 설치합니다.

이후 전원을 끄고 SD 카드를 제거한 다음, SW1을 OFF-ON-ON-OFF로 설정하고 전원을 켜면 보드가 eMMC로 부팅합니다.

## 8. 선택 사항: RT kernel 빌드

PREEMPT_RT kernel을 빌드하려면 2단계 대신(또는 2단계 이후에) [rt_change.sh](rt_change.sh)를 실행합니다. 기존 SDK를 RT 버전으로 변환하므로, 원본 SDK 또는 non-RT 버전이 필요하다면 복사본을 보관해 두어야 합니다.

```
user@host:~/CRZ_AM62x_Linux$ ./rt_change.sh <SDK>
```

이후 3단계부터 다시 시작하면 됩니다. 부팅을 했을 때 보드에서 `uname -r`을 실행하면 `6.18.38-rt`가 표시됩니다.

Linux kernel만을 빌드할 경우, `build.sh kernel` 대신 `./build.sh kernel-rt`를 사용합니다.

## 9. 선택 사항: GPU display mode

기본 설정에서는 Weston compositor를 사용해 연결된 디스플레이에 화면을 표시합니다. 이때 Weston이 CPU로 화면을 그리게 됩니다.

GPU를 사용하여 화면을 그리면 CPU에 가해지는 부하를 줄일 수 있습니다. 이를 위해서 보드를 Weston 모드에서 GPU 모드로 전환할 수 있습니다. 보드를 부팅한 뒤 보드의 shell에서 아래 명령을 실행하면 됩니다.

```
mango@mango:~$ sudo display-mode gpu
```

GPU mode에서는 Weston 대신 labwc compositor가 보드의 PowerVR GPU로 화면을 그립니다. GPU mode는 3단계에서 빌드한 root filesystem에 포함되어 있기 때문에, 빌드 또는 flash 과정을 다시 할 필요는 없습니다.

전환은 즉시 적용되며 재부팅 후에도 유지됩니다. `sudo display-mode weston`으로 Weston mode로 돌아올 수 있으며, 인자 없이 `display-mode`를 실행하면 현재 mode를 출력합니다.

Compositor와 각 애플리케이션의 렌더링에 쓰이는 장치는 아래와 같습니다. 화면을 표시하는 애플리케이션은 Wayland protocol을 사용해야 합니다.

| | Weston mode | GPU mode |
|---|---|---|
| Compositor | CPU | GPU |
| cairo app | CPU | CPU |
| GLES 2 app | CPU | GPU |
| Vulkan app | CPU | GPU |

GPU가 사용되고 있는지 확인하려면 labwc의 renderer 줄에서 PowerVR을 찾습니다. 보드에서 아래의 명령을 실행하면 됩니다.
```
mango@mango:~$ journalctl -b -t labwc | grep "GL renderer"
```

`mango` 이외의 사용자도 `render` 그룹에 추가되면 어느 mode에서든 Wayland display socket에 접근할 수 있습니다.
따라서 다른 사용자들도 Wayland 애플리케이션을 실행해 디스플레이에 표시할 수 있습니다.

```
mango@mango:~$ sudo usermod -aG render <user>
```

## 10. 선택 사항: audio event recognition

audio event recognition은 USB 마이크 입력을 듣고 사이렌, 경보, 유리 깨지는 소리 등을 인식하는 기능입니다. 특정 소리가 발생했을 때 화면에 표시하고, 사용자 기기로 알림을 보낼 수 있습니다.

`./build.sh all`을 실행한 뒤, SD 카드에 플래시 하기 전 다음 명령을 실행하여 이 기능을 이미지에 포함시킬 수 있습니다.

```
user@host:<SDK>$ ./build.sh aer
```

처음 부팅된 보드에서는 이 기능이 비활성화되어 있습니다. 아래 명령을 보드에서 실행하면 오디오 이벤트 인식 기능이 시작됩니다.

```
mango@mango:~$ sudo aer enable
```

실행 방법, 설정, 알림, `aer optimize`에 대해서는 [오디오 이벤트 인식 매뉴얼](aer-README-ko.md)을 참고하십시오.

## 11. 선택 사항: systemd 서비스 최적화

보드에서 다음 기능을 사용하면 선택한 systemd 서비스의 평균 latency와 worst-case latency를 낮출 수 있습니다.

- `rt-sched`는 서비스를 real-time scheduling으로 실행하여 scheduler에서 다른 task보다 우선하도록 합니다.
- `cpu-partition`은 특정 CPU 코어가 선택한 서비스만을 실행하게 하고, 다른 프로세스와 인터럽트를 나머지 CPU 코어로 옮깁니다.

이 스크립트들은 audio event recognition과 함께 설치되므로, 10단계와 같이 audio event recognition을 포함하여 이미지를 빌드하고 flash합니다. 만약 audio event recognition을 사용하고 있다면, 이 기능을 사용하기 전 audio event recognition의 최적화를 해제해야 합니다. (`aer default` 실행)

보드에서 다음 명령을 실행해 원하는 systemd 서비스에 최적화를 적용합니다.

```
mango@mango:~$ sudo rt-sched apply my-app.service
mango@mango:~$ sudo cpu-partition apply my-app.service
```

기본적으로 `rt-sched`는 SCHED_FIFO 우선순위 50을 사용하며, `cpu-partition`은 서비스에 CPU 1-3을 할당하고 나머지는 모두 CPU 0에 둡니다. 다른 값은 옵션으로 지정할 수 있습니다.

```
mango@mango:~$ sudo rt-sched --policy rr --priority 30 apply my-app.service

mango@mango:~$ sudo cpu-partition --isolated 2-3 --housekeeping 0-1 apply my-app.service
```

두 스크립트 모두 변경한 서비스를 재시작하며, 즉시 적용되고 재부팅 후에도 유지됩니다.

| 명령 | 효과 |
|---|---|
| `sudo rt-sched apply <service>`, `sudo cpu-partition apply <service>` | 원하는 서비스에 적용합니다. |
| `rt-sched status`, `cpu-partition status` | 적용된 내용을 표시합니다. |
| `sudo rt-sched remove <service>`, `sudo cpu-partition remove <service>` | 선택된 서비스에 대해 되돌립니다. |
| `sudo rt-sched reset`, `sudo cpu-partition reset` | 모든 서비스에 대해 되돌립니다. |

## Changelog

포팅의 각 부분을 어떻게 구현했는지에 대한 문서입니다.

| 파일 | 내용 |
|---|---|
| [uboot.md](changelog-ko/uboot.md) | CRZ 보드용 U-Boot |
| [linux.md](changelog-ko/linux.md) | CRZ 보드용 Linux kernel |
| [display.md](changelog-ko/display.md) | 디스플레이와 터치 |
| [rootfs.md](changelog-ko/rootfs.md) | Ubuntu root filesystem |
| [build.md](changelog-ko/build.md) | 빌드 시스템 |
| [flashing.md](changelog-ko/flashing.md) | SD 카드와 eMMC flash |
| [falcon.md](changelog-ko/falcon.md) | Falcon mode 부팅 |
| [gpu.md](changelog-ko/gpu.md) | GPU 렌더링 |
| [rt.md](changelog-ko/rt.md) | RT kernel 지원 |
| [optimization.md](changelog-ko/optimization.md) | 서비스 latency 최적화 |
| [audio-event-recognition.md](changelog-ko/audio-event-recognition.md) | 오디오 이벤트 인식(AER) |
| [aer-optimization.md](changelog-ko/aer-optimization.md) | AER 최적화 |
| [patch.md](changelog-ko/patch.md) | 패치 키트 |

## Repository 구성

| 디렉터리 | 내용 |
|---|---|
| [patches/](patches/) | 원본 SDK 파일에 대한 patch입니다. [apply_change.sh](apply_change.sh)가 적용합니다. |
| [overlay/](overlay/) | 원본 SDK에 없는 파일로, [apply_change.sh](apply_change.sh)가 SDK에 복사합니다. |
| [changed_files/](changed_files/) | 수정되거나 추가된 파일입니다. (참고용) |
| [original_files/](original_files/) | 원본 SDK 또는 2023 버전에 있던 파일 중 수정된 파일입니다. (참고용) |
| [diffs/](diffs/) | [original_files/](original_files/)와 [changed_files/](changed_files/) 사이의 diff입니다. (참고용) |
| [changelog-ko/](changelog-ko/) | 포팅을 어떻게 구현했는지에 대한 문서입니다. (참고용) |
