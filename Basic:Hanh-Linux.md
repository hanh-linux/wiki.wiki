## Hanh Linux
> *This Wiki page need to reformat*
>
A Linux distribution based on Artix by using LFS/BLFS guide to build. Hanh Linux supports x86_64 architecture, with rolling-release model and have a guided installer for user.
### Purpose
- Simplicity: Hanh Linux tries to make it simple without removing a lot of base and network-related packages.
- Low-powered devices: Based on Artix (also based on Arch), the system speed is much faster than other popular distribtions. Moreover, Hanh Linux uses x64 `gcc-libs` and `glibc` instead of multilib, `openrc` instead of `systemd` to make it usable on low-powered devices.
- systemd-free: `systemd` comes as a modern init daemon for Unix-like, but it controls everything than a regular one. Hanh Linux uses `openrc`, a init daemon based on `sysvinit` with more powerful features and follows the init daemon UNIX's core concept.
### PROS AND CONS
#### PROS
- Lightweight, fast, simple: Hanh Linux focuses on system speed and filesystem size instead of trying to give everything a regular users want, only install base packages, network manager and a text editor.
- systemd-free: For users fight againist `systemd`
- `pacman`: Fast, lightweight and supports rolling release. Suitable for trying the newest packages without compiling.
- Customizable: With base packages, network support and a text editor, it is possible for users to build their own system.
#### CONS
- Rolling release: Since `pacman` gives you chance to get the newest software, it may break your system if something goes wrong. In the worst case, your system might not bootable.
- Non-multilib core libraries: Although our default `glibc` and `gcc-libs` help me to reduce system size and increase system speed, almost multilib packages (`lib32-*`) won't work on it. Reinstall the default one [here]().
- LFS-style `gcc-libs`: Similar to the reason I use non-multilib core libraries, LFS support only C/C++ `gcc` by default. Reinstall the Artix one [here]()
- Maintain: Because I need to maintain this project by myself, somethings like lack of mirrors and slow updates may happen.
