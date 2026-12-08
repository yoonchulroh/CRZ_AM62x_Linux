# Ubuntu root filesystem

[English](../changelog/rootfs.md) | **한국어**

arm64용 Ubuntu 26.04 userspace를 다운로드하고 설정하여 보드의 root filesystem을 만듭니다.

### ubuntu-26.04/create_ubuntu26.04.sh

- 이 스크립트는 arm64용 Ubuntu 26.04 base userspace를 다운로드합니다(kernel이나 bootloader는 다운로드하지 않습니다).
- 그런 다음 해당 userspace에서 arm64 binary를 실행할 수 있도록 `qemu-user`를 설정합니다.
- 사용자가 userspace 설정 스크립트(`create_ubuntu26.04_arm.sh`)를 실행할 수 있도록 Ubuntu userspace로 `chroot`합니다.
- 설정이 끝나면 userspace를 `image/rootfs.tar.gz`로 묶습니다.

### ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh

- 다운로드한 Ubuntu 26.04 userspace 내부에서 실행하는 설정 스크립트입니다.
- 기본 사용자를 만들고, 네트워크를 설정하고, dependency를 설치합니다.
- Weston compositor를 systemd 서비스로 등록합니다. Weston의 socket은 `render` 그룹이 접근할 수 있는 고정된 위치에 생성됩니다. Wayland application이 어느 socket에 연결해야 하는지 알 수 있도록 `WAYLAND_DISPLAY`가 이 socket을 가리키도록 설정합니다.
