## Introduction

**Raspberry Pi 4** is a small single-board computer featuring a 1.5 GHz 64-bit quad-core ARM Cortex-A72 processor, on-board 802.11ac Wi-Fi, Bluetooth 5, gigabit Ethernet, four USB ports, and two micro HDMI (HDMI Type D) ports for up to 4K resolution.

<img src="https://i.imgur.com/qPFoFKR.png" width="700"/>

## Building

To build firmware for the Raspberry Pi 4 using Replica.one, first clone the main repository as described in `docs/QUICKSTART.md`.

Next, invoke the build process using `make`:

```
make CTARGET=aarch64-unknown-linux-gnu package_rpi4
```

Sample (cached) build can be seen here:

[![asciicast](https://asciinema.org/a/FHpUDNsCx41dncQ0ciUyPJzyj.svg)](https://asciinema.org/a/FHpUDNsCx41dncQ0ciUyPJzyj)

## Firmware

A successful build will generate the following files in the `output/` directory:

* `gentoo-arm64-raspberry-rpi4.img.xz` — XZ compressed raw firmware disk image

## Flashing

The `output/gentoo-arm64-raspberry-rpi4.img.xz` image contains a pre-formatted raw disk image that you can flash directly onto a microSD card:

**WARNING: possible data loss! Make sure you write to the correct disk device.**

```
$ xz -T0 --stdout ./output/gentoo-arm64-raspberry-rpi4.img.xz | dd of=/dev/sd<X> bs=4M
0+4809 records in
0+4809 records out
312468156 bytes (312 MB, 298 MiB) copied, 26.7969 s, 11.7 MB/s
```

where `<X>` corresponds to a block device on the host.

## Additional resources

* [Gentoo Wiki article](https://wiki.gentoo.org/wiki/Raspberry_Pi4_64_Bit_Install)
* [Arch Linux page](https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-4)

The recording below shows the procedure for preparing the microSD card:

[![asciicast](https://asciinema.org/a/r3GI8saeIQgm1OwBugDB7qBAO.svg)](https://asciinema.org/a/r3GI8saeIQgm1OwBugDB7qBAO)

And lastly the recording below shows the entire boot process:

[![asciicast](https://asciinema.org/a/WP0cUQfWHp5XTAgoHnkzShm05.svg)](https://asciinema.org/a/WP0cUQfWHp5XTAgoHnkzShm05)