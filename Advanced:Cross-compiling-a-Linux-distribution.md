# Building a Linux distribution by cross-compiling
> This Wiki page will not be written in formal style.

Building a Linux distribution by cross-compiling is considered more convenient and faster than building a Linux distribution in an isolated sandbox (like LFS). This page will give you a brief instruction to cross-compile an independent Linux distribution, with some personal experience from Hanh Linux. 

## ***PREPARATION***
## Requirements
- Mostly `base-devel` (or similar groups) installed. For some distributions which split packages to smaller one such as `-dev` and `-doc`, install packages with `-dev` and maybe `-static` suffix as well.
- For who want to use LLVM/Clang as cross-compiler, install them to your system. 
- Install additional build dependencies which are required by certain packages
- Knowledge about Linux command-line tools and cross-compilation 

Read more: [Toolchain Technical Notes](https://linuxfromscratch.org/lfs/view/stable/partintro/toolchaintechnotes.html) 
 
## System design 
### Binary-based or source-based
Binary-based systems use pre-compiled packages which are archived into tarballs.
- Pros: Faster for users to install and upgrade system, ensure package compatible with custom settings.
- Cons: Need storage, not customizable, partial upgrade (rolling release model).

Source-based systems download scripts from repositories and build packages in local system.
- Pros: Customizable (optimizations, install prefix), package link to system libraries after build (no partial upgrade), experience.
- Cons: Advanced, use storage, time-consuming, errors in building. 

### Rolling release or LTS
Rolling release: 
- Pros: Cutting-edge software, packages always up-to-date.
- Cons: Unstable, partial upgrade (binary-based systems), time-consuming.

LTS: 
- Pros: Stable, less effort to update, consistency.
- Cons: May not get the latest patches.

### Traditional packages or hermetic packages: 
Traditional packages are installed to a prefix (`/usr` or `/usr/local`). There is no separation between components in different packages.
- Pros: Flexible (libraries and binaries are easy to find), default design of traditional POSIX systems (projects rely on this structure).
- Cons: Too many components in a system directory, hard to get rid of all components when remove a packages.

Hermetic packages are installed to prefix with packages name and version (`/pkgs/name-ver`). Packages are separated into directories.
- Pros: Easy to manage, less partial upgrade (packages are built with specified libraries version).
- Cons: Hard to build packages (different library paths must be added), not working with plugins, less flexible (binary path, `LD_LIBRARY_PATH`)
#### `rw` packages and `ro` packages: 
`rw` packages:
- Pros: Suitable for read-write system with traditional package managers, customizable. 
- Cons: Slow (have to extract components), vulnerable to threats.

`ro` packages: 
- Pros: Suitable for hermetic package managers (mount package files as block devices to mount point as package prefix directories), fast, less vulnerable to threats
- Cons: Less customizable, overuse system virtual devices, hard to manage (FUSE exchange).

Read more: [Distri hermetic packages](https://michael.stapelberg.ch/posts/2020-05-09-distri-hermetic-packages/)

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
- Complex build, bloated, not following traditional UNIX principles, `glibc`-oriented(?).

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

## ***PROCESS***
## Set up toolchain 
### The process
1. Build the cross compiler, cross binary tools and necessary libraries for target triple.
2. Build the libc using installed cross tools above.
3. Build additional libraries that are necessary for building other packages in the future.

### Automatic way
There are a wide range of packages/toolchain scripts out there. To know if which of them is suitable, ensure that: 
- The selected package/toolchain script targets the expected architecture.
The package/toolchain script target triple must be: \<ARCH\>(-\<DEVICE\>)-linux-\<LIBC/...\>. If it is different, it means that the package/toolchain script is for designed for other platforms. 
- The selected package/toolchain script installed necessary components in target system root.
With GCC, `musl`/`glibc` must be installed in `sysroot` folder. With LLVM/Clang, `musl`,`libunwind`, `compiler-rt`, `libc++` must be installed in system root.

> Some suggestions:
>
> For GCC + glibc toolchain, take a reference at [apritzel/cross](https://github.com/apritzel/cross)
>
> For GCC + musl , use [firasuke/mussel](https://github.com/firasuke/mussel)
>
> For LLVM/Clang + musl, take a reference at [hanh-linux/stuff/clang-toolchain](https://github.com/hanh-linux/stuff/tree/main/clang-toolchain)
>
> There are still other packages/scripts to find out, try them yourself. Remember to change the target triple to suit your need.

## Set necessary variables for compilation:
Add to your shell `rc` file with modification: 
```
SYSROOT=       # path to target system root

CHOST=         # target triple
CBUILD=        # current system triple (get via gcc/clang -dumpmachine)

CC=            # C compiler
CXX=           # C++ compiler
AS=            # Assembly compiler
AR=            # archive tool
RANLIB=        # ranlib tool
LD=            # linker
NM=            # nm tool
STRIP=         # strip tool
OBJCOPY=       # objcopy tool
OBJDUMP=       # objdump tool
READELF=       # readelf tool
SIZE=          # size tool

HOSTCC=        # path to current system C compiler
HOSTCXX=       # path to current system C++ compiler
HOSTLD=        # path to current system linker

CFLAGS=        # Necessary C compiler flags
CXXFLAGS=      # Necessary C++ compiler flags
LDFLAGS=       # Necessary linker flags

export CC CXX AR RANLIB LD NM STRIP OBJCOPY OBJDUMP READELF SIZE HOSTCC HOSTCXX HOSTLD CFLAGS CXXFLAGS CHOST CARCH LDFLAGS
```

- `CFLAGS`, `CXXFLAGS`: should contain `--sysroot=$SYSROOT`, `-I<path>` (though some packages will use `CPPFLAGS`), optimization flags and other necessary flags.
- `LDFLAGS`: should contain `-l<libname>`, `-L<library directory>`, `-Wl,rpath-link,<path>` and other necessary flags.

> Some packages requires those variables to be specified in the build command (as an arguments) manually.
> If you do not know anything about optimization, just set `-O2 -pipe -march=<arch>` in CFLAGS and CXXFLAGS. Optimization flags need to be used carefully or compilation will fail.

## Packages compilation
Most packages will follow the recipe above (modifications needed for other build system):
```
./configure \
      --prefix=/usr  \
      --host=$CHOST \
      --build=$CBUILD \
      <additional arguments>
make
make DESTDIR=$sysroot install
``` 

If you do not know some stuff in building a package (what features to remove, patches, etc.), take a look at other Linux distros build recipes depends on your C library and compiler combination (CPU architecture also). 
> I used [archlinux/svntogit-packages](https://github.com/archlinux/svntogit-packages), [Alpine Linux repo](https://git.alpinelinux.org/), [glaucuslinux/cerata](https://github.com/glaucuslinux/cerata), [iglunix/iglunix](https://github.com/iglunix/iglunix) and [ataraxialinux/ataraxia](https://github.com/ataraxialinux/ataraxia) for package reference. You can use Hanh Linux packages repo also as reference. 

> Some packages may complain about undefined reference in its dependencies. Recompile them with `-fPIC`.

## Final process
- You can `chroot` to the built system root if possible. 
- Set timezone at `/etc/localtime`
- Set `root` password or auto-login. 
- Generate an initramfs if using kernel with wide range of modules.
- Setup for ISO: [hanh-linux/stuff/iso-tools](https://github.com/hanh-linux/stuff/tree/main/iso-tools), [hanh-linux/gen-initramfs](https://github.com/hanh-linux/gen-initramfs) (download the hooks-initramfs tarball file, take a look at all `iso` hook), [Explanation of how initramfs mounts the ISO](https://github.com/hanh-linux/gen-initramfs/wiki/Explanation-of-how-initramfs-mounts-the-ISO.)

