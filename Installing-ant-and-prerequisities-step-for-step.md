**WIP** - feel free to change it



# Installing root
## Dependencies
On Debian based systems install these prerequisities before compiling root:

    sudo apt-get install git dpkg-dev cmake g++ \
    gcc binutils libx11-dev libxpm-dev libxft-dev \
    libxext-dev gfortran libssl-dev libpcre3-dev \
    xlibmesa-glu-dev libglew1.5-dev libftgl-dev \
    libmysqlclient-dev libfftw3-dev libcfitsio-dev \
    graphviz-dev libavahi-compat-libdnssd-dev \
    libldap2-dev python-dev libxml2-dev libkrb5-dev \
    libgsl0-dev libqt4-dev liblzma-dev

## Getting the source & compiling
After that you can clone the patched v5-34 branch into your preferred location (preferably in `/opt` but your home folder will also work)

    git clone http://root.cern.ch/git/root.git --branch v5-34-00-patches --single-branch v5-34-00-patches

This creates a folder named `v5-34-00-patches` but you can rename it afterwards or create a symlink. Inside the root folder you have to create a build directory and start cmake:

    mkdir builddir && cd builddir && cmake ..

If this was successful you can build it with `make -jX` where `X` is the number of your cores/threads. This will take some time, between 15 and 30min depending on your machine.

## Environment variables
Append these lines to your `.bashrc` file with the correct path to your root build directory

    #Environment Variables for ROOT
    export ROOTSYS=/_WhereYouInstalledRoot_/root/builddir
    export PATH=$ROOTSYS/bin:$PATH
    export LD_LIBRARY_PATH=$ROOTSYS/lib:$LD_LIBRARY_PATH

Restart your terminal and test your install by typing `root`. If root starts you successfully installed root. Congratulations, but that's just the first step.

# Installing pluto
Clone the A2Pluto Software into your preferred location (preferably in `/opt` but your home folder will also work)

    git clone git@pbb-flora.kph.uni-mainz.de:A2/a2Pluto.git

Just build it with `make -jX` where `X` is the number of your cores/threads.

Append these lines to your `.bashrc` file with the correct path to your pluto build directory

    #Environment Variables for PLUTO
    export PLUTOSYS=/_WhereYouInstalledPluto_/pluto
    export LD_LIBRARY_PATH=$PLUTOSYS:$LD_LIBRARY_PATH

# Installing APLCON++
[APLCON++](https://github.com/A2-Collaboration-dev/APLCON) is a C++11 wrapper for constrained least square fitter in Fortran by Volker Blobel. Clone APLCON++ into your preferred location. The easiest way is to clone the repository relative to your `ant` directory at `../APLCON`, then create the build directory at `../APLCON/build`. This way CMake will automatically detect it.

    git clone git@github.com:A2-Collaboration-dev/APLCON.git

Nothing new happens, create a build directory and use cmake:

    mkdir build && cd build && cmake ..

After that build it with `make -jX` where `X` is the number of your cores/threads.

# Installing ant
Now you should be finally able to compile the ant framework. Therefore clone this repository, either directly from https://github.com/A2-Collaboration-dev/ant.git or you may want to fork it. As mentioned above, the installation works best when the APLCON and ant folder reside in the same directory. Inside your ant directory create a build directory:

    mkdir build && cd build && cmake ..

Then start the parallel compilation for example on a QuadCore machine with `make -j5`. You may want to add your ant/build/bin directory to your $PATH variable; you can append these lines to your `.bashrc` with the correct path to your ant build directory:

    #ANT Path Variable
    export PATH=/_WhereYouInstalledAnt_/ant/build/bin:$PATH

Now you can compile ant with `make` or use QTCreator for this.