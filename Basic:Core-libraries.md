## Core libraries
> This is not tested, probably break your system. Try at your own risk
>
By default, Hanh Linux supports x64 only `glibc`, `gcc-libs` and `gcc` (`gcc` only support C/C++ ).
## Pre-installation
Comment out these line in `/etc/pacman.conf`: 
`````````
[64only]
Include = /etc/pacman.d/mirrorlist-hanh
`````````
Run a database update: 
``````````````
pacman -Syy
``````````````
`glibc`, `gcc-libs` and `gcc` version must be similar with the multilib one.
## Installation
> **REPEAT: This is not TESTED. TRY AT YOUR OWN RISK**
>
Just simply run: 
``````````````
pacman -S gcc-libs glibc
pacman -S gcc # if you need to compile
``````````````
