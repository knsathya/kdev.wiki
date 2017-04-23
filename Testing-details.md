# Introduction

This document provides some guidelines on testing the kernel either in Qemu or in external hardware.

## How to test the kernel using Qemu

First setup the environment by following the kdev setup instructions detailed in home page.

`source scripts/setenv.sh`  
`export SELECTED_TARGET_DIR=target-recipes/qemu/x86_64`  
`build.py`  

Once the build is successful, you can test the kernel in Qemu using following command.

if the kernel is built with only initramfs,  

qemu-system-x86_64 -enable-kvm -m 128M -kernel out/qemu_x86_64/images/bzImage.efi -append "console=ttyS0 rdinit=/sbin/init" -serial stdio  

if the kernel is built with external rootfs,  

qemu-system-x86_64 -enable-kvm -m 128M -hda out/qemu_x86_64/images/rootfs.img.ext2 -kernel   out/qemu_x86_64/images/bzImage.efi -append "console=ttyS0 root=/dev/sda init=/sbin/init" -serial stdio  