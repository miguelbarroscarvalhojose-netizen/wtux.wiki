# Package Management on wtux (`pkgutils`)

**wtux** uses a simple, straightforward, and transparent package management system based on **pkgutils** (`pkgadd`, `pkgrm`, `pkginfo`, and `pkgmk`). Following the system's minimalist philosophy, the package manager hides nothing and makes no automatic decisions without the operator's consent.

Each package is a compressed archive (typically `.pkg.tar.xz` or `.pkg.tar.gz`) containing pre-compiled binaries structured exactly as they will be extracted into the root directory (`/`).

---

## Command Overview

| Command | Primary Function |
| :--- | :--- |
| `pkgadd` | Installs or upgrades a package on the system. |
| `pkgrm` | Removes a previously installed package. |
| `pkginfo` | Queries the installed packages database and file ownership. |
| `pkgmk` | Compiles and builds packages from a `Pkgfile` recipe. |

---

## 1. Installing and Upgrading Packages (`pkgadd`)

The `pkgadd` command extracts the contents of a package archive onto the filesystem and registers it in the local database (`/var/lib/pkg/db`).

### Install a new package
To install software that is not yet present on the system, pass the full filename of the package archive:

```bash
pkgadd nano#7.2-1.pkg.tar.xz
```

### Upgrade an existing package
If an older version of the package is already installed, use the `-u` (*upgrade*) flag. `pkgadd` will replace outdated files and remove any files that no longer belong to the new release:

```bash
pkgadd -u firefox#128.0-1.pkg.tar.xz
```

### Force installation on file conflicts
For safety, `pkgadd` aborts installation if it detects that a file in the package already exists on the system and belongs to another program. To overwrite conflicting files, combine the `-f` (*force*) flag:

```bash
pkgadd -f package#version.pkg.tar.xz
```

> **Note on dependencies:** `pkgadd` does not automatically resolve or download dependencies. If a program requires external libraries (such as `ncurses` for `nano` or `xorg-server` for `jwm`), they must be installed manually before the main package.

---

## 2. Removing Packages (`pkgrm`)

To uninstall a package and delete all of its files from the system, run `pkgrm` followed only by the **package name** (without the version number or file extension):

```bash
pkgrm nano
```

The command checks the package record, deletes the listed files, and cleans up the corresponding entry in the database. User-modified configuration files in `/etc` are generally preserved or handled according to system rules.

---

## 3. Querying Package Information (`pkginfo`)

The `pkginfo` utility lets you audit everything installed on your **wtux** system.

* **List all installed packages and their versions:**
```bash
pkginfo -i
```

* **List all files belonging to a specific installed package:**
```bash
pkginfo -l jwm
```

* **Find out which package owns a specific file on the system:**
```bash
pkginfo -o /usr/bin/nano
```

* **Inspect the contents of a `.pkg.tar.xz` archive before installing:**
```bash
pkginfo -l package#version.pkg.tar.xz
```

---

## 4. Building Packages (`pkgmk`)

When you need to compile software from source code and bundle it into an installable package for `pkgadd`, use `pkgmk`.

1. Navigate to the directory containing the build recipe (`Pkgfile`) and footprint file (`.footprint`).
2. Run the build command:
```bash
pkgmk -d
```
*(The `-d` flag instructs `pkgmk` to automatically download the source tarball if it is not already present in the directory).*
3. Once compilation succeeds, a `<name>#<version>.pkg.tar.xz` archive is created in the directory, ready to be installed with `pkgadd`.

---

## Best Practices on wtux

* **Keep a local package cache:** Store downloaded or compiled `.pkg.tar.xz` archives in a dedicated directory (such as `/var/cache/pkg`) to make reinstalls or offline recovery easier without recompiling.
* **Read missing library errors:** If a newly installed program fails to launch with an `error while loading shared libraries` message, run `ldd /usr/bin/program` to pinpoint the exact library package you need to install next.
