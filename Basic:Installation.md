## Basic:Installation
### Pre-installation
- Make sure you're using BIOS instead of UEFI. Only install Hanh Linux into a disk that isn't contain another OS. We will support this in the near future. 
- Make sure you have compatible system requirements. See [system requirements](https://osdn.net/projects/hanhlinuxiso/releases/). 
### Installation 
- Boot from external devices. 
- Type `hanh` to boot. 
- Login and change keymaps by using: `loadkey`
- Run `installer` to start the installation. 
- After finish installation, reboot into your installed system. 
### Post installation 
- Install Xorg and its drivers by: 
````````````
pacman -S xorg xorg-server xorg-xinit xorg-drivers
````````````
- Install a DE/WM by using `pacman`. It is recommended to use a WM for speed and lower RAM usage. 
For further information, see [List of DE from ArchWiki](https://wiki.archlinux.org/title/desktop_environment#List_of_desktop_environments) and [List of WM from ArchWiki](https://wiki.archlinux.org/title/window_manager#List_of_window_managers). 

> You should install `archlinux-mirrorlist` for some DE/WM that are not available in `hanh-mirrorlist` and `artix-mirrorlist`
>
- Install some optional tools such as office, media player and image viewer
##### Display manager
Display manager isn't important to install. If you want something like this, add these lines to:
- `.bash_profile`
`````````````
read -p "Press any key to start Xorg. Use ^C to abort"
startx
`````````````
- `.xinitrc`
`````````````
exec <your DE/WM>
`````````````