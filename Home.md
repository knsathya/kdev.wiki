Welcome to the kdev wiki!

## Introduction

Kdev is a python based kernel build script. You can use this script to build kernel and rootfs image for a supported target platform. It also has support for creating kernel image in both efi and bootimage format.

## Enviroment setup

#### Get kdev repo
> git clone https://github.com/knsathya/kdev.git  
> cd kdev  
> git clone https://github.com/knsathya/rootfs.git  
> ln -s [path to your kernel] kernel  

#### Library requirements
> python > 2.7
> pip install -r scripts/requirements.txt  

## Usage manual

First set the environment by sourcing scripts/setenv.sh  
> source scripts/setenv.sh

#### How to add new recipe

To create a new target recipe, create a separate target folder under "target-recipes" in the following format.

> mkdir target-recipes/\<soc\>/\<board\>

Each target recipe should contain following files. If one of this file is missing, then it will not be considered as a valid target.
  
> board.cfg - config file to specify board params  
> cmdline - kernel command line parameters  
> kernel.config - Target kernel config

#### How to build kdev image (rootfs + bzimage)

