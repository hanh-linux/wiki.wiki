## Linux From Scratch
> This Wiki page is still updating.
>
> An error occurred with `pacman` 6.0. Use `pacman` 5.2 instead
>
This document is a guide for building a LFS system with `pacman` and `openrc` (can be replaced with `runit` or `s6`) to be an Artix-based system. 
<br>
Based on [Linux From Scratch 10.1](https://linuxfromscratch.org/lfs/view/stable/)
### Requirements
See [LFS requirements](https://linuxfromscratch.org/lfs/view/stable/chapter02/hostreqs.html)
### Filesystem
See [LFS filesystem](https://linuxfromscratch.org/lfs/view/stable/chapter02/chapter02.html), the guide is in 2.4 - 2.7
### Packages and patches
Download sources from `wget-list`
<br> 
- Replaces LFS patches by using them [Artix Linux Gitea](https://gitea.artixlinux.org). Also, some packages won't patch properly so users must manually remove patches from PKGBUILD or install from the server.
### Final preparations
- Limited directories layout: Download `filesytem` package from Artix Linux server and unpack it to `$LFS` instead of creating `bin`,`etc`,`lib`,`sbin`,`usr`,`var`,lib64`. Create `$LFS/tools` directory. 
- Remove `.BUILDINFO`, `.PKGINFO`
### Cross-toolchain
See [Cross-toolchain](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/chapter05.html)
### Cross compiling
See [Cross compiling tools](https://www.linuxfromscratch.org/lfs/view/stable/chapter06/chapter06.html)
- Do not install `m4`. We will install it later
### Install temporary tools
See [`chroot` and install additional tools](https://www.linuxfromscratch.org/lfs/view/stable/chapter07/chapter07.html)
- `filesystem` package included essential directories so you only need to modify essential files.
- Follow LFS guide to install `libstdc++`. Install `gettext`, `bison`, `perl`, `texinfo` to `/tools` instead `/usr`
- For `pacman` 5.2 or older, follow LFS guide install `Python` (required for `glibc`)
- For `pacman` 6.0, see [Advanced:Linux From Scratch:pacman 6.0]()
<br>
Clean up the temporary system and do backup. If your system has `squashfs-tools`, do a backup by:

`````````
mksquashfs $LFS <path to backup file>
`````````
To restore, use:
`````````
rm -rf $LFS
unsquashfs -f -d $LFS <path to backup file>
`````````
Remember to `umount` virtual kernel filesystems (`$LFS/dev/pts`,`$LFS/dev`, `$LFS/proc`. `$LFS/sys` and `$LFS/run` ) before backup or restore. 
### Final system
Don't use anything in [LFS Chapter 8](https://www.linuxfromscratch.org/lfs/view/stable/chapter08/chapter08.html). 
<br>
Enter `chroot` with commands below:
`````````````````
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/bin:/usr/bin:/sbin:/usr/sbin:/tools/bin:/tools/sbin \
    LD_LIBRARY_PATH=/usr/lib:/tools/lib \ 
    /bin/bash --login +h
`````````````````
Install `pacman` and its dependencies 
<br>
##### `libarchive`
```````````````
./configure --prefix=/usr --disable-static --without-xml2
make 
make install
```````````````
##### `zlib`
````````````````
./configure --prefix=/usr
make
make install
````````````````
##### `pkg-config`
`````````
./configure --prefix=/usr            \
            --with-internal-glib       \
            --disable-compile-warnings \
            --disable-host-tool        \
            --disable-shared           \
            --docdir=/tools/share/doc/pkg-config-0.29.2 ## reduce documentation size
make 
make install
`````````
##### `libcap`
`````````
make
make RAISE_SETFCAP=no lib=lib prefix=/usr install
chmod -v 755 /usr/lib/libcap.so
`````````
##### `libtool`, `autoconf`, `automake`
These are `fakeroot` required dependencies to compile. Install to /tools by:
```````````
./configure --prefix=/tools
make
make install
```````````
Install `autoconf` before install `automake`
##### `fakeroot`
Move to `doc/`, copy `faked.1` and `fakeroot.1` to `de/`, `es/`, `fr/`, `nl/`, `pt/`, `sv/`.
<br>
Use patches for `fakeroot` from [Artix Linux Gitea](https://gitea.artixlinux.org/packagesF/fakeroot/src/branch/master/trunk/) then install `fakeroot` by:
`````
./bootstrap
./configure --prefix=/tools                 \
            --libdir=/tools/lib/libfakeroot \
            --with-ipc=sysv
make
make install
`````
##### `openssl`
``````````
./config --prefix=/usr         \
         --openssldir=/etc/ssl \
         --libdir=lib          \
         shared 
make
make install
``````````
##### `pacman` 5.2 or older
```````````
./configure --prefix=/usr   \
            --disable-doc     \ # need asciidoc
            --disable-shared  \
            --sysconfdir=/etc \
            --localstatedir=/var
make
make install
```````````
For `pacman` 6.0, see [Advanced:Linux From Scratch:pacman 6.0]()
##### `zstd`
``````````
make
make prefix=/usr install
``````````
Add a regular user to `/etc/passwd` since `makepkg` is not allowed to run with `root` permission:
````````````````
<username>:x:1000:999:/home/<username>:/bin/bash
````````````````
`/etc/group` must contain `users:x:999:`
<br>
Create `<username>` home directory:
`````````````````
mkdir -pv /home/<username>
chown -Rv <username>:users /home/username/
`````````````````
Rechroot with <username>: 
``````````````
chroot --userspec=1000:999 "$LFS" /usr/bin/env -i \
     HOME=/home/<username>     \
     TERM="$TERM"       \
     PS1='$? \u:\w \$ ' \
     PATH=/bin:/usr/bin:/sbin:/usr/sbin:/tools/bin:/tools/sbin \
     /usr/bin/bash --login +h
``````````````
> It is recommended to split 3 terminal emulator. 
- A `root` account on host to download patches, configuration files and other important files
- A `root` account on `chroot` to install packages via `pacman`
- An unprivileged user to use `makepkg`
>
#### Install `pacman` package with `pacman`
- Download `PKGBUILD`, `makepkg.conf` and `pacman.conf` from [Artix Linux Gitea]()
- From `PKGBUILD`, comment out the `depends`, `makedepends`, `checkdepends` and `groups` line. We won't use package group, also ignore dependencies that are not installed via `pacman`.
- Modify `sources` so it only includes local `pacman` tarball, `makepkg.conf` and `pacman.conf`. 
For `pacman` 6.0, modify `meson` in `build` function like [this](https://github.com/hanhlinux/hanhlinux/wiki/Advanced:Linux-From-Scratch:pacman-6.0)
For `pacman` 5.2, use the `configure` for `pacman` above.

 