# Building Ant
## Build fails and complains about liblzma.
Make sure you built ROOT with external lzma/xz and zlib libraries enabled.
Install the development packages for zlib and liblzma and use `-Dbuiltin_lzma=OFF -Dbuiltin_zlib=OFF` for cmake when building ROOT.

## Cmake fails to locate Pluto
There is a limited list of locations that are searched for Pluto. See `PLUTO_SEARCHPATH` variable in `cmake/Modules/FindPluto.cmake` and place your Pluto directory there. Or set the environment variable `PLUTOSYS` to point to the Pluto directory.

# General
## Is ROOT6 supported?
Yes. ROOT6 is supported as well as ROOT5. One thing you have to be careful with is which Pluto version you use. If you use ROOT6, you have to use a migrated Pluto6 version which can be found here: https://github.com/A2-Collaboration/gsi-pluto/tree/pluto6

There's currently a bug in ROOT6 which affects storing own classes, even derived from ROOT classes, nested in a STL container in a tree, like `std::vector<ant::TSimpleParticle>`. If you try to do something like this, you might get errors starting with `Fatal in <TBranchElement::InitializeOffsets>: ...` by Ant. This bug is known and reported here: [ROOT-9450](https://sft.its.cern.ch/jira/browse/ROOT-9450). If you get those errors, try to avoid nesting your objects in a container and store them individually instead, at least as long as the bug is not fixed.

## Why is Ant not multi-threaded?
Ant works singe-threaded by design. Writing multi-threaded programs that work correctly and reliably is orders of magnitude more complicated then the single-threaded approach.
In most use-cases the work can be  parallelized on the file level by running multiple instances of Ant, each processing one input file at a time and merging the output afterwards.

## Is there something like the "Worker" from AcquROOT?
No. Use blaster or GNU parallel to run Ant on each input file and merge the output. See the tool `AntSubmit`, linked into your `build/bin` from the `extra` folder.

## Are there no config files?
Ant stores the detector and experiment configuration and running conditions as source code inside C++ classes, called Setups. See files below `src/expconfig`.