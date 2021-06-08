## Introduction

**Delta TN48M** is a managed network switch featuring a quad-core Cortex-A72 64-bit SoC, 48x 1G RJ45 copper network ports, and 4x 10G SFP network ports.

<img src="https://i.imgur.com/7pTc8kV.jpg" width="700"/>

## Building

To build firmware for the TN48M using Replica.one first clone the main repository:

```
~ $ git clone --recursive https://github.com/replica-one/replica.git
~ $ cd replica
```

Next, invoke the build process using `make`:

```
~/replica $ make DOCKER_BUILDKIT=1 CTARGET=aarch64-unknown-linux-gnu package_tn48m
```

## Firmware

Upon successful build the `output/` directory will contain:

* `gentoo-arm64-delta-tn48m-onie.img` — ONIE-compatible firmware disk image
* `gentoo-arm64-delta-tn48m-rootfs.tar.gz` — a snapshot of the root filesystem for debugging purposes
* `sysdesc-arm64-delta-tn48m.txt` — a description of the system installation, including installed packages, package sizes, list of root filesystem contents, etc.

## Flashing

The `output/gentoo-arm64-delta-tn48m-onie.img` raw disk image is pre-formatted and may be copied over onto a flash drive for easy installation using ONIE installer.

Below you may find a sample recording for flashing the Replica.one firmware:

[![asciicast](https://asciinema.org/a/e23ODLcEI4ogxUbBIIVZfKVqP.svg)](https://asciinema.org/a/e23ODLcEI4ogxUbBIIVZfKVqP)

## Additional resources

1. [ONIE installer User Guide](https://opencomputeproject.github.io/onie/user-guide/index.html)
2. [Dent project website](https://dent.dev/)