Raspberry Pi 4
==============

## Introduction

**Raspberry Pi 4** is a small single-board computer featuring a 1.5 GHz 64-bit quad core ARM Cortex-A72 processor, on-board 802.11ac Wi-Fi, Bluetooth 5, gigabit Ethernet, four USB ports, and two micro HDMI (HDMI Type D) ports for up to 4K resolution.

<img src="https://i.imgur.com/WE65XYU.png" width="400"/>

## Building

To build firmware for the Raspberry Pi 4 using Replica.one first clone the main repository:

```
~ $ git clone --recursive https://github.com/replica-one/replica.git
~ $ cd replica
```

Next, invoke the build process using `make`:

```
~/replica $ make DOCKER_BUILDKIT=1 CTARGET=aarch64-unknown-linux-gnu package_rpi4
```

## Firmware

Upon successful build the `output/` directory will contain:

`gentoo-arm64-raspberry-rpi4.img.xz` — XZ compressed raw firmware disk image

## Flashing

The `output/gentoo-arm64-raspberry-rpi4.img.xz` image contains a pre-formatted raw disk image that may be flashed directly onto an microSD card:

**WARNING: possible data loss! Make sure you write to the correct disk device.**

```
~/replica $ xz -T0 --stdout ./output/gentoo-arm64-raspberry-rpi4.img.xz | dd of=/dev/sd<X> bs=4M
0+4809 records in
0+4809 records out
312468156 bytes (312 MB, 298 MiB) copied, 26.7969 s, 11.7 MB/s
```

where `<X>` corresponds to a block device on the host.

Below you may find a sample recording for preparing the microSD card:

[![asciicast](https://asciinema.org/a/e23ODLcEI4ogxUbBIIVZfKVqP.svg)](https://asciinema.org/a/e23ODLcEI4ogxUbBIIVZfKVqP)

## Additional resources

1. [Gentoo Wiki article](https://wiki.gentoo.org/wiki/Raspberry_Pi4_64_Bit_Install)
2. [Arch Linux page](https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-4) 

