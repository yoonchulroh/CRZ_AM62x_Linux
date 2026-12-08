# Ubuntu Root Filesystem

**English** | [한국어](../changelog-ko/rootfs.md)

Downloads and configures an arm64 Ubuntu 26.04 userspace to build the board's root filesystem.

### ubuntu-26.04/create_ubuntu26.04.sh

- This script downloads Ubuntu 26.04 base userspace for arm64 (It does not download the kernel or the bootloader).
- It then sets up `qemu-user` to run arm64 binaries in that userspace.
- It `chroot` to the Ubuntu userspace so that the user can run the userspace setup script (`create_ubuntu26.04_arm.sh`).
- It packs the userspace into `image/rootfs.tar.gz` after setup.

### ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh

- This is the setup script run inside the downloaded Ubuntu 26.04 userspace, for setup.
- It creates default users, sets up networking, and installs dependencies.
- Weston compositor is created as a systemd service. Its socket is created at a fixed location that is accessible by `render` group. `WAYLAND_DISPLAY` is set to point to that socket, so that Wayland applications know which socket to write to.
