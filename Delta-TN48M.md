## Introduction

**Delta TN48M** is a managed network switch featuring a quad-core Cortex-A72 64-bit SoC, 48x 1G RJ45 copper network ports, and 4x 10G SFP network ports.

<img src="https://i.imgur.com/WicAli2.png" width="700"/>

<img src="https://i.imgur.com/FAx9wlb.png" width="700"/>

<img src="https://i.imgur.com/p9upHxE.png" width="700"/>

## Building

To build firmware for the TN48M using Replica.one, first clone the main repository as described in `docs/QUICKSTART.md`.

Next, invoke the build process using `make`:

```
make CTARGET=aarch64-unknown-linux-gnu package_tn48m
```

Sample (cached) build can be seen here:

[![asciicast](https://asciinema.org/a/jBdvJK64DDR8e98W7K4TxgC3e.svg)](https://asciinema.org/a/jBdvJK64DDR8e98W7K4TxgC3e)

## Firmware

A successful build will generate the following files in the `output/` directory:

* `gentoo-arm64-delta-tn48m-onie.img` — ONIE-compatible firmware disk image
* `gentoo-arm64-delta-tn48m-rootfs.tar.gz` — a snapshot of the root filesystem for debugging purposes
* `sysdesc-arm64-delta-tn48m.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.

## Flashing

The `output/gentoo-arm64-delta-tn48m-onie.img` raw disk image is pre-formatted and can be copied over onto a flash drive for easy installation using the ONIE installer.

## Additional resources

* [ONIE installer User Guide](https://opencomputeproject.github.io/onie/user-guide/index.html)
* [Dent project website](https://dent.dev/)

The recording below shows the procedure for flashing the Replica.one firmware:

[![asciicast](https://asciinema.org/a/QYRoVBujaBYhKd5ThBPAURPyA.svg)](https://asciinema.org/a/QYRoVBujaBYhKd5ThBPAURPyA)

Lastly, the recording below shows the entire boot process:

[![asciicast](https://asciinema.org/a/SYPhSVO5aCI9cpIwhDWOicxf4.svg)](https://asciinema.org/a/SYPhSVO5aCI9cpIwhDWOicxf4)
