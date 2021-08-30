## Introduction

**Delta TN4810M** is a managed network switch featuring a quad-core Cortex-A72 64-bit SoC, 48x 10G SFP+ network ports.

## Building

To build firmware for the TN4810M using Replica.one, first clone the main repository as described in `docs/QUICKSTART.md`.

Next, invoke the build process using `make`:

```
make CTARGET=aarch64-unknown-linux-gnu package_tn4810m
```

Sample (cached) build can be seen here:

[![asciicast](https://asciinema.org/a/XvWrIWNCMKHuiecpJqvj9Kw4W.svg)](https://asciinema.org/a/XvWrIWNCMKHuiecpJqvj9Kw4W)

## Firmware

A successful build will generate the following files in the `output/` directory:

* `gentoo-arm64-delta-tn4810m-onie.img` — ONIE-compatible firmware disk image
* `gentoo-arm64-delta-tn4810m-rootfs.tar.gz` — a snapshot of the root filesystem for debugging purposes
* `sysdesc-arm64-delta-tn4810m.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.

## Flashing

The `gentoo-arm64-delta-tn4810m-onie.img` raw disk image is pre-formatted and can be copied over onto a flash drive for easy installation using the ONIE installer.

## Additional resources

* [ONIE installer User Guide](https://opencomputeproject.github.io/onie/user-guide/index.html)
* [Dent project website](https://dent.dev/)

The recording below shows the procedure for flashing the Replica.one firmware:

[![asciicast](https://asciinema.org/a/KcX1fkNNBCVSvpsH6wziauPp7.svg)](https://asciinema.org/a/KcX1fkNNBCVSvpsH6wziauPp7)

Lastly, the recording below shows the entire boot process:

[![asciicast](https://asciinema.org/a/LT37FipqZGRoUR2ulbSSbJQrh.svg)](https://asciinema.org/a/LT37FipqZGRoUR2ulbSSbJQrh)
