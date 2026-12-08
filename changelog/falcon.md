# Falcon Mode Boot

**English** | [한국어](../changelog-ko/falcon.md)

A boot mode that skips U-Boot: TF-A directly runs the Linux kernel loaded by the R5 SPL.

### makerules/Makefile_u-boot-falcon

- This new makefile is for building U-Boot with falcon mode.
- TF-A (Trusted Firmware-A), which runs between R5 SPL and A53 SPL on non-falcon mode boots, is rebuilt.
- Rebuilding runs with `PRELOADED_BL33_BASE` value `0x82000000`. This is the address to jump to when TF-A finishes. It would jump to A53 SPL normally, but for falcon mode, it jumps to the Linux kernel image loaded by the R5 SPL.
- Rebuilding also runs with `K3_HW_CONFIG_BASE` value `0x88000000`. This is the value stored to `x0` register when TF-A finishes. For falcon mode, it is the address of the DTB loaded by the R5 SPL. This value is read by the Linux kernel for the device tree.

### image/falcon/fitImage.its

- This file serves as the instructions for building `fitImage`, the file that holds the Linux kernel and the DTB, to be loaded by the R5 SPL. The compiled form of this file is added to `fitImage`, to make the R5 SPL load the kernel image to `0x82000000` and the DTB to `0x88000000`.

### build.sh

- `falcon` build option is added, which makes the image boot in falcon mode.
- This option builds U-Boot with `Makefile_u-boot-falcon`.
- It places falcon mode `tiboot3.bin` (R5 SPL) at the boot images.
- It places `tifalcon.bin` at the `/boot` of `custom_datafs`. This is the `tispl.bin` replacement for falcon mode. It does not contain the unnecessary A53 SPL and just stores firmwares that need to run before loading the Linux kernel, such as TF-A.
- It merges the overlay for the display panel (`k3-am625-sk-bsd101wx1-300.dtso`) into the DTB at build time. This is because while normal boot can have U-Boot apply the overlay, falcon mode skips U-Boot and overlay is not applied at boot time.
- It runs `mkimage` on `fitImage.its` to build the `fitImage`, and places it at the `/boot` of `custom_datafs`.
- `clean` option is modified to clear falcon TF-A build, `tifalcon.bin`, and `fitImage` as well.

### board-support/ti-u-boot/arch/arm/mach-k3/am62x/am625_init.c

- Because falcon mode needs to load particular named files from the filesystem (`tifalcon.bin` and `fitImage`), it cannot boot using raw mode (booting from fixed sector). The boot mode check code was modified to only use raw mode when build configuration allows raw mode. This ensures that falcon mode does not boot with raw mode, since falcon mode build sets raw mode off in the configurations.

### board-support/ti-u-boot/arch/arm/mach-k3/common.c

- `k3_falcon_fdt_add_bootargs()`, which is executed inside the R5 SPL, writes kernel command line that would have been written by U-Boot in normal boot. This includes parameters for sending kernel messages to UART and designating which partition to mount as root.
- This function is modified to also write parameters for printing early kernel messages to UART, mounting the root filesystem as read-write, and declaring that the root filesystem is ext4.

### board-support/ti-u-boot/board/ti/am62x/am62x.env

- `falcon_optargs` variable holds the kernel command line parameter for printing early kernel messages to UART. This value is used by `k3_falcon_fdt_add_bootargs()` to write the kernel command line.

### board-support/ti-u-boot/board/ti/am62x/evm.c

- `falcon_set_boot_env()` is created and called from `spl_board_init()` to load the environment in `am62x.env` to R5 SPL.
- This also sets `mmcdev`/`bootpart` to eMMC user area from R5 SPL, if booting from eMMC. Normal boot sets this in U-Boot.
- `spl_mmc_fs_boot_partition()` is added because falcon mode R5 SPL needs to find the partition that stores the boot image.

### board-support/ti-u-boot/common/spl/spl_mmc.c

- It is modified to call `spl_mmc_fs_boot_partition()`, instead of using fixed partition value. Normal boot did not need this because R5 SPL loaded from a fixed offset in the boot partition. But falcon mode R5 SPL loads from partition 1 on the eMMC and 2 on the SD card.
