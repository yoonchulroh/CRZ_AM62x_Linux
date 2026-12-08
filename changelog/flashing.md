# SD Card and eMMC Flashing

**English** | [한국어](../changelog-ko/flashing.md)

Scripts that make a bootable SD card from the built image, and use that SD card to install the system on eMMC.

### image/create-sdcard_ubuntu.sh

- This script flashes the built image to the SD card to create a bootable SD card.
- It partitions the card using `sd.dump` and formats a FAT `boot` partition and an ext `rootfs` partition.
- It copies `tiboot3.bin`, `tispl.bin` and `u-boot.img` to the boot partition.
- It extracts `rootfs.tar.gz` and `custom_datafs.tar.gz` onto the rootfs partition. It extracts `custom_datafs.tar.gz` using `--no-overwrite-dir` flag so that directories that already exist in the rootfs keep their owner and mode. This prevents `custom_datafs.tar.gz` incorrectly overwriting mode for directories that are common to both files.

### image/sd.dump

- This file is the SD card partition table for `create-sdcard_ubuntu.sh`. The script partitions the SD card by running `sfdisk` with this file.
- It results in a 1 GiB bootable FAT partition starting at sector 2048, followed by the rootfs partition.

### image/make_auto_eMMC_fuse_SD.sh

- This script writes an SD card that installs the system to the eMMC.
- It first writes a normal SD card with `create-sdcard_ubuntu.sh`.
- It then mounts to the rootfs partition on the SD card.
- It copies `rootfs.tar.gz` and `custom_datafs.tar.gz` to `/root/update_image` on the SD card.
- It adds `S99_Fusing_eMMC_FS.sh` to `/root/.bashrc`. It makes this eMMC writing script run automatically when the SD card is booted with root.

### image/custom_datafs/root/S99_Fusing_eMMC_FS.sh

- This script writes the bootloaders and rootfs to the eMMC.
- It writes `tiboot3.bin`, `tispl.bin` and `u-boot.img` from the SD boot partition to the eMMC boot0 partition. `u-boot.img` is placed at sector `0x1000`, to match the configuration in `am62x_evm_a53_defconfig`. It then makes boot0 the eMMC boot partition.
- It then runs the scripts in `total_mp_process` to setup the eMMC root filesystem and to set the clock.

### image/custom_datafs/root/total_mp_process/make_emmc_rfs.sh

- This wipes the eMMC user area.
- It creates a single ext4 partition, and extracts `rootfs.tar.gz` and `custom_datafs.tar.gz` from `/root/update_image` onto it.

### image/custom_datafs/root/total_mp_process/check_timeserver.sh

- This script sets the system time from a time server with `rdate` and writes it to the hardware clock.
