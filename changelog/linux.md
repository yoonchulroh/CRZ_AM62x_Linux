# Linux Kernel for the CRZ Board

**English** | [한국어](../changelog-ko/linux.md)

Adapts the TI reference board's device tree to the CRZ board's hardware (DRAM, LEDs, push button, USB, etc.).

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-common.dtsi

- Devices that the CRZ board does not have are removed from the device tree. This includes power regulators, HDMI connetor, audio card, TPS6598x USB-PD controller, and TCA6424 GPIO expander.
- `led-0` node on the device tree is moved to `GPIO0_13`, whose ball is connected to the LED on the CRZ board.
- `sw1` node is assigned to `GPIO1_49`, whose ball is connected to the push button on the board.
- `usb0` node is modified not to point to a USB-PD controller, which does not exist on the CRZ board.
- `sdhci1` node, which is the controller for the SD card slot on the board, is modified not to point at the power regulators, which do not exist on the CRZ board.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk.dts

- TI reference boards have 2 GB of DRAM. This value is changed to 1 GB to match the CRZ board.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am62x-sk-common.dtsi

- Ball connected to USB0 and USB1 (`0x254` and `0x258`) are muxed as GPIO inputs.
- Ball C17 (`0x244`) is muxed for GPIO input (`GPIO1_49`). The push button on the board is connected to ball C17, and `sw1` node is assigned to `GPIO1_49`, revealing the push button to the kernel as input.
- Ball H21 (`0x034`) is muxed for GPIO output (`GPIO0_13`). LED0 on the board is connected to ball H21, and `led0` node is assigned to `GPIO0_13`, revealing LED0 to the kernel as output.
- Ball H24 (`0x000`) is muxed for GPIO output (`GPIO0_0`). LED1 on the board is connected to ball H24. Although there is no node for LED1 on the device tree, it can be accessed by directly using the GPIO device for `GPIO0_0`.
- `ospi` node is disabled and its pin settings are deleted. This is because the CRZ board does not use OSPI flash.
