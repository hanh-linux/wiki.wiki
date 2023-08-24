# Building a Linux distribution by cross-compiling
> This Wiki page will not be written in formal style.

Building a Linux distribution by cross-compiling is considered more convenient and faster than building a Linux distribution in an isolated sandbox (like LFS). This page will give you a brief instruction to cross-compile an independent Linux distribution, with some personal experience from Hanh Linux. 

## Requirements
- Mostly `base-devel` (or similar groups) installed. For some distributions which split packages to smaller one such as `-dev` and `-doc`, install packages with `-dev` and maybe `-static` suffix as well.
- For who want to use LLVM/Clang as cross-compiler, install them to your system. 
- Install additional build dependencies which are required by certain packages
- Knowledge about Linux command-line tools and cross-compilation 

Read more: [Toolchain Technical Notes](https://linuxfromscratch.org/lfs/view/stable/partintro/toolchaintechnotes.html) 
 
## System design 
### Binary-based or source-based

## Components - What to choose?
### Compiler and C library combination
There are three most popular toolchain combinations (at least in Linux): 

#### GCC + glibc
This is the most popular combination in the Linux world.
| Pros | Cons |
|------|------|
| - Fast | - glibc is a bit more bloated than other C libraries |
| - Average weight | - Slower linking process (`ld`)|
| - Secure (fortify compilation and other flags)||
| - Compatible with many projects, especially which rely on a lot of GNU macros||

#### GCC + musl 
The combination for embedded devices 
| Pros | Cons |
|------|------|
| - Lightweight| - Slower than glibc|
| - Use little resources| - Some packages is not compatible with musl|
| - Compatible with most standard packages| - Less security flags (fortify)|

#### LLVM/Clang + musl 
For enthusiasts in proving that Linux is not GNU.
| Pros | Cons |
|------|------|
| - Fast build times | - Produce worse optimized binaries |
| - Support cross-compilation for many architectures | - Too complex build systems |
| - Native support for musl | - Heavy (need a wide range of dependencies) |
| - Compatible with GNU tools| - Cannot compile several GNU packages (`gnuefi`, `grub`) |

### udev and mdev 
The two packages above work as a device nodes generator for system hardware. 

#### udev 
Suitable for systems which aim to support a wide range of devices
Pros: 
- Automatically insert modules which are necessary
- Supported by a wide range of packages. 

Cons: 
- Often comes with `systemd` (though `eudev` does not)
- Bloated
- Some features are not supported by `eudev`

#### mdev
Suitable for systems with fixed hardware. 
Pros: 
- Lightweight, included in `busybox`

Cons: 
- Packages require `udev` will not work (can use `libudev-zero` to support)
- Cannot automatically load modules (can use `archlinux/hwdetect` and `/sbin/hotplug` to support)

### Init systems
#### `systemd`: 
- Multi-functional, contain `udevd`.
- Complex build, bloated, not following traditional UNIX principles.

#### `openrc`: 
- Fast, lightweight.
- No socket activation.

#### `runit`: 
- Fast, lightweight, easy-to-use.
- No cross-compiling support, out-of-date.

#### `s6`: 
- Fast, lightweight, customizable (boot scripts). 
- A bit complex in building (`skalib`) and  setting up. 

#### `sysvinit`:
- Fast, lightweight, traditional.
- Out-of-date, lack of features.

There are still a variety of init systems out there, try it yourself.

### GNU vs. non-GNU software:
- Non-GNU software: better code, lightweight and fast
- GNU software: multi-functional, still required by some packages (`gmake`).

### Xorg and Wayland: 
Xorg: 
- Pros: Supported by most packages, support a wide range of hardware.
- Cons: Require udev, not really secure, bloat source code, too much packages. 

Wayland: 
- Pros: Smaller source code, potential features, secure.
- Cons: Unstable, no NVIDIA support, some packages are not compatible.
