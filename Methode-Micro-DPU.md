# Introduction

The **Methode Micro-DPU** (or µDPU) is a versatile, compact, single-channel distribution point unit
(DPU) featuring a dual core ARM cortex A53 embedded processor, 2x SFP 20-pin connectors, 1x USB Type-C management port, 2x RJ45 connectors and is powered using a local 12V to 18V power supply.
<img src="slika" width="700"/>

# Building

To build firmware for the Micro-DPU using Replica.one, first clone the main repository as described in `docs/QUICKSTART.md`.

Next, invoke the build process using `make`:
```
make CTARGET=aarch64-unknown-linux-gnu package_methode-udpu
```
Sample (cached) build can be seen here:
asciinema1

# Firmware
A successful build will generate the following files in the `output/` directory:

* `atf-boot-arm64-mvebu-methode-udpu.bin` — 
* `atf-flash-arm64-mvebu-methode-udpu.bin` — Trusted Firmware-A binary with U-Boot 
* `gentoo-arm64-mvebu-methode-udpu.img.xz` — XZ compressed raw firmware disk image
* `sysdesc-arm64-mvebu-methode-udpu.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.
* `uboot-arm64-mvebu-methode-udpu.bin` — U-Boot binary 

# Flashing
The `atf-flash-arm64-mvebu-methode-udpu.bin` and `gentoo-arm64-mvebu-methode-udpu.img.xz` files are used for flashing. UART access is required. The device needs to be opened in order to get UART access.

### Flashing U-Boot
1. Prepare a FAT32 formatted USB drive with the `atf-flash-arm64-mvebu-methode-udpu.bin` binary placed in the root directory of the drive _(eg. /dev/sdX1/atf-flash-arm64-mvebu-methode-udpu.bin)_

2. Enter the U-Boot command console by powering on the device, and once `Hit any key to stop autoboot` is visible press the `Enter` key

3. Connect the USB drive to the device and run `usb start`

4. Make sure the USB drive is detected by running `usb tree`

5. Run: `bubt atf-flash-arm64-mvebu-methode-udpu.bin spi usb`

6. Once the command has finished remove the USB drive and reboot the device.

> **_Optionally:_** reset the U-Boot environment to the default values with `env default -a` then `env save`.


### Flashing the Replica image
Prepare a bootable USB drive using the `gentoo-arm64-mvebu-methode-udpu.img.xz` file:
1. Decompress the file with `unxz gentoo-arm64-mvebu-methode-udpu.img.xz`
2. Create the bootable USB drive with `dd if=gentoo-arm64-mvebu-methode-udpu.img of=/dev/sdX bs=4M status=progress && sync`

Boot from the USB drive:
1. Plug the USB drive into the device
2. Enter the U-Boot command console
3. Run: `run usb_boot`

Flash the Gentoo image:
1. Move the `gentoo-arm64-mvebu-methode-udpu.img` image file to the device using `scp` or `USB`
2. List all block devices and locate the eMMC storage with `lsblk` (usually `mmcblk0`)
3. Run: `dd if=gentoo-arm64-mvebu-methode-udpu.imgof=/dev/mmcblk0 bs=4M status=progress && reboot`
4. Remove the USB drive

The recording below shows the procedure for flashing the Replica.one firmware:
asciinema2

And lastly the recording below shows the entire boot process:
asciinema3

# Download
Download the precompiled firmware images for this device from [here]().

# Additional resources
* [Micro-DPU Datasheet](http://www.methodedatamate.com/wp-content/uploads/2019/10/micro-DPU-series-Datasheet-Rev1p7-9JUL19-1.pdf)