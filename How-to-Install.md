# How to Install
* `alias make="make -j$(nproc)"
## General Dependencies
* `gitk git cmake`
* cd ~
* mkdir opt

## Install ROOT
*  `cd ~/opt`
*  `git clone https://github.com/A2-Collaboration/root.git root-git`
*  `mkdir root && cd root`
*  `cmake -Dcxx11=ON -DCxx14=ON -Dbuiltin_lzma=OFF -Dfortan=ON -Dmathmore=ON ../root-git`
*  `make`

## Install APLCON with C++ Wrapper
* `git clone https://github.com/A2-Collaboration-dev/APLCON.git`
* cd APLCON
* `mkdir build && cd build`
* `
* make

## Install pluto
*  