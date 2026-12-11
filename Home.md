# Welcome to the WTUX Wiki

> *"WTUX arrives like molten metal, and your computer is the mold."*  
> **DFSU:** *"Don't mess with things you don't understand. Don't fuck shit up."*

**WTUX** is an independent, minimalist `x86_64` Linux distribution inspired by **Gentoo** and **KISS**. Designed for manual installation and complete user control, WTUX avoids `systemd` and unnecessary background services, delivering a lean base meant to be compiled, tuned, and shaped to fit your exact hardware.

---

## Handbook & Documentation Index

* **[[Installation-Guide]]** — Official Gentoo-style manual installation handbook: booting the LiveCD, partitioning disks, mounting `/mnt/wtux`, downloading `wtux-stage3.tar.xz`, entering `chroot`, and configuring the bootloader.
* **[[KISS-Package-Manager]]** — How to search, build from source, install, and maintain multi-category recipes (`sys-apps`, `sys-kernel`, `app-misc`, `net-misc`, `x11-base`, `x11-wm`).
* **[[Graphical-Environment-IceWM]]** — Configuring the minimal X11 server (`Xfbdev` / `xorg-server`), framebuffer boot parameters (`vga=791` / `nomodeset`), and starting **IceWM** via `startx`.

---

## Architecture & Specifications (v0.3.0)

* **Target Architecture:** `x86_64`
* **Linux Kernel:** `6.12.121` (monolithic built-in drivers for SATA, NVMe, USB, Ethernet, EXT4, FAT32, Btrfs, and tmpfs; ASLR and stack protections enabled)
* **Userland & Init:** `BusyBox 1.36.1` (`ash` default shell, `BusyBox init` via `/etc/inittab` and `/etc/init.d/`) + `glibc` runtime
* **Networking:** `udhcpc` (DHCP), manual IP configuration, `Dropbear` SSH, and optional `wpa_supplicant`
* **Package Manager:** KISS (multi-category source-based recipes)
* **Graphical Session:** TinyX (`Xfbdev`) + `IceWM` (`startx`)

