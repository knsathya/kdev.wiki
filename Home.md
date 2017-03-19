Welcome to the kdev wiki!

# Introduction
---------------
Kdev is a python based kernel build script. You can use this script to build kernel and rootfs image for a supported target platform. It also has support for creating kernel image in both efi and bootimage format.

# Enviroment setup
-------------------
## required python libs
pip install nltk  
## Get the kdev and rootfs git repos  
git clone https://github.com/knsathya/kdev.git kdev  
cd kdev  
git clone https://github.com/knsathya/rootfs.git  
ln -s [path to your kernel] kernel

# How to use this script
------------------------
You can run this script by executing python build.py

