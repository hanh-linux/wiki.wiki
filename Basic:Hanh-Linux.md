## Hanh Linux
> *This Wiki page need to reformat*
>
A Linux distribution based on Artix by using LFS/BLFS guide to build. Hanh Linux supports x86_64 architecture, with rolling-release model and have a guided installer for user.
### Purpose
- Simplicity: Since our installation take about nearly 600MB, I try to make it as simple as I can without removing a lot of base and network-related packages
- Low-powered devices: Based on Artix (also based on Arch), the system speed is much faster than other popular distribtions. Beside, I use x64 `gcc-libs` and `glibc` only instead of the multilib one to save size, `openrc` to reduce size instead of `systemd` to make it usable on low-powered device(s)
- systemd-free: `systemd` comes as a modern init daemon for Unix-like, but override Unix core concepts, it controls everything that an regular init daemon doesn't. We use `openrc`, a init daemon that follows the Unix core concepts and has more features than the traditional `sysvinit`
### PROS AND CONS
#### PROS
- Lightweight, fast, simple: Well, as above, I focus on system speed and filesystem size instead of trying to give everything a regular users want.
- systemd-free: Similar to the purposes, 
- `pacman`: Fast, lightweight and supports rolling release. All the things you need if you want to trying the newest packages without waiting for hours to compile it well :v
#### CONS
- Rolling release: Since `pacman` gives you chance to get the newest software, it may break your system if something goes wrong. In the worst case, your system might not bootable.
- Non-multilib core libraries: Although our default `glibc` and `gcc-libs` help me to reduce system size and increase system speed, almost multilib packages (`lib32-*`) won't work on it. Reinstall the default one [here]().
- LFS-style `gcc-libs`: Similar to the reason I use non-multilib core libraries, LFS support only C/C++ `gcc` by default. Reinstall the Artix one [here]()
- Maintain: Because I need to maintain this project by myself, somethings like lack of mirrors and slow updates may happen.
