# CRZ AM62x Board Manual

**English** | [한국어](README-ko.md)

This repo ports the TI Processor SDK for AM62x to the CRZ board. It holds only the changes made on top of the unmodified SDK. Its scripts apply them to a stock SDK to build U-Boot, the Linux kernel and an Ubuntu 26.04 root filesystem for the board.

## Repository Layout

| Directory | Contents |
|---|---|
| `patches/` | Patches to stock SDK files. Applied by `apply_change.sh`. |
| `overlay/` | Files that are not in the stock SDK, copied into it by `apply_change.sh`. |
| `changed_files/` | Files that were modified or added. (For reference) |
| `original_files/` | Files in stock SDK or 2023 version that were modified. (For reference) |
| `diffs/` | Diffs between `original_files/` and `changed_files/`. (For reference) |
| `changelog/` | Documentation on how the porting was implemented. (For reference) |

## Optional: Using the prebuilt image

Prebuilt image for Linux is available at https://drive.google.com/file/d/13gMc3Phf6UXaDf1wxTwukxQLitgI7yw5/view?usp=share_link.
(Linux-rt image: https://drive.google.com/file/d/1MY-jPjhDa9R62rHpDP385txS5_OeqBPc/view?usp=sharing)
Both boot in falcon mode (step 6) and include audio event recognition (step 10).

If you choose to use the prebuilt image, you can skip steps 0-3.
Extract the archive on the host PC:
```
tar xzf Linux-image.tar.gz
```

This produces only the `image` directory. Then continue from step 4 (or from step 7 when installing to eMMC).

## 0. Set up the host

The host PC is assumed to be Ubuntu 22.04 (x86_64).

`setup_host.sh` is a one-time setup script that installs the dependencies.
It needs sudo and internet access:
```
git clone https://github.com/yoonchulroh/CRZ_AM62x_Linux.git
cd CRZ_AM62x_Linux
./setup_host.sh
```

It only has to be run once per host PC.

## 1. Get the baseline SDK

Get the stock TI SDK from TI website (https://www.ti.com/tool/ko-kr/PROCESSOR-SDK-AM62X).

Download `ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin`. This works for both Linux and Linux-RT.
(PROCESSOR-SDK-LINUX-AM62X - Download options - ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin)

Download the file and execute the installer.

```
chmod +x ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
./ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03-Linux-x86-Install.bin
```

In the installer prompt, choose the path to download the SDK. This path will be used in the next step.

## 2. Apply

Convert the stock TI SDK for the target CRZ board, by running the following script:
```
./apply_change.sh /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
```

This modifies the SDK in place, deleting the parts the CRZ tree does not use and renaming some directories.
Keep a copy of the SDK if you need the stock version.

The script sets `TI_SDK_PATH` in `Rules.make` to the path given. If the SDK is moved later, it needs to be updated manually.

## 3. Build Image

```
cd /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
./build.sh all
```

`all` builds, in order:
1. U-Boot
2. Linux kernel
3. Ubuntu 26.04 root filesystem

If only a part of the entire build is needed, run `build.sh uboot`, `build.sh kernel`, or `build.sh rootfs`.

The build needs internet access for the rootfs step.

The rootfs step asks for your sudo password, then drops you into a shell inside the target root filesystem.
When it asks to run a script, run `./create_ubuntu26.04_arm.sh`.
It will then ask to select region.
When it asks to exit, run `exit` to let the build finish.

## 4. Flash to SD card

Insert the SD card to the host PC, then run the script from the `image` directory:

```
cd image
sudo ./create-sdcard_ubuntu.sh
```

Pick the SD card's device number from the list. Everything on the selected drive is erased, so double check that the device can be safely erased. 

## 5. Boot

Set SW1 on the board to ON-ON-ON-OFF. Put the SD card in the board and toggle the power switch.

You can watch the UART console with:
```
sudo picocom -b 115200 /dev/[UART FILE]
```

Log in as `root` / `root` or `mango` / `mango`.

You can also SSH to the board as `mango` / `mango`.

## 6. Optional: falcon mode

In falcon mode the R5 SPL boots Linux directly, skipping the A53 SPL and U-Boot proper.
This can reduce boot time, but removes U-Boot console.

Make the image use falcon mode by running the following command:
```
./build.sh falcon
```
Flash the SD card as in step 4.

`./build.sh all` (or `./build.sh kernel`) has to be run at least once before building falcon.

`./build.sh uboot` then flashing the SD card switches back to normal boot.

## 7. Optional: install to eMMC

Write an SD card that flashes the eMMC:

```
cd image
sudo ./make_auto_eMMC_fuse_SD.sh
```
Same as step 4, pick the SD card's device number from the list.

Set SW1 to ON-ON-ON-OFF to boot from SD card.
Log in as `root` on the UART console. This automatically runs `S99_Fusing_eMMC_FS.sh` to install to eMMC.
Then power off, remove the SD card, set SW1 to OFF-ON-ON-OFF and power on to boot from eMMC.

## 8. Optional: RT kernel build

To build a PREEMPT_RT kernel, run `rt_change.sh` instead of (or after) step 2.

```
./rt_change.sh /path/to/ti-processor-sdk-linux-am62xx-evm-12.01.00.05.03
```

Build the kernel with `./build.sh kernel-rt`. `./build.sh kernel` will fail. `./build.sh all` builds the RT kernel too.

On the board, `uname -r` will show `6.18.38-rt`.

## 9. Optional: GPU display mode

The image boots in Weston mode: Weston draws the display on the CPU. In GPU mode, labwc draws it on the PowerVR GPU instead. Both are in the root filesystem built in step 3.

Switch to GPU display mode on the board:

```
sudo display-mode gpu
```

The switch takes effect immediately and is kept across reboots. `sudo display-mode weston` switches back, and `display-mode` without an argument prints the current mode.

What renders where:

| | Weston mode | GPU mode |
|---|---|---|
| Compositor | CPU | GPU |
| cairo app | CPU | CPU |
| GLES 2 app | CPU | GPU |
| Vulkan app | CPU | GPU |

To check that the GPU is in use, look for PowerVR in labwc's renderer line:
```
journalctl -b -t labwc | grep "GL renderer"
```

### Other users

Users other than `mango` can reach the display socket, in either mode, once they are in the `render` group (after logging in again):

```
sudo usermod -aG render <user>
```

## 10. Optional: audio event recognition

Audio event recognition listens to a USB microphone, recognizes sounds such as sirens, alarms and breaking glass, shows them on the LCD and sends MQTT notifications to subscribers. Build it into the image with:

```
./build.sh aer
```

Then flash the SD card as in step 4. It is installed but not started; see [aer README](aer-README.md) for starting it, configuration, notifications and `aer optimize`.

## 11. Optional: prioritize systemd services

Two scripts lower the average and worst-case latency of chosen systemd services, including custom services:

- `rt-sched` runs a service with real-time scheduling, so it preempts normal tasks.
- `cpu-partition` reserves CPUs for chosen services and moves every other process and the interrupts to the remaining CPUs.

The scripts are installed with audio event recognition, so build and flash the image with it as in step 10. On the board, audio event recognition must be disabled while you use the scripts for your own services:

```
sudo aer default
sudo aer disable
```

Then apply the scripts to your services:

```
sudo rt-sched apply my-app.service
sudo cpu-partition apply my-app.service
```

By default, `rt-sched` uses SCHED_FIFO priority 50, and `cpu-partition` gives the services CPUs 1-3 and puts everything else on CPU 0. Choose other values with the options:

```
sudo rt-sched --policy rr --priority 30 apply my-app.service
sudo cpu-partition --isolated 2-3 --housekeeping 0-1 apply my-app.service
```

Both restart the services they change, take effect immediately and are kept across reboots.

| Command | Effect |
|---|---|
| `rt-sched status`, `cpu-partition status` | show what is applied |
| `sudo rt-sched remove <service>`, `sudo cpu-partition remove <service>` | undo for one service |
| `sudo rt-sched reset`, `sudo cpu-partition reset` | undo for all services |

## Changelog

Details on how each part of the port was implemented:

| File | Contents |
|---|---|
| [patch.md](changelog/patch.md) | Applying the changes to the SDK |
| [build.md](changelog/build.md) | Build scripts and settings |
| [uboot.md](changelog/uboot.md) | U-Boot for the CRZ board |
| [linux.md](changelog/linux.md) | Linux kernel for the CRZ board |
| [display.md](changelog/display.md) | LCD panel and touchscreen |
| [rootfs.md](changelog/rootfs.md) | Ubuntu root filesystem |
| [flashing.md](changelog/flashing.md) | Flashing to SD card and eMMC |
| [falcon.md](changelog/falcon.md) | Falcon mode |
| [rt.md](changelog/rt.md) | RT kernel |
| [gpu.md](changelog/gpu.md) | GPU display mode |
| [audio-event-recognition.md](changelog/audio-event-recognition.md) | Audio event recognition |
| [aer-optimization.md](changelog/aer-optimization.md) | Audio event recognition optimization |
| [optimization.md](changelog/optimization.md) | Prioritizing systemd services |
