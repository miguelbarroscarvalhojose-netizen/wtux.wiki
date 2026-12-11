# WTUX Installation Guide (v0.3.0)

> *"Keep it small. Understand everything. Break nothing."*

This manual covers the official Gentoo-style manual installation of **WTUX v0.3.0** onto a physical drive or virtual machine. WTUX never partitions or formats drives automatically—every step remains under your explicit control.

---

## 1. Booting the LiveCD
1. Write `wtux-x86_64.iso` to a USB flash drive or attach it to a QEMU/VirtualBox VM:
   ```sh
   dd if=wtux-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```
2. Boot the media (BIOS Legacy or UEFI) and log in as `root` (automatic login in RAM, no password required).

> **Display / Framebuffer Tip:** On older GPUs, if the graphical framebuffer does not initialize cleanly, press `e` in the GRUB menu and append `vga=791` or `nomodeset` to the kernel line before pressing `Ctrl+X`.

---

## 2. Identifying & Partitioning Disks
Inspect available storage devices (`SATA`, `NVMe`, `USB`, or virtual disks):

```sh
fdisk -l
```

Partition your target drive manually (for example, `/dev/sda` or `/dev/nvme0n1`):

```sh
fdisk /dev/sda
```
*(Create a Linux partition of type `83`, toggle the bootable flag with `a`, and write changes with `w`.)*

Format the root partition (`EXT4`, `FAT32`, or `Btrfs` are supported by the kernel):

```sh
mkfs.ext4 /dev/sda1
```

---

## 3. Mounting `/mnt/wtux` & Configuring Network
Create the official mount point `/mnt/wtux` and mount your formatted root partition:

```sh
mkdir -p /mnt/wtux
mount /dev/sda1 /mnt/wtux
```

Bring up your Ethernet interface and obtain an IP address via DHCP (`BusyBox udhcpc`):

```sh
ip link set eth0 up
udhcpc -i eth0
```

---

## 4. Downloading & Extracting `wtux-stage3.tar.xz`
Download the official `x86_64` Stage3 tarball from the GitHub Release directly into `/mnt/wtux`, verify its SHA-256 checksum, and extract it:

```sh
cd /mnt/wtux
wget --no-check-certificate https://github.com

sha256sum wtux-stage3.tar.xz
# Expected: 81fc72b781eb52fef71131dbc6b9c4aefafd124f7c1ddb90a93d253d3b0c58de

tar xpf wtux-stage3.tar.xz -C /mnt/wtux
rm -f wtux-stage3.tar.xz
```

---

## 5. Preparing Pseudo-Filesystems & Entering `chroot`
Mount `/proc`, `/sys`, and `/dev` into `/mnt/wtux`, copy DNS settings, and chroot into the new system using `ash`:

```sh
mount -t proc /proc /mnt/wtux/proc
mount --rbind /sys /mnt/wtux/sys
mount --rbind /dev /mnt/wtux/dev
cp -L /etc/resolv.conf /mnt/wtux/etc/resolv.conf 2>/dev/null || true

chroot /mnt/wtux /bin/sh -l
```

---

## 6. Configuring Hostname, Fstab & Users
Set your system hostname:

```sh
echo "wtux" > /etc/hostname
```

Create `/etc/fstab` matching your partition layout:

```sh
cat << 'EOF' > /etc/fstab
/dev/sda1   /       ext4    defaults        0 1
proc        /proc   proc    nosuid,noexec   0 0
sysfs       /sys    sysfs   nosuid,noexec   0 0
devtmpfs    /dev    devtmpfs mode=0755      0 0
EOF
```

Set a password for `root` (and optionally create a regular user account):

```sh
passwd
```

---

## 7. Shaping the System with KISS
Inside the chroot, inspect installed packages and build or customize recipes using **KISS**:

```sh
kiss l          # List installed packages
kiss s "*"      # Search available multi-category recipes
kiss b <pkg>    # Compile a package from source
kiss i <pkg>    # Install a compiled package
```

---

## 8. Kernel, Bootloader & First Reboot
WTUX leaves the bootloader choice (GRUB, Syslinux/Extlinux, or Limine) entirely up to you. Point your chosen bootloader to:
* **Kernel image:** `/boot/wtux-bzImage`
* **Initramfs:** `/boot/wtux-initramfs.cpio.gz`
* **Kernel parameters:** `root=/dev/sda1 rw quiet`

Exit the chroot, unmount `/mnt/wtux`, and reboot into your standalone WTUX system:

```sh
exit
umount -R /mnt/wtux
reboot
```

Once logged in on your installed system, start the **IceWM** graphical session with:

```sh
startx
```
