# Introduction

The **Methode Micro-DPU** (or µDPU) is a versatile, compact, single-channel distribution point unit
(DPU) featuring a dual core ARM cortex A53 embedded processor, 2x SFP 20-pin connectors, 1x USB Type-C management port, 2x RJ45 connectors and is powered using a local 12V to 18V power supply.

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

* `atf-boot-arm64-mvebu-methode-udpu.bin` 
* `atf-flash-arm64-mvebu-methode-udpu.bin`
* `gentoo-arm64-mvebu-methode-udpu.img.xz` — XZ compressed raw firmware disk image
* `sysdesc-arm64-mvebu-methode-udpu.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.
* `uboot-arm64-mvebu-methode-udpu.bin`

# Flashing

# Additional resources

The recording below shows the procedure for flashing the Replica.one firmware:

And lastly the recording below shows the entire boot process:



