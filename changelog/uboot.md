# U-Boot for the CRZ Board

**English** | [한국어](../changelog-ko/uboot.md)

Adapts the TI reference board's U-Boot to the CRZ board's hardware and to booting from eMMC.

### board-support/ti-u-boot/arch/arm/dts/k3-am625-sk-binman.dtsi

- Stock SDK builds both an HS-FS (High Security - Field Securable) and a GP (General Purpose) R5 SPL image, and uses the HS-FS one for the actual R5 SPL. The CRZ board uses a GP AM625, which can't boot the HS-FS image, so it is changed to use GP image for R5 SPL.

### board-support/ti-u-boot/board/ti/am62x/evm.c

- The stock SDK always loads the kernel and rootfs from the SD card (`mmcdev=1`, `bootpart=1:2`). `board_late_init()` now reads the on-board pins from `CTRLMMR_MAIN_DEVSTAT`. If eMMC is selected (SW1 OFF-ON-ON-OFF), it sets `mmcdev=0` and `bootpart=0:1`, so U-Boot boots Linux from partition 1 of the eMMC.

### board-support/ti-u-boot/board/ti/common/board_detect.c

- Stock `do_board_detect_am6()` tries to read from EEPROM to identify the board. The CRZ board has no such EEPROM, so the read is disabled. Instead, board information is written by software.

### board-support/ti-u-boot/configs/am62x_evm_a53_defconfig

- When booting from eMMC, stock A53 SPL loads `u-boot.img` from sector `0x1400`. It now loads it from sector `0x1000`. The location of the U-Boot image was changed because it did not fit into the boot partition at stock offset.

### board-support/ti-u-boot/configs/am62x_evm_r5_defconfig

- Stock R5 SPL reserves `0x7000` bytes for the heap when it runs on SRAM (before it is relocated to DRAM). The R5 SPL ran out of memory with that size, so it is raised to `0x9000`.

### board-support/ti-u-boot/dts/upstream/src/arm64/ti/k3-am625-sk-common.dtsi

- TI reference boards have a TCA6424 GPIO expander at I2C1 address 0x22. The CRZ board does not have it, so the node is reduced to a stub that only prevents compile errors.

### board-support/ti-u-boot/dts/upstream/src/arm64/ti/k3-am625-sk.dts

- TI reference boards have 2 GB of DRAM. This value is changed to 1 GB to match the CRZ board.
