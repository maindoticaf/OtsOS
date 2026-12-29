# OtsOS

Lightweight Linux distro based on Alpine Linux (musl)
For old PCs.

- ISO about 300 MB
- Needs 512 MB RAM (1 GB+ for IsraelGram)
- Kernel linux-lts, OpenRC, busybox, musl
- Desktop: Xorg + JWM + xterm

## System config

One file describes the system:

    /etc/ots/system.conf

Edit it and run:

    ots apply

This makes the system match the file.

Commands:

    ots apply [--dry-run]   apply the config
    ots status              show state and check the config
    ots diff                show changes since the last apply
    ots edit                edit the config
    ots info                show system info
    ots get israelgram      download and install IsraelGram
    ots install ...         install to disk

## Build

    ./build.sh all

Needs `curl`, `xorriso`, `grub`, `mtools` and `unshare`.

## Live system

Login: `root`
Password: `ots`

## Live persistence

Make an ext4 partition with label `OTSPERSIST`.
The live system will keep changes after reboot.

## Install

1. Write the ISO to a USB drive:
```
  dd if=OtsOS-0.2-x86_64.iso of=/dev/sdX bs=4M status=progress
```
2. Boot from the USB drive
3. Login as root
4. Run `ots-installer`

If you need Wi-Fi or video firmware use:

    apk add linux-firmware

## IsraelGram

```
ots get israelgram
```

Downloads a Linux x86_64 build from the URL in `/etc/ots/apps.conf`.
Needs a musl-compatible Qt build and 1 GB+ RAM.

## License

OtsOS code is MIT, See `LICENSE`

Alpine packages keep their own licenses, See `THIRD_PARTY.md`
