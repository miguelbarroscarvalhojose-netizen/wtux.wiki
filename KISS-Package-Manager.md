# KISS Package Manager in WTUX

> *"Keep it small. Understand everything. Break nothing."*

**WTUX** uses the **KISS** (*Keep It Simple, Stupid*) package manager—a minimalist, POSIX `sh`-compatible source-based package manager with zero complex abstractions. Every package is built transparently from simple shell scripts and plain-text metadata.

---

## 1. Multi-Category Repository Layout

Unlike flat KISS repositories, WTUX organizes recipes into clean categories inspired by Gentoo and traditional source distributions:

```text
packages/
├── sys-apps/     # Core system utilities (busybox, kiss, htop, nano, tree)
├── sys-kernel/   # Linux kernel configuration and build recipes
├── app-misc/     # Miscellaneous tools (cmatrix, fastfetch)
├── net-misc/     # Networking & remote access (dropbear)
├── x11-base/     # Minimal X11 display server & libraries (xorg-server, x11-libs, xinit)
└── x11-wm/       # Window managers (icewm)
```

---

## 2. Anatomy of a Package Recipe

Every package directory inside a category contains up to five transparent files:

```text
packages/<category>/<package-name>/
├── build       # Executable POSIX shell script (#!/bin/sh -e) that compiles & installs to "\$1"
├── sources     # Remote URLs or local relative paths for source tarballs and patches
├── version     # Upstream version and release revision (e.g. 3.6.0 1)
├── checksums   # SHA-256 hashes corresponding to each entry in sources
└── depends     # Optional list of runtime/build dependencies (one per line)
```

### Example `build` Script
The `build` script receives the target staging directory as `$1` (`DESTDIR="$1"`):

```sh
#!/bin/sh -e

./configure --prefix=/usr
make
make DESTDIR="\$1" install
```

---

## 3. Essential `kiss` Commands

Manage packages inside the LiveCD, `chroot`, or an installed WTUX system:

| Command | Description |
| :--- | :--- |
| `kiss l` | List all currently installed packages and versions |
| `kiss s "*"` | Search and list all available recipes across `KISS_PATH` |
| `kiss s <name>` | Search for a specific package recipe |
| `kiss b <name>` | Download, verify checksums, and compile a package into a tarball |
| `kiss i <name>` | Install a compiled package tarball into the root filesystem |
| `kiss r <name>` | Remove an installed package cleanly |
| `kiss c <name>` | Verify SHA-256 checksums for a recipe |

---

## 4. Environment Variables & Hardware Tuning

Shaping WTUX ("molten metal") to your specific CPU and directory layout is controlled through standard environment variables:

```sh
# Repository search paths (colon-separated)
export KISS_PATH="/var/db/kiss/repo/sys-apps:/var/db/kiss/repo/sys-kernel:/var/db/kiss/repo/app-misc:/var/db/kiss/repo/net-misc:/var/db/kiss/repo/x11-base:/var/db/kiss/repo/x11-wm"

# Target root directory (defaults to /; set to /mnt/wtux when installing from LiveCD)
export KISS_ROOT="/"

# Hardware-specific compiler optimizations (Gentoo-style tuning)
export CFLAGS="-O2 -march=native -pipe"
export CXXFLAGS="\$CFLAGS"
export MAKEFLAGS="-j\$(nproc)"
```

> **DFSU Note:** Avoid setting aggressive flags such as `-O3` or `-ffast-math` globally unless you understand their impact on low-level system binaries.

---

## 5. Creating a Custom Package

To add a new tool to WTUX:

1. Create a directory under the appropriate category (e.g., `packages/app-misc/mytool`).
2. Add `version`, `sources`, `checksums`, and an executable `build` script (`chmod 755 build`).
3. Test the build and installation:
   ```sh
   kiss b mytool
   kiss i mytool
   ```
