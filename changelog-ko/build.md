# 빌드

### Rules.make

- stock `DESTDIR`은 TI의 `setup.sh`가 채워 넣는 placeholder입니다. 이제 기본값은 `build.sh`가 사용하는 디렉터리인 `${TI_SDK_PATH}/image_temp`입니다.
- stock `MAKE_ALL_TARGETS`는 ARM benchmark, cryptodev, linux-extras/u-boot-extras 패키지 등 불필요한 구성 요소까지 빌드합니다. 이제 CRZ 이미지에 필요한 구성 요소인 `u-boot linux linux-dtbs`만 빌드합니다.
- stock `MAKE_JOBS`는 32로 고정되어 있습니다. 이제 기본값은 호스트의 CPU 수(`nproc`)이며, 다른 값으로 지정할 수 있습니다.

### build.sh

- `uboot`는 U-Boot를 빌드하여 `tiboot3.bin`, `tispl.bin`, `u-boot.img`를 생성합니다. 이 파일들은 `custom_datafs`의 `/boot-images`에 배치됩니다.
- `kernel`은 Linux를 빌드하여 `Image`와 `k3-am625-sk.dtb`를 생성합니다. 이 파일들은 `custom_datafs`의 `/boot`에 배치됩니다. image에 built-in되지 않은 kernel module은 `image/custom_datafs/usr/lib`에 배치됩니다.
- `rootfs`는 `ubuntu-26.04/create_ubuntu26.04.sh`를 실행합니다.
- 기본값인 `all`은 `uboot`, `kernel`, `rootfs`를 순서대로 실행합니다.
- `clean`은 U-Boot와 kernel 빌드 결과를 지웁니다.
- `custom_datafs_make.sh`를 실행하여 `custom_datafs`를 압축 파일로 묶습니다.

### image/custom_datafs_make.sh

- 이 스크립트는 Ubuntu base userspace에 추가되는 파일인 `image/custom_datafs`를 `custom_datafs.tar.gz`로 묶습니다.
- 모든 파일과 디렉터리는 root 소유로, group 및 other 쓰기 권한을 제거한 상태로 압축됩니다. 이를 통해 `custom_datafs`를 보드에 flash했을 때 주요 디렉터리가 root 소유가 되도록 합니다.
