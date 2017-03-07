# How to Install

## Preparation
In this guide Ant and all dependencies that we are going to build from source will be installed
in a directory called "opt" inside your home directory. If you wish to place it somewhere else replace all paths accordingly.

To enable multi-threaded building of the source code on multi-processor/core systems run this command or place it in your `~/.bashrc` file to active it automatically:

    alias make="make -j$(nproc)"
### Getting general dependencies and tools
First, you should check if your system is up to date and if not install updates:

    apt update && apt full-upgrade

    apt install git gitk git-gui cmake cmake-gui qtcreator

    mkdir opt

## Install ROOT
*  `cd ~/opt`
*  `git clone https://github.com/A2-Collaboration/root.git root-git`
*  `mkdir root && cd root`
*  `cmake -Dcxx11=ON -DCxx14=ON -Dbuiltin_lzma=OFF -Dfortan=ON -Dmathmore=ON ../root-git`
*  `make`
Then source the setup script of root. It will set up the environment variables.

    source $HOME/opt/root/bin/thisroot.sh

You should add this line to your `~/.bashrc` to automatically set stuff up when you launch a shell:

## Install APLCON with C++ Wrapper
* `cd ~/opt`
* `git clone https://github.com/A2-Collaboration-dev/APLCON.git`
* `cd APLCON`
* `mkdir build && cd build`
* `make`

## Install pluto
*  