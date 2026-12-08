# 디스플레이와 터치

[English](../changelog/display.md) | **한국어**

BSD101WX1-300 LCD 패널과 FT5306 touch controller를 지원하기 위한 device tree, driver, 빌드 설정 변경 사항입니다.

## Device Tree

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-common.dtsi

- 디스플레이 backlight를 위한 `backlight` node를 추가했습니다. 이 node는 밝기 레벨, channel, period, flag를 설정합니다. PWM backlight driver가 이 값들을 읽습니다.
- SoC 내부 PWM 하드웨어인 EPWM controller를 활성화했습니다. 이 controller로 패널 backlight를 제어합니다. Ball E19(`0x1ac`)를 mux하여 PWM 신호가 이 ball로 출력되도록 했습니다.
- `dss`(display subsystem) node의 `pixel-format` 값을 `BGR24`로 설정했습니다. display driver는 이 값을 읽어 디스플레이의 색상을 올바르게 처리합니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am62x-sk-common.dtsi

- Ball N20(`0x094`)을 GPIO output(`GPIO0_36`)으로 mux했습니다. LCD 패널 enable 핀은 ball N20에 연결되어 있으며, 디스플레이용 overlay가 enable 신호를 `GPIO0_36`에 할당합니다. 이 mux를 통해 enable 신호가 패널에 전달됩니다.
- Display Subsystem의 video port 2(`port@1`)를 삭제했습니다. 대신 디스플레이용 overlay에서 설정합니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-bsd101wx1-300.dtso

이 overlay는 device tree에 BSD101WX1-300 패널 지원을 추가합니다.
- `display` node를 추가했습니다. 이 node는 디스플레이 backlight로 `backlight` node를 사용합니다. enable 신호를 `GPIO0_36`에 할당합니다.
- FT5306 touch controller node를 I2C(Inter-Integrated Circuit)에 추가했습니다.
    - Ball M22(`0x0a4`)를 GPIO input(`GPIO0_40`)으로 mux하고, FT5306 touch interrupt를 `GPIO0_40`에 할당했습니다.
    - Ball P25(`0x07c`)를 GPIO output(`GPIO0_31`)으로 mux하고, FT5306 reset을 `GPIO0_31`에 할당했습니다.
    - 이 node의 I2C 주소와 touchscreen 해상도도 설정했습니다.
- 디스플레이는 Display Subsystem video port 2(`port@1`)에 연결됩니다. DSS는 display controller 역할을 하는 SoC 내부의 하드웨어입니다. `display` node의 `endpoint`와 DSS video port 2의 `endpoint`가 서로를 가리키도록 연결합니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/Makefile

- `k3-am625-sk-bsd101wx1-300.dtbo`를 device tree overlay 파일 목록에 추가했습니다. `make dtbs`가 다른 device tree overlay와 함께 이 파일을 빌드합니다.

## Drivers

### board-support/ti-linux-kernel/drivers/gpu/drm/panel/panel-simple.c

- 지원 디스플레이 목록에 BSD101WX1-300 디스플레이를 추가했습니다. clock, 해상도 등 디스플레이의 parameter를 설정했습니다.

### board-support/ti-linux-kernel/drivers/gpu/drm/tidss/tidss_dispc.c

- tidss는 SoC 내부 DSS 하드웨어의 driver입니다. tidss는 `pixel-format` 값을 확인합니다. 값이 `RGB24`가 아니면 red와 blue 값을 서로 바꿉니다. CRZ 보드에서는 `BGR24`로 설정되어 있으므로, 패널이 올바른 색상을 표시하려면 이 swap이 필요합니다.

### board-support/ti-linux-kernel/drivers/gpu/drm/tidss/tidss_drv.c

- device tree에서 설정한 `dss` node의 `pixel-format`을 읽어, `tidss_dispc.c`에서 사용할 수 있도록 합니다.

## 빌드

### board-support/ti-linux-kernel/arch/arm64/configs/defconfig

- 디스플레이, backlight, touch controller의 driver를 built-in으로 빌드하도록 설정했습니다.

### board-support/ti-u-boot/board/ti/am62x/am62x.env

- 패널 지원용 overlay 파일(`k3-am625-sk-bsd101wx1-300.dtbo`)을 `name_overlays`에 추가합니다. 이를 통해 U-Boot가 Linux를 부팅하기 전에 kernel DTB에 overlay를 적용합니다.

### build.sh

- 패널 지원용 overlay 파일(`k3-am625-sk-bsd101wx1-300.dtbo`)을 rootfs의 kernel DTB(`k3-am625-sk.dtb`)와 같은 디렉터리에 복사합니다. 이를 통해 U-Boot가 `name_overlays`에 지정된 overlay를 DTB에 적용할 수 있게 됩니다.
