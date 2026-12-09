# CRZ AM62x Board Manual

**English** | [한국어](README-ko.md)

This is a guide to running Linux (Ubuntu 26.04) on the CRZ AM62x board. Follow the steps below in order to boot Ubuntu on the board. With a BSD101WX1-300 LCD panel connected, the display and touch input work as well. The board's other peripherals, such as USB and Ethernet, also work in Linux out of the box.

This project is based on the latest TI Processor SDK (12.01.00.05.03), released in July 2026. The repository holds only the changes made for the CRZ board, not the whole SDK, so the stock SDK has to be installed separately ([step 1](#1-get-the-baseline-sdk)). The included scripts apply these changes to the stock SDK ([step 2](#2-apply-changes-to-the-sdk)), then build U-Boot, the Linux kernel and an Ubuntu root filesystem for the board ([step 3](#3-build-the-image)). Flash the built image to an SD card ([step 4](#4-flash-to-sd-card)), then insert the SD card into the board and boot it ([step 5](#5-boot)).

You can also use a prebuilt image instead of downloading the SDK and building it yourself ([Optional: Using the prebuilt image](#optional-using-the-prebuilt-image)). This skips downloading the SDK and building.

## Table of Contents

- [Requirements](#requirements)
- [Command notation](#command-notation)
- [Optional: Using the prebuilt image](#optional-using-the-prebuilt-image)
- [0. Set up the host](#0-set-up-the-host)
- [1. Get the baseline SDK](#1-get-the-baseline-sdk)
- [2. Apply changes to the SDK](#2-apply-changes-to-the-sdk)
- [3. Build the image](#3-build-the-image)
- [4. Flash to SD card](#4-flash-to-sd-card)
- [5. Boot](#5-boot)
- [6. Optional: Falcon mode](#6-optional-falcon-mode)
- [7. Optional: Install to eMMC](#7-optional-install-to-emmc)
- [8. Optional: Build the RT kernel](#8-optional-build-the-rt-kernel)
- [9. Optional: GPU display mode](#9-optional-gpu-display-mode)
- [10. Optional: Audio event recognition](#10-optional-audio-event-recognition)
- [11. Optional: Optimize systemd services](#11-optional-optimize-systemd-services)
- [Changelog](#changelog)
- [Repository Layout](#repository-layout)

## Requirements

- CRZ AM62x board
- SD card: at least 16GB.
- Host PC: Ubuntu 22.04, with internet access.
- UART module and cables: for accessing the board console over UART.
- Ethernet cable: needed if the board has to be connected to the local network.
- BSD101WX1-300 LCD panel and cable: needed for display output and touch input.

## Command notation

The prompt in front of each command shows where to run it. Type only the part after `$`.

| Prompt | Where to run |
|---|---|
| `user@host:~$` | Host PC, home directory |
| `user@host:~/Downloads$` | Host PC, directory holding the downloaded file |
| `user@host:~/CRZ_AM62x_Linux$` | Host PC, this repository (cloned in step 0) |
| `user@host:<SDK>$` | Host PC, SDK directory |
| `user@host:<SDK>/image$` | Host PC, `image` directory inside the SDK directory |
| `mango@mango:~$` | Board, over the UART console or SSH |

`<SDK>` is the path chosen for the SDK in step 1. If you use the prebuilt image, it is the directory where you extracted the archive. Replace `<SDK>` in the commands with the real path.

## Optional: Using the prebuilt image

The prebuilt Linux image is available at [Linux image (Google Drive)](https://drive.google.com/file/d/13gMc3Phf6UXaDf1wxTwukxQLitgI7yw5/view?usp=share_link).
(Linux-RT: [Linux-RT image (Google Drive)](https://drive.google.com/file/d/1MY-jPjhDa9R62rHpDP385txS5_OeqBPc/view?usp=sharing))

If you use the prebuilt image, you can skip steps 1-3.
Extract the archive on the host PC.
```
user@host:~/Downloads$ tar xzf Linux-image.tar.gz
```

This creates only the `image` directory. Then continue from step 4 (or from step 7 when installing to eMMC).

Both images boot in falcon mode (step 6) and include audio event recognition (step 10).

## 0. Set up the host

The host PC is assumed to be Ubuntu 22.04 (x86_64).

[setup_host.sh](setup_host.sh) is a one-time setup script that installs the required packages.
It needs sudo and internet access.
```
user@host:~$ git clone https://github.com/yoonchulroh/CRZ_AM62x_Linux.git
user@host:~$ cd CRZ_AM62x_Linux
user@host:~/CRZ_AM62x_Linux$ ./setup_host.sh
```

It only has to be run once per host PC.

## 1. Get the baseline SDK

Get the stock TI SDK from the [TI website](https://www.ti.com/tool/PROCESSOR-SDK-AM62X).

Download `ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin`. (PROCESSOR-SDK-LINUX-AM62X > Download options > ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin)

This file works for both Linux and Linux-RT.

Once the download finishes, run the installer.

```
user@host:~/Downloads$ chmod +x ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin

user@host:~/Downloads$ ./ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
```

At the installer prompt, choose where to install the SDK. This path is used in the next steps.

## 2. Apply changes to the SDK

Run the following script to convert the stock TI SDK for the CRZ board. The script modifies the SDK in place, for example by deleting the parts the CRZ board does not use. Keep a copy of the SDK if you need the stock version.

```
user@host:~/CRZ_AM62x_Linux$ ./apply_change.sh <SDK>
```

The script sets `TI_SDK_PATH` in `Rules.make` to the given path. If you move the SDK later, update this value manually.

## 3. Build the image

```
user@host:~/CRZ_AM62x_Linux$ cd <SDK>
user@host:<SDK>$ ./build.sh all
```

`all` builds, in order:
1. U-Boot
2. Linux kernel
3. Ubuntu 26.04 root filesystem

To build only part of it, run `build.sh uboot`, `build.sh kernel` or `build.sh rootfs`.

The rootfs step asks for your sudo password, then drops you into a shell inside the target root filesystem.
When asked to run a script, run [./create_ubuntu26.04_arm.sh](overlay/ubuntu-26.04/custom_datafs/data/create_ubuntu26.04_arm.sh). This step needs internet access.
It then asks you to select a region. When asked to exit, run `exit` to finish the build.

## 4. Flash to SD card

Connect the SD card to the host PC, then run the script from the `image` directory with sudo. Pick the SD card's device number from the list of storage devices. Everything on the selected drive is erased, so double-check that the device is safe to erase.

```
user@host:<SDK>$ cd image
user@host:<SDK>/image$ sudo ./create-sdcard_ubuntu.sh
```

## 5. Boot

Set SW1 on the board to ON-ON-ON-OFF. Insert the SD card into the board and turn on the power switch.

If the board is connected to the host PC through a UART module, you can access the board's UART console. With picocom, run:
```
user@host:~$ sudo picocom -b 115200 /dev/[UART FILE - e.g. ttyUSB0]
```

When booting finishes, a login prompt appears. Log in as `root` / `root` or `mango` / `mango` to use the board's Linux shell.

If the board is connected to the local network over Ethernet, you can also SSH to the board as `mango` / `mango`.

## 6. Optional: Falcon mode

In falcon mode, the R5 SPL skips the A53 SPL and U-Boot and boots Linux directly.
This shortens boot time compared with going through U-Boot, but the U-Boot console is no longer available.

Run the following command to make the image use falcon mode. Run `./build.sh all` (or `./build.sh kernel`) at least once before building falcon.
```
user@host:<SDK>$ ./build.sh falcon
```
Flash the SD card as in step 4 and boot the board.

To go back to the normal boot through U-Boot, run `./build.sh uboot` (or `./build.sh all`) and flash the SD card again.

## 7. Optional: Install to eMMC

Create an SD card that flashes the eMMC. As in step 4, pick the SD card's device number from the list.

```
user@host:<SDK>$ cd image
user@host:<SDK>/image$ sudo ./make_auto_eMMC_fuse_SD.sh
```

Set SW1 to ON-ON-ON-OFF to boot from the SD card.
Boot the board with the SD card inserted, then log in as `root` on the UART console. This automatically runs [S99_Fusing_eMMC_FS.sh](overlay/image/custom_datafs/root/S99_Fusing_eMMC_FS.sh), which installs to eMMC.

Then power off, remove the SD card, set SW1 to OFF-ON-ON-OFF and power on. The board boots from eMMC.

## 8. Optional: Build the RT kernel

To build a PREEMPT_RT kernel, run [rt_change.sh](rt_change.sh) instead of (or after) step 2. It converts the existing SDK to the RT version, so keep a copy if you need the stock SDK or the non-RT version.

```
user@host:~/CRZ_AM62x_Linux$ ./rt_change.sh <SDK>
```

Then start again from step 3. Once booted, running `uname -r` on the board shows `6.18.38-rt`.

To build only the Linux kernel, use `./build.sh kernel-rt` instead of `build.sh kernel`.

## 9. Optional: GPU display mode

By default, the Weston compositor shows the screen on the connected display, and Weston draws it on the CPU.

Drawing the screen on the GPU instead reduces the CPU load. To do this, switch the board from Weston mode to GPU mode by running the following command in the board's shell after it boots.

```
mango@mango:~$ sudo display-mode gpu
```

In GPU mode, the labwc compositor draws the screen on the board's PowerVR GPU instead of Weston. GPU mode is already in the root filesystem built in step 3, so there is no need to rebuild or reflash.

The switch takes effect immediately and is kept across reboots. `sudo display-mode weston` switches back to Weston mode, and `display-mode` without an argument prints the current mode.

The table below shows what renders the compositor and each kind of application. Applications that show something on screen must use the Wayland protocol.

| | Weston mode | GPU mode |
|---|---|---|
| Compositor | CPU | GPU |
| cairo app | CPU | CPU |
| GLES 2 app | CPU | GPU |
| Vulkan app | CPU | GPU |

To check that the GPU is in use, look for PowerVR in labwc's renderer line by running the following on the board.
```
mango@mango:~$ journalctl -b -t labwc | grep "GL renderer"
```

Users other than `mango` can access the Wayland display socket in either mode once they are added to the `render` group.
This lets other users run Wayland applications on the display as well.

```
mango@mango:~$ sudo usermod -aG render <user>
```

## 10. Optional: Audio event recognition

Audio event recognition listens to a USB microphone and recognizes sounds such as sirens, alarms and breaking glass. When a sound of interest occurs, it can show it on the screen and send a notification to the user's devices.

After running `./build.sh all`, run the following command before flashing the SD card to include this feature in the image.

```
user@host:<SDK>$ ./build.sh aer
```

The feature is disabled when the board first boots. Run the following command on the board to start audio event recognition.

```
mango@mango:~$ sudo aer enable
```

For how to start it, configuration, notifications and `aer optimize`, see the [audio event recognition manual](aer-README.md).

## 11. Optional: Optimize systemd services

The following tools on the board lower the average and worst-case latency of chosen systemd services.

- `rt-sched` runs a service with real-time scheduling, so the scheduler favors it over other tasks.
- `cpu-partition` dedicates specific CPU cores to the chosen services and moves other processes and interrupts to the remaining cores.

These scripts are installed with audio event recognition, so build and flash the image with audio event recognition included, as in step 10. If you are using audio event recognition, turn off its optimization (`aer default`) before using these tools.

Run the following commands on the board to optimize the systemd services you want.

```
mango@mango:~$ sudo rt-sched apply my-app.service
mango@mango:~$ sudo cpu-partition apply my-app.service
```

By default, `rt-sched` uses SCHED_FIFO priority 50, and `cpu-partition` gives the services CPUs 1-3 and puts everything else on CPU 0. Use the options to choose other values.

```
mango@mango:~$ sudo rt-sched --policy rr --priority 30 apply my-app.service

mango@mango:~$ sudo cpu-partition --isolated 2-3 --housekeeping 0-1 apply my-app.service
```

Both scripts restart the services they change. Changes take effect immediately and are kept across reboots.

| Command | Effect |
|---|---|
| `sudo rt-sched apply <service>`, `sudo cpu-partition apply <service>` | Apply to a service. |
| `rt-sched status`, `cpu-partition status` | Show what is applied. |
| `sudo rt-sched remove <service>`, `sudo cpu-partition remove <service>` | Undo for one service. |
| `sudo rt-sched reset`, `sudo cpu-partition reset` | Undo for all services. |

## Changelog

Details on how each part of the port was implemented.

| File | Contents |
|---|---|
| [uboot.md](changelog/uboot.md) | U-Boot for the CRZ Board |
| [linux.md](changelog/linux.md) | Linux Kernel for the CRZ Board |
| [display.md](changelog/display.md) | Display and Touch |
| [rootfs.md](changelog/rootfs.md) | Ubuntu Root Filesystem |
| [build.md](changelog/build.md) | Build System |
| [flashing.md](changelog/flashing.md) | SD Card and eMMC Flashing |
| [falcon.md](changelog/falcon.md) | Falcon Mode Boot |
| [gpu.md](changelog/gpu.md) | GPU Rendering |
| [rt.md](changelog/rt.md) | RT Kernel Support |
| [optimization.md](changelog/optimization.md) | Service Latency Optimization |
| [audio-event-recognition.md](changelog/audio-event-recognition.md) | Audio Event Recognition (AER) |
| [aer-optimization.md](changelog/aer-optimization.md) | AER Optimization |
| [patch.md](changelog/patch.md) | Patch Kit |

## Repository Layout

| Directory | Contents |
|---|---|
| [patches/](patches/) | Patches to stock SDK files, applied by [apply_change.sh](apply_change.sh). |
| [overlay/](overlay/) | Files that are not in the stock SDK, copied into it by [apply_change.sh](apply_change.sh). |
| [changed_files/](changed_files/) | Files that were modified or added. (For reference) |
| [original_files/](original_files/) | Files from the stock SDK or the 2023 version that were modified. (For reference) |
| [diffs/](diffs/) | Diffs between [original_files/](original_files/) and [changed_files/](changed_files/). (For reference) |
| [changelog/](changelog/) | Documentation on how the porting was implemented. (For reference) |
