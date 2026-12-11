# Graphical Environment (X11 & IceWM)

> *"Keep it small. Understand everything. Break nothing."*

**WTUX v0.3.0** ships a lightweight, low-overhead graphical stack built on **TinyX (`Xfbdev`)**, **`xinit`**, and **IceWM**—giving you a responsive desktop session without pulling in `systemd`, `elogind`, `D-Bus`, or heavy 3D compositors.

---

## 1. Installed Graphical Packages

The graphical environment consists of minimal packages located under `x11-base` and `x11-wm`:

* **`x11-base/x11-libs`** — Core X11 client libraries (`libX11`, `libXext`, `libXpm`, `libxcb`, `libXau`, `libXdmcp`).
* **`x11-base/xorg-server`** — Lightweight framebuffer X server (`Xfbdev` linked as `/usr/bin/X`).
* **`x11-base/xinit`** — Session launcher script (`/usr/bin/startx`) tailored for `Xfbdev`.
* **`x11-wm/icewm`** — Fast, low-RAM stacking window manager (`icewm-session`, `icewm`, `icewmbg`).

---

## 2. Launching IceWM

Once logged in as `root` on the LiveCD or an installed system, start the graphical session with:

```sh
startx
```

By default, `/root/.xinitrc` launches `icewm-session`:

```sh
#!/bin/sh
exec icewm-session
```

---

## 3. Framebuffer & GPU Configuration

Because `Xfbdev` renders directly to the Linux kernel framebuffer (`/dev/fb0`), a working framebuffer device is required before running `startx`.

### Checking Framebuffer Availability
Verify that `/dev/fb0` exists on your system:

```sh
ls -l /dev/fb0
```

### Boot Parameters for Older Hardware & VMs
* **Physical Hardware (BIOS / Legacy GPUs):** If `/dev/fb0` is missing or the screen stays black when starting X, press `e` at the GRUB menu and append `vga=791` (1024x768 16-bit) or `vga=788` (800x600 16-bit) or `nomodeset` to the kernel line before pressing `Ctrl+X`.
* **QEMU / KVM:** Launch with standard VGA enabled (`-vga std`) instead of `-nographic`.
* **VirtualBox:** Under **Settings > Display**, set the Graphics Controller to **`VBoxVGA`** or **`VBoxSVGA`** so `/dev/fb0` is exposed to the guest kernel.

---

## 4. Troubleshooting X11 Logs & Fonts

* **X Server Log:** If `startx` exits back to the terminal, inspect the startup log at:
  ```sh
  cat /var/log/xorg.startx.log
  ```
* **Default `fixed` Font Path:** `Xfbdev` looks for bitmap fonts under `/usr/local/lib/X11/fonts`, which WTUX symlinks to `/usr/share/fonts/X11` (`misc` bitmap fonts) so the `fixed` and `cursor` fonts load cleanly without duplicating files.

---

## 5. Switching to Other X11 Window Managers

Because WTUX provides a standard X11 base, you can compile and run other lightweight X11 window managers (such as `dwm`, `openbox`, or `fluxbox`) via `kiss` and switch sessions by editing `/root/.xinitrc`:

```sh
#!/bin/sh
# Replace icewm-session with your preferred window manager
exec openbox-session
```
