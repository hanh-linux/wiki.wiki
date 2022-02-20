## Hanh Linux
An independent x86_64 Linux distribution built from scratch by using [mussel](https://github.com/firasuke/mussel).
### Goals
- Fast, lightweight: Small amount of pre-installed packages, small system size even without stripping. We also apply `-O3` optimization to all packages by default. 
- Simple: Simple packages can do base tasks will be supported, even if they are GNU or not. The packages are written by us should be shell scripts or C/C++. 
- Flexible: Build packages by your own, your flavor or build with pre-installed profile.
- `systemd`-less: Hanh Linux uses OpenRC as the init system.
- POSIX compatible: We want our projects can be easily portable to other operating systems. 
### History
- 07/2021: Hanh Linux 1.0 release.

Hanh Linux was an Artix-based GNU/Linux distribution. It is built by using an isolated sandbox (LFS guide) which was slow and really complicated. Also, our repositories had low storage (using GitHub) and we couldn't keep the binaries up-to-date so we left Artix. 
- 11/2021: Hanh Linux 1.3 testing release

This is a important release since everything inside the system structure is changed. 
- 2/2021: Hanh Linux 2.0 testing release

This is a important release since we decided to re-implement our projects to be POSIX compatible and moved to LLVM/Clang toolchain.
### See also
- [LFS target architecture](https://linuxfromscratch.org/lfs/view/stable/prologue/architecture.html): Non-multilib components
- [systemd reception](https://en.wikipedia.org/wiki/Systemd#Reception): systemd and Unix users
- [OpenRC on Hanh Wiki](https://github.com/hanhlinux/hanhlinux/wiki/Basic:OpenRC): Guide to use OpenRC<sup>out-of-date</sup>
