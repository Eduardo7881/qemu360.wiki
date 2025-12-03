# QEMU360 – How to Compile

## Overview
This page explains how to build QEMU360 from source on Linux and Windows.  
QEMU360 follows the standard QEMU build process, with additional Xbox 360-specific components.

---

# 0. Requirements
## OS: Linux (or a Distro) or Windows 10+
## Utility (if on Windows): MSYS2
## Memory: 2GB+ (recommended: 5GB+)
## Disc Space: 4GB+ (recommended: 30GB+)
## Nand Dump from a Xbox 360 (Trinity Model)

---

# 1. System Requirements

## Linux (recommended)
Install the required packages:

```bash
sudo apt update
sudo apt install git build-essential ninja-build python3 python3-pip \
pkg-config libglib2.0-dev libpixman-1-dev libcapstone-dev flex bison \
zlib1g-dev libpulse-dev libsdl2-dev
```

## Windows (MSYS2)
Install MSYS2, then run:

```bash
pacman -Syu
pacman -S git mingw-w64-x86_64-toolchain ninja python3 \
mingw-w64-x86_64-glib2 mingw-w64-x86_64-pixman \
mingw-w64-x86_64-capstone flex bison
```

---

# 2. Cloning the Repository

```bash
git clone https://github.com/Eduardo7881/qemu360.git
cd qemu360
```

---

# 3. Configuring the Build

Create a build directory:

```bash
mkdir build
cd build
```

Standard configuration (if not available, remove --enable-xbox360, but surely removing won't destroy the build):

```bash
../configure --target-list=ppc-softmmu --enable-slirp --enable-xbox360
```

Debug configuration:

```bash
../configure --target-list=ppc-softmmu --enable-debug --disable-strip --enable-xbox360
```

---

# 4. Compiling

Linux & Windows (MSYS2):

```bash
make -j$(nproc)
```

---

# 5. Output Files

After compilation, the emulator binary will be located in:

```
build/ppc-softmmu/qemu-system-ppc
```

or on Windows:

```
build/ppc-softmmu/qemu-system-ppc.exe
```

---

# 6. Running QEMU360

Basic example:

```bash
./qemu-system-ppc -machine xbox360 -cpu xenon \
-drive file=hdd.img,format=raw \
-bios <YOUR_NAND_DUMP>.bin
```

Loading an ISO:

```bash
./qemu-system-ppc -machine xbox360 -cpu xenon \
-drive file=game.iso,media=cdrom
```

Note: Bootloaders (1BL, 2BL, etc.) and system firmware are not distributed with this project.

---
