# GPU

디스플레이를 CPU 대신 PowerVR GPU로 그릴 수 있습니다. GPU mode는 기본적으로 꺼져 있으며, `display-mode gpu`로 켭니다.

### image/powervr/rogue_33.15.11.3_v1.fw

- PowerVR GPU driver에 필요한 firmware입니다.

### image/custom_datafs_make.sh

- PowerVR firmware를 보드의 file system에 설치합니다.

### ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh

- GPU로 렌더링하는 Wayland compositor인 labwc를 기본적으로 꺼진 서비스로 설치합니다.
  - labwc는 Zink driver 위에서 OpenGL(ES 2)로 렌더링합니다.
  - Zink는 OpenGL 호출을 Vulkan 호출로 변환합니다. (`MESA_LOADER_DRIVER_OVERRIDE=zink`)
  - PowerVR Vulkan driver는 PowerVR firmware를 사용하여 GPU로 렌더링합니다.
    - 이 GPU용 Vulkan driver는 실험 버전입니다. (`PVR_I_WANT_A_BROKEN_VULKAN_DRIVER=1`)
- 디스플레이를 무엇으로 그릴지 선택하는 `display-mode`를 설치합니다:
  - `weston`: Weston이 CPU로 렌더링합니다(기본값).
  - `gpu`: labwc가 GPU로 렌더링합니다. 이후에 시작한 OpenGL 및 Vulkan app도 GPU로 렌더링합니다.
- Ubuntu의 26.0.8 업데이트에서 버그(일부 window가 흑백으로 표시됨)가 발견되었기 때문에 Mesa를 26.0.3 버전으로 고정합니다.
