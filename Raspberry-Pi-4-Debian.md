# Introduction

The following additional `make` configuration flags are supported:

| **Variable**       | **Required** | **Value type** | **Default value** | **Description** |
| ---                | ---          | ---            | ---               | ---             |
| `TARGET_DISTRO`| no       | String        | `gentoo`               | Define the target distribution for the firmware. |
| `DEBOOTSTRAP_URL`| no       | String        | `http://deb.debian.org/debian/`               | Define the `<url>` of  the debian source repository. |
| `DEBOOTSTRAP_RELEASE`| no       | String        | `Stable`               | Define the repository used from the debian source. |
| `DEBOOTSTRAP_INCLUDE`| no       | Boolean        | `0`               | Determines whether to use custom packages. Set to `1` to create a custom firmware image. |

> **_Disclaimer:_** This implementation is still experimental, and does not guarantee a working system.

## Building

To build the default debian firmware for the Raspberry Pi 4 using Replica.one, first clone the main repository as described in [`docs/QUICKSTART.md`](https://github.com/sartura/replica/blob/main/docs/QUICKSTART.md).

Prepare your build environment:

```
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

Next, invoke the build process using `make`:

```
make TARGET_DISTRO=debian CTARGET=aarch64-unknown-linux-gnu package_rpi4
```

Sample (cached) build can be seen here:

[![asciicast](https://asciinema.org/a/Ud6KSInaAG86iV60whJD73xJV.svg)](https://asciinema.org/a/Ud6KSInaAG86iV60whJD73xJV)

## Creating custom firmware image

Replica.one can generate a custom debian firmware image according to the users needs based on [`multistrap(1)`](https://manpages.debian.org/stretch/multistrap/multistrap.1.en.html). 

The user chooses which packages will be installed by modifying the `repos/debian/rpi4/conf/multistrap.conf` file.

Modifying the `multistrap` configuration file is done in accordance to the [manual](https://manpages.debian.org/stretch/multistrap/multistrap.1.en.html).

Examples of various configuration files can be found [here](https://browse.dgit.debian.org/multistrap.git/tree/examples).

To generate a custom firmware image invoke the build process with the following:
>  *WARNING: by default `multistrap` does not include systemd. Be sure to include it in the configuration.*

```
make TARGET_DISTRO=debian DEBOOTSTRAP_INCLUDE=1 CTARGET=aarch64-unknown-linux-gnu package_rpi4
```

Sample (cached) custom build can be seen here:

[![asciicast](https://asciinema.org/a/xaEYjtS6j8mZq2LALjewRxAKm.svg)](https://asciinema.org/a/xaEYjtS6j8mZq2LALjewRxAKm)

## Firmware

A successful build will generate the following files in the `output/` directory:

* `debian-arm64-raspberry-rpi4.img.xz` — XZ compressed raw firmware disk image

## Flashing

Please refer to [Raspberry Pi 4](https://github.com/sartura/replica/wiki/Raspberry-Pi-4#flashing).

## Additional resources
* [Multistrap](https://wiki.debian.org/Multistrap)
* [Multistrap man page](https://manpages.debian.org/stretch/multistrap/multistrap.1.en.html)