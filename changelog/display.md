# Display and Touch

**English** | [한국어](../changelog-ko/display.md)

Device tree, driver, and build changes to support the BSD101WX1-300 LCD panel and the FT5306 touch controller.

## Device Tree

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-common.dtsi

- `backlight` node is added for display backlight. This sets levels of brightness, channel, period, and flags. These values are read by the PWM backlight driver.
- EPWM controller, the PWM hardware inside the SoC that can be used to control the panel backlight, is enabled. Ball E19 (`0x1ac`) is muxed to output backlight PWM signal from this hardware.
- `pixel-format` value for `dss` (display subsystem) node is set to `BGR24`. This value is read by the display driver to correctly handle colors for the display.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am62x-sk-common.dtsi

- Ball N20 (`0x094`) is muxed for GPIO output (`GPIO0_36`). LCD panel enable is connected to ball N20, and overlay for the display assigns the enable signal to `GPIO0_36`. This mux allows the enable signal to reach the panel.
- Video port 2 (`port@1`) for the Display Subsystem is deleted. It is set by the overlay for the display instead.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/k3-am625-sk-bsd101wx1-300.dtso

This overlay adds support for BSD101WX1-300 panel to the device tree.
- `display` node is added. This node uses `backlight` node for display backlight. It assigns the enable signal to `GPIO0_36`.
- Touch controller node for FT5306 controller is added to I2C (Inter-Integrated Circuit). Ball M22 (`0x0a4`) is muxed for GPIO input (`GPIO0_40`), and FT5306 touch interrupt is assigned to `GPIO0_40`. Ball P25 (`0x07c`) is muxed for GPIO output (`GPIO0_31`), and FT5306 reset is assigned to `GPIO0_31`. Address of this node on I2C, and touchscreen resolution is also set.
- The display is connected to Display Subsystem video port 2 (`port@1`). DSS is a hardware in the SoC that serves as the display controller. `endpoint` port of `display` node points to the endpoint of DSS video port 2. `endpoint` port of DSS video port 2 node points to the endpoint of `display` node.

### board-support/ti-linux-kernel/arch/arm64/boot/dts/ti/Makefile

- `k3-am625-sk-bsd101wx1-300.dtbo` is now added to the list of device tree overlay files. `make dtbs` builds it along with other device tree overlays.

## Drivers

### board-support/ti-linux-kernel/drivers/gpu/drm/panel/panel-simple.c

- BSD101WX1-300 display is added to the list of supported displays. The parameters for the display, such as clock and resolution, are set. 

### board-support/ti-linux-kernel/drivers/gpu/drm/tidss/tidss_dispc.c

- tidss is the driver for the DSS hardware in the SoC. It checks the `pixel-format` value. Since it is not `RGB24`, it swaps red and blue values. This swap is needed for the panel to show correct colors.

### board-support/ti-linux-kernel/drivers/gpu/drm/tidss/tidss_drv.c

- It reads `pixel-format` from the `dss` node, set by the device trees, and makes it available to `tidss_dispc.c`.

## Build

### board-support/ti-linux-kernel/arch/arm64/configs/defconfig

- Drivers for display, backlight, and touch controller are set to be built-in.

### board-support/ti-u-boot/board/ti/am62x/am62x.env

- It adds the overlay file for panel support (`k3-am625-sk-bsd101wx1-300.dtbo`) to `name_overlays`. It makes U-Boot apply the overlay to the kernel DTB before booting Linux.

### build.sh

- It copies overlay file for panel support (`k3-am625-sk-bsd101wx1-300.dtbo`) next to kernel DTB (`k3-am625-sk.dtb`) in the rootfs. This makes the overlay file available to U-Boot, so that `name_overlays` can apply the overlay.
