# CRZ 보드용 Linux kernel

[English](../changelog/linux.md) | **한국어**

TI reference board용 device tree를 CRZ 보드의 하드웨어(DRAM, LED, push button, USB 등)에 맞게 수정했습니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-common.dtsi

- CRZ 보드에 없는 장치를 device tree에서 제거했습니다. 여기에는 power regulator, HDMI connector, audio card, TPS6598x USB-PD controller, TCA6424 GPIO expander가 포함됩니다.
- device tree의 `led-0` node를 `GPIO0_13`으로 옮겼습니다. 이 GPIO의 ball은 CRZ 보드의 LED에 연결되어 있습니다.
- `sw1` node를 `GPIO1_49`에 할당했습니다. 이 GPIO의 ball은 보드의 push button에 연결되어 있습니다.
- CRZ 보드에 없는 USB-PD controller를 가리키지 않도록 `usb0` node를 수정했습니다.
- 보드의 SD 카드 슬롯 controller인 `sdhci1` node가 CRZ 보드에 없는 power regulator를 가리키지 않도록 수정했습니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk.dts

- TI reference board에는 2 GB의 DRAM이 탑재되어 있습니다. CRZ 보드에 맞게 이 값을 1 GB로 변경했습니다.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am62x-sk-common.dtsi

- USB0과 USB1에 연결된 ball(`0x254`와 `0x258`)을 GPIO input으로 mux했습니다.
- Ball C17(`0x244`)을 GPIO input(`GPIO1_49`)으로 mux했습니다. 보드의 push button은 ball C17에 연결되어 있고, `sw1` node는 `GPIO1_49`에 할당되어 있으므로, push button이 kernel에 input으로 노출됩니다.
- Ball H21(`0x034`)을 GPIO output(`GPIO0_13`)으로 mux했습니다. 보드의 LED0은 ball H21에 연결되어 있고, `led0` node는 `GPIO0_13`에 할당되어 있으므로, LED0이 kernel에 output으로 노출됩니다.
- Ball H24(`0x000`)를 GPIO output(`GPIO0_0`)으로 mux했습니다. 보드의 LED1은 ball H24에 연결되어 있습니다. device tree에 LED1용 node는 없지만, `GPIO0_0`의 GPIO device를 직접 사용하여 접근할 수 있습니다.
- `ospi` node를 비활성화하고 pin 설정을 삭제했습니다. CRZ 보드는 OSPI flash를 사용하지 않기 때문입니다.
