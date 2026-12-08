# Build System

**English** | [한국어](../changelog-ko/build.md)

The `build.sh` script that builds the CRZ image, and its related build settings.

### Rules.make

- Stock `DESTDIR` is a placeholder that TI's `setup.sh` fills in. It now defaults to `${TI_SDK_PATH}/image_temp`, the directory used by `build.sh`.
- Stock `MAKE_ALL_TARGETS` builds unnecessary components such as ARM benchmarks, cryptodev, and the linux-extras/u-boot-extras packages. It now builds only `u-boot linux linux-dtbs`, the components the CRZ image needs.
- Stock `MAKE_JOBS` is fixed at 32. It now defaults to the host's CPU count (`nproc`) and can be overridden.

### build.sh

- `uboot` builds U-Boot, creating `tiboot3.bin`, `tispl.bin` and `u-boot.img`. They are placed at `/boot-images` of `custom_datafs`.
- `kernel` builds Linux, creating `Image` and `k3-am625-sk.dtb`. They are placed at `/boot` of `custom_datafs`. Kernel modules which are not built into the image are placed at `image/custom_datafs/usr/lib`.
- `rootfs` runs `ubuntu-26.04/create_ubuntu26.04.sh`.
- `all`, the default, runs `uboot`, `kernel` and `rootfs` in order.
- `clean` clears the U-Boot and kernel builds.
- It runs `custom_datafs_make.sh` to pack `custom_datafs` into an archive.

### image/custom_datafs_make.sh

- This script packs `image/custom_datafs`, the files added to Ubuntu base userspace, into `custom_datafs.tar.gz`.
- Every file and directory is archived as owned by root, with group and other write permission removed. This ensures that key directories are owned by root when `custom_datafs` is flashed to the board.
