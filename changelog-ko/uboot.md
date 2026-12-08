# CRZ 보드용 U-Boot

[English](../changelog/uboot.md) | **한국어**

TI reference board용 U-Boot를 CRZ 보드의 하드웨어와 eMMC 부팅에 맞게 수정했습니다.

### board-support/ti-u-boot/arch/arm/dts/k3-am625-sk-binman.dtsi

- 원본 SDK는 HS-FS(High Security - Field Securable) R5 SPL image와 GP(General Purpose) R5 SPL image를 모두 빌드하며, 실제 R5 SPL로는 HS-FS image를 사용합니다. CRZ 보드는 HS-FS image로 부팅할 수 없는 GP AM625를 사용하므로, R5 SPL로 GP image를 사용하도록 변경했습니다.

### board-support/ti-u-boot/board/ti/am62x/evm.c

- 원본 SDK는 항상 SD 카드에서 kernel과 rootfs를 로드합니다(`mmcdev=1`, `bootpart=1:2`). 이제 `board_late_init()`이 `CTRLMMR_MAIN_DEVSTAT`에서 보드의 pin 상태를 읽습니다. eMMC가 선택되어 있으면(SW1 OFF-ON-ON-OFF) `mmcdev=0`과 `bootpart=0:1`로 설정하여, U-Boot가 eMMC의 partition 1에서 Linux를 부팅하도록 합니다.

### board-support/ti-u-boot/board/ti/common/board_detect.c

- 원본 SDK의 `do_board_detect_am6()`는 보드를 식별하기 위해 EEPROM을 읽으려고 합니다. CRZ 보드에는 이러한 EEPROM이 없으므로 이 읽기를 비활성화했습니다. 대신 보드 정보를 코드에서 직접 지정합니다.

### board-support/ti-u-boot/configs/am62x_evm_a53_defconfig

- eMMC에서 부팅할 때 원본 SDK의 A53 SPL은 sector `0x1400`에서 `u-boot.img`를 로드합니다. 이제 sector `0x1000`에서 로드합니다. U-Boot image가 기존 offset에서는 boot partition에 들어가지 않았기 때문에 위치를 변경했습니다.

### board-support/ti-u-boot/configs/am62x_evm_r5_defconfig

- 원본 SDK의 R5 SPL은 SRAM에서 실행될 때(DRAM으로 relocate되기 전) heap으로 `0x7000` byte를 확보합니다. 이 크기로는 R5 SPL의 heap이 부족했으므로 `0x9000`으로 늘렸습니다.

### board-support/ti-u-boot/dts/upstream/src/arm64/ti/k3-am625-sk-common.dtsi

- TI reference board에는 I2C1 주소 0x22에 TCA6424 GPIO expander가 있습니다. CRZ 보드에는 이 장치가 없으므로, 컴파일 오류만 방지하는 stub으로 node를 축소했습니다.

### board-support/ti-u-boot/dts/upstream/src/arm64/ti/k3-am625-sk.dts

- TI reference board에는 2 GB의 DRAM이 탑재되어 있습니다. CRZ 보드에 맞게 이 값을 1 GB로 변경했습니다.
