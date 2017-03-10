# Building Ant
## Build fails and complains about liblzma.
Make sure you built ROOT with external lzma/xz and zlib libraries enabled.
Install the development packages for zlib and liblzma and use `-Dbuiltin_lzma=OFF -Dbuiltin_zlib=OFF` for cmake when building ROOT.

## Cmake fails to locate Pluto
There is a limited list of locations that are searched for Pluto. See `PLUTO_SEARCHPATH` variable in `cmake/Modules/FindPluto.cmake` and place your Pluto direcory there. Or set the environment variable `PLUTOSYS` to point to the Pluto directory.

# General
## Is ROOT6 supported?
No. In principle Ant could be used with ROOT6, but it currently depend on a version of Pluto that only works with ROOT5. There is a version of Pluto for ROOT6, but that does not work with ROOT5 anymore. One would have to move to ROOT6 and the corresponding Pluto version at the same time, dropping support for ROOT5 and the original Pluto version.