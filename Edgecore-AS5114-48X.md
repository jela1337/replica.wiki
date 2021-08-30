## Introduction

**Edgecore AS5114-48X** is a managed network switch featuring a quad-core Cortex-A72 64-bit SoC, 48x 10G SFP+ network ports.

<img src="https://www.edge-core.com/timthumb.php?src=_upload/images/2012231014591.png&h=1920&w=1080&zc=3" width="700"/>

<img src="https://www.edge-core.com/timthumb.php?src=_upload/images/2012231014592.png&h=1920&w=1080&zc=3" width="700"/>

<img src="https://www.edge-core.com/timthumb.php?src=_upload/images/2012231014590.png&h=1920&w=1080&zc=3" width="700"/>

<img src="https://www.edge-core.com/timthumb.php?src=_upload/images/2012231014593.png&h=1920&w=1080&zc=3" width="700"/>

## Building

To build firmware for the AS5114-48X using Replica.one, first clone the main repository as described in `docs/QUICKSTART.md`.

Next, invoke the build process using `make`:

```
make CTARGET=aarch64-unknown-linux-gnu package_as5114-48x
```

Sample (cached) build can be seen here:

[![asciicast](https://asciinema.org/a/b4YcQKX2frOo7OBFj1AuBigyP.svg)](https://asciinema.org/a/b4YcQKX2frOo7OBFj1AuBigyP)

## Firmware

A successful build will generate the following files in the `output/` directory:

* `gentoo-arm64-edgecore-as5114-48x-onie.img` — ONIE-compatible firmware disk image
* `gentoo-arm64-edgecore-as5114-48x-rootfs.tar.gz` — a snapshot of the root filesystem for debugging purposes
* `sysdesc-arm64-edgecore-as5114-48x.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.

## Flashing

The `gentoo-arm64-edgecore-as5114-48x-onie.img` raw disk image is pre-formatted and can be copied over onto a flash drive for easy installation using the ONIE installer.

## Additional resources

* [ONIE installer User Guide](https://opencomputeproject.github.io/onie/user-guide/index.html)
* [Dent project website](https://dent.dev/)

The recording below shows the procedure for flashing the Replica.one firmware:

[![asciicast](https://asciinema.org/a/wzPNPaEYvCnJ7E1sHBoK7r9aH.svg)](https://asciinema.org/a/wzPNPaEYvCnJ7E1sHBoK7r9aH)

Lastly, the recording below shows the entire boot process:

[![asciicast](https://asciinema.org/a/ujLwfKgvWi9Sqb1pFMzPXx8zT.svg)](https://asciinema.org/a/ujLwfKgvWi9Sqb1pFMzPXx8zT)
