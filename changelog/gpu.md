# GPU

### image/powervr/rogue_33.15.11.3_v1.fw, image/powervr/LICENSE.powervr

- The stock SDK doesn't provide firmware for the upstream `powervr` driver. The firmware it loads (`rogue_33.15.11.3_v1.fw`) and its required license file are added to the repo, so they can be installed into the rootfs.

### image/custom_datafs_make.sh

- The script now copies the PowerVR firmware and license into `/usr/lib/firmware/powervr` of the overlay. The files are kept in `image/powervr` because `build.sh` empties `custom_datafs/usr/lib`.

### ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh

- In the default display mode, Weston composites on the CPU. The script now also installs labwc and Mesa's Vulkan drivers and a `labwc.service`, which renders through GLES2 on Zink on the PowerVR Vulkan driver. The service is disabled by default and waits for the `powervr` render node, which can appear late because the driver is a module.
- A new `/usr/local/bin/display-mode` switches between `weston` and `gpu`. In GPU mode, it sets `MESA_LOADER_DRIVER_OVERRIDE=zink` and `PVR_I_WANT_A_BROKEN_VULKAN_DRIVER=1` in `/etc/environment` and in systemd's default environment, so apps render on the GPU however they are started. Switching back to `weston` removes them.
- Mesa is held at Ubuntu's 26.0.3 through an apt pin, because 26.0.8 shows GPU-rendered windows without an alpha channel in greyscale (a Zink bug fixed upstream in 26.1.2).
