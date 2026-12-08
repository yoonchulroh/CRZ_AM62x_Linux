# GPU Rendering

**English** | [한국어](../changelog-ko/gpu.md)

In GPU mode, the display is rendered on the PowerVR GPU instead of the CPU. The default is weston mode, in which the Weston compositor renders on the CPU; `display-mode gpu` switches to GPU mode.

### image/powervr/rogue_33.15.11.3_v1.fw

- The firmware the PowerVR GPU driver needs.

### image/custom_datafs_make.sh

- Installs the PowerVR firmware into the board's file system.

### ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh

- Installs labwc, a Wayland compositor that renders on the GPU, as a service that is off by default.
  - labwc renders using OpenGL (ES 2) on Zink driver.
  - Zink translates OpenGL calls to Vulkan calls. (`MESA_LOADER_DRIVER_OVERRIDE=zink`)
  - The PowerVR Vulkan driver uses the PowerVR firmware to render on GPU.
    - Vulkan driver for this GPU is experimental version. (`PVR_I_WANT_A_BROKEN_VULKAN_DRIVER=1`)
- Installs `display-mode`, which selects what draws the display:
  - `weston`: Weston, rendering on the CPU (default).
  - `gpu`: labwc, rendering on the GPU. OpenGL and Vulkan Apps started afterwards also render on the GPU.
- Holds Mesa at version 26.0.3, because the Ubuntu update to 26.0.8 was found to have a bug (showing some windows in greyscale).
