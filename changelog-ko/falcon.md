# Falcon mode 부팅

[English](../changelog/falcon.md) | **한국어**

U-Boot를 건너뛰고, R5 SPL이 로드한 Linux kernel을 TF-A가 바로 실행하도록 하는 부팅 방식입니다.

### makerules/Makefile_u-boot-falcon

- falcon mode로 U-Boot를 빌드하기 위한 새 makefile입니다.
- 일반 부팅에서는 R5 SPL과 A53 SPL 사이에 TF-A(Trusted Firmware-A)가 실행됩니다. 이를 falcon mode용으로 다시 빌드합니다.
- 다시 빌드할 때 `PRELOADED_BL33_BASE` 값을 `0x82000000`으로 지정합니다. 이는 TF-A가 끝났을 때 jump할 주소입니다. 일반적으로는 A53 SPL로 jump하지만, falcon mode에서는 R5 SPL이 로드한 Linux kernel image로 jump합니다.
- 다시 빌드할 때 `K3_HW_CONFIG_BASE` 값도 `0x88000000`으로 지정합니다. 이는 TF-A가 끝났을 때 `x0` register에 저장되는 값입니다. falcon mode에서는 R5 SPL이 로드한 DTB의 주소입니다. Linux kernel은 이 값을 읽어 device tree를 찾습니다.

### image/falcon/fitImage.its

- Falcon mode에서 `fitImage`는 Linux kernel과 DTB를 담으며, R5 SPL이 로드합니다. `fitImage.its`는 `fitImage`의 빌드 설정을 정의하는 파일입니다. 이 파일을 컴파일하면 `fitImage`가 만들어지며, R5 SPL은 kernel image를 `0x82000000`에, DTB를 `0x88000000`에 로드하게 됩니다.

### build.sh

- 이미지가 falcon mode로 부팅하도록 하는 `falcon` 빌드 옵션을 추가했습니다.
- 이 옵션은 `Makefile_u-boot-falcon`으로 U-Boot를 빌드합니다.
- falcon mode용 `tiboot3.bin`(R5 SPL)을 boot image 위치에 배치합니다.
- `tifalcon.bin`을 `custom_datafs`의 `/boot`에 배치합니다. 이는 falcon mode에서 `tispl.bin`을 대체하는 파일입니다. 불필요한 A53 SPL은 포함하지 않고, TF-A처럼 Linux kernel을 실행하기 전에 실행되어야 하는 firmware만 담고 있습니다.
- 디스플레이 패널용 overlay(`k3-am625-sk-bsd101wx1-300.dtso`)를 빌드 시점에 DTB에 병합합니다. 일반 부팅에서는 U-Boot가 overlay를 적용하지만, falcon mode에서는 U-Boot를 건너뛰어 부팅 시점에 overlay를 적용할 수 없기 때문입니다.
- `fitImage.its`에 대해 `mkimage`를 실행하여 `fitImage`를 빌드하고, `custom_datafs`의 `/boot`에 배치합니다.
- `clean` 옵션이 falcon TF-A 빌드, `tifalcon.bin`, `fitImage`도 함께 지우도록 수정했습니다.

### board-support/ti-u-boot/arch/arm/mach-k3/am62x/am625_init.c

- falcon mode는 filesystem에서 특정 이름의 파일(`tifalcon.bin`과 `fitImage`)을 로드해야 하므로, raw mode(고정된 sector에서 부팅)로는 부팅할 수 없습니다. 빌드 설정에서 raw mode를 허용할 때만 raw mode를 사용하도록 boot mode 확인 코드를 수정했습니다. falcon mode 빌드는 설정에서 raw mode를 끄므로 raw mode로 부팅하지 않습니다.

### board-support/ti-u-boot/arch/arm/mach-k3/common.c

- R5 SPL 내부에서 실행되는 `k3_falcon_fdt_add_bootargs()`는 일반 부팅에서는 U-Boot가 작성하는 kernel command line을 대신 작성합니다. 여기에는 kernel 메시지를 UART로 보내는 parameter와 root로 mount할 partition을 지정하는 parameter가 포함됩니다.
- 이 함수가 early kernel 메시지를 UART로 출력하고, root filesystem을 read-write로 mount하며, root filesystem이 ext4임을 지정하는 parameter도 작성하도록 수정했습니다.

### board-support/ti-u-boot/board/ti/am62x/am62x.env

- `falcon_optargs` 변수는 early kernel 메시지를 UART로 출력하기 위한 kernel command line parameter를 담고 있습니다. `k3_falcon_fdt_add_bootargs()`가 kernel command line을 작성할 때 이 값을 사용합니다.

### board-support/ti-u-boot/board/ti/am62x/evm.c

- `am62x.env`의 environment를 R5 SPL에서 로드하기 위해 `falcon_set_boot_env()`를 추가하고 `spl_board_init()`에서 호출합니다.
- eMMC에서 부팅하는 경우, 이 함수는 R5 SPL에서 `mmcdev`/`bootpart`를 eMMC user area로 설정합니다. 일반 부팅에서는 U-Boot에서 이를 설정합니다.
- falcon mode R5 SPL이 boot image가 저장된 partition을 찾아야 하므로 `spl_mmc_fs_boot_partition()`을 추가했습니다.

### board-support/ti-u-boot/common/spl/spl_mmc.c

- 고정된 partition 값을 사용하는 대신 `spl_mmc_fs_boot_partition()`을 호출하도록 수정했습니다. 일반 부팅에서는 R5 SPL이 boot partition의 고정된 offset에서 로드했기 때문에 이 기능이 필요하지 않았습니다. 하지만 falcon mode R5 SPL은 eMMC에서는 partition 1, SD 카드에서는 partition 2에서 로드합니다.
