## Hanh Linux
> *This Wiki isn't really a Wiki page*
>
A Linux distribution based on Artix by using LFS/BLFS guide to build. Hanh Linux supports x86_64 architecture, with rolling-release model and have a guided installer for users.
### Purpose
- Simplicity: Hanh Linux tries to make it simple without removing a lot of base and network-related packages.
- Low-powered devices: Based on Artix (also based on Arch), the system speed is much faster than other popular distribtions. Moreover, Hanh Linux uses x64 `gcc-libs` and `glibc` instead of multilib, `openrc` instead of `systemd` to make it usable on low-powered devices.
- systemd-free: `systemd` comes as a modern init daemon for Unix-like, but it controls everything than a regular one. Hanh Linux uses `openrc`, a init does its regular job with more powerful features. 
### Pros and cons
#### PROS
- Lightweight, fast, simple: Hanh Linux focuses on system speed and filesystem size instead of trying to give everything a regular users want, only install base packages, network manager and a text editor.
- systemd-free: For users fight againist `systemd`
- `pacman`: Fast, lightweight and supports rolling release. Suitable for trying the newest packages without compiling.
- Customizable: It is possible for users to build their own system by using Hanh Linux witout removing many installed packages.
#### CONS
- Rolling release: Although `pacman` is easy to install newest packages, it may possibly cause an unbootable system if something goes wrong.
- LFS-style core libraries: `glibc`, `gcc-libs` and `gcc` only support x64 architecture and C/C++ languages so `lib32-*` packages won't work on Hanh Linux. See [Basic:Core libraries](https://github.com/hanhlinux/hanhlinux/wiki/Basic:Core-libraries)<sup>untested</sup> for more details.
- Maintain: Slow updates, lack of mirrors and other problems may happen with Hanh Linux.
### See also
- [LFS target architecture](https://linuxfromscratch.org/lfs/view/stable/prologue/architecture.html): Non-multilib core libraries and components
- [systemd reception](https://en.wikipedia.org/wiki/Systemd#Reception): systemd and Unix users
- [OpenRC on Hanh Wiki](https://github.com/hanhlinux/hanhlinux/wiki/Basic:OpenRC): Guide to use OpenRC
