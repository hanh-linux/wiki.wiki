## Linux From Scratch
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
Replaces LFS patches by using them [Artix Linux Gitea](https://gitea.artixlinux.org). Also, some packages won't patch properly so users must manually remove patches from PKGBUILD or install from the server.
### Final preparations
Limited directories layout: Download `filesytem` package from Artix Linux server and unpack it to $LFS