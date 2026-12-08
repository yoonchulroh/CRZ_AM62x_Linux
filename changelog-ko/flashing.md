# SD 카드와 eMMC flash

[English](../changelog/flashing.md) | **한국어**

빌드한 이미지로 부팅 가능한 SD 카드를 만들고, 이 SD 카드로 eMMC에 시스템을 설치하는 스크립트입니다.

### image/create-sdcard_ubuntu.sh

- 이 스크립트는 빌드된 이미지를 SD 카드에 flash하여 부팅 가능한 SD 카드를 만듭니다.
- `sd.dump`를 사용하여 카드를 partition하고, FAT `boot` partition과 ext `rootfs` partition을 format합니다.
- `tiboot3.bin`, `tispl.bin`, `u-boot.img`를 boot partition에 복사합니다.
- `rootfs.tar.gz`와 `custom_datafs.tar.gz`를 rootfs partition에 압축 해제합니다. `custom_datafs.tar.gz`는 `--no-overwrite-dir` flag를 사용하여 압축 해제하므로, rootfs에 이미 있는 디렉터리는 owner와 mode를 그대로 유지합니다. 이를 통해 두 파일에 공통으로 있는 디렉터리의 mode를 `custom_datafs.tar.gz`가 잘못 덮어쓰는 것을 방지합니다.

### image/sd.dump

- 이 파일은 `create-sdcard_ubuntu.sh`가 사용하는 SD 카드 partition table입니다. 스크립트는 이 파일로 `sfdisk`를 실행하여 SD 카드를 partition합니다.
- 그 결과 sector 2048에서 시작하는 1 GiB 크기의 부팅 가능한 FAT partition과, 그 뒤에 이어지는 rootfs partition이 만들어집니다.

### image/make_auto_eMMC_fuse_SD.sh

- 이 스크립트는 시스템을 eMMC에 설치하는 SD 카드를 만듭니다.
- 먼저 `create-sdcard_ubuntu.sh`로 일반 SD 카드를 만듭니다.
- 그런 다음 SD 카드의 rootfs partition을 mount합니다.
- `rootfs.tar.gz`와 `custom_datafs.tar.gz`를 SD 카드의 `/root/update_image`에 복사합니다.
- `/root/.bashrc`에 `S99_Fusing_eMMC_FS.sh`를 추가합니다. 이를 통해 SD 카드로 부팅하여 root로 로그인하면 이 eMMC 쓰기 스크립트가 자동으로 실행됩니다.

### image/custom_datafs/root/S99_Fusing_eMMC_FS.sh

- 이 스크립트는 bootloader와 rootfs를 eMMC에 씁니다.
- SD boot partition의 `tiboot3.bin`, `tispl.bin`, `u-boot.img`를 eMMC boot0 partition에 씁니다. `am62x_evm_a53_defconfig`의 설정과 맞추기 위해 `u-boot.img`는 sector `0x1000`에 배치합니다. 그런 다음 boot0를 eMMC boot partition으로 지정합니다.
- 이후 `total_mp_process`의 스크립트를 실행하여 eMMC root filesystem을 설정하고 시간을 맞춥니다.

### image/custom_datafs/root/total_mp_process/make_emmc_rfs.sh

- eMMC user area를 지웁니다.
- ext4 partition 하나를 만들고, `/root/update_image`의 `rootfs.tar.gz`와 `custom_datafs.tar.gz`를 그 위에 압축 해제합니다.

### image/custom_datafs/root/total_mp_process/check_timeserver.sh

- 이 스크립트는 `rdate`로 time server에서 시스템 시간을 받아 설정하고, 이를 hardware clock에 씁니다.
