Here is how to run Charm++ with reconverse

Incorporates the reconverse communication layer in Charm++, a future replacement for Converse that is more sustainable, more lightweight (fewer lines of code), and incorporates LCI (github.com/uiuc-hpc/lci).

Installing and running

```
$ git clone charm 
$ cd charm
$ git checkout reconverse-specific-build
$ install libfabric with apt-get, brew, yum, module load, etc
```

In the charm top-level directory, 

```
./build charm++ reconverse-linux-x86_64 --with-production -j8
```

On Macs, replace `reconverse-linux-x86_64` with `reconverse-darwin-arm8`

In user program, change Makefile to point to charm, for example

```
CHARMC=/path/to/charm/bin/charmc
```

Export the following (we are still working on proper linking of the libraries)

```
export LD_LIBRARY_PATH=/path/to/charm/lib:$LD_LIBRARY_PATH
```

or on mac

```
export DYLD_LIBRARY_PATH=/path/to/charm/lib:$DYLD_LIBRARY_PATH
```

## Build options

Here are reconverse-specific options to pass to the Charm++ build script:

`--with-fetch-reconverse-dir=path/to/reconverse`: Use a user-installed Reconverse build instead of the autofetched version. This allows users to experiment with changes in Reconverse, rebuild Reconverse and Charm++, and run Charm++ code with the Reconverse changes.

For example, to run branch foo of reconverse:
```
$ git clone charm
cd charm
git clone reconverse
cd reconverse
git checkout foo
cd ..
./build charm++ reconverse-linux-x86_64 --with-fetch-reconverse-dir=$PWD/reconverse ...
```

## Running on multiple processes

On cluster machines, use srun with the PMI specified:

`srun -n <processes> --mpi=<pmi2 or cray_shasta or similar> ...`

On local Linux laptops, use lcrun. If you build Charm++ with lcrun autofetched, and you used the multicore-linux-x86_64 build triplet, lcrun is in `<charm_folder>/multicore-linux-x86_64/_deps/lci-src/lcrun`. Run with:

`lcrun -n <processes> ...`

If you are running on a Mac, your Charm program will not be able to find dynamic libraries automatically, throwing an error. Therefore, you will likely need to run with lcrun like so:

`lcrun -n <processes> env DYLD_LIBRARY_PATH=<charm>/lib ...`