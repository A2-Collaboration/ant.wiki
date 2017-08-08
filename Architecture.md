# Ant's Architecture

## Overview of files and folders

This is only a short description of files and folders:

* `ci/`: Contains continuous integration configuration for [Travis CI](https://travis-ci.org/A2-Collaboration-dev/ant) and [Codecov IO](https://codecov.io/github/A2-Collaboration-dev/ant)
* `cmake/`: Contains build configuration for [CMake](https://cmake.org/)
* `database/`: Empty location of (calibration) databases. Everything is ignored inside this folder (do not git add anything to the source repository) except the `README.md`, which you should read.
* `doc/`: Additional documentation files.
* `extra/`: Contains helper scripts and macros, such as `AntSubmit` and `AntSimSubmit`, or `BrowseHistograms.C`. 
* `progs/`: Contains executable source files, such as `Ant` or `Ant-plot`, using components from `src/`.
* `src/`: The main folder with all the work in form of many, many lines of code. See below.
* `test/`: The code testing the code.
* `third-party/`: Everything used by Ant, such as TCLAP or Catch, kept separate to make updates easy.

## The src folder organization

The subfolders of `src/` define the main components of the Ant framework.



