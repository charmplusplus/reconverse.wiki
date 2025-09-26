Here is how to run Charm++ with reconverse

Incorporates the reconverse communication layer in Charm++, a future replacement for Converse that is more sustainable, more lightweight (fewer lines of code), and incorporates LCI (github.com/uiuc-hpc/lci).

Installing and running
```
$ git clone charm && git checkout reconverse-support
$ install with apt-get, brew, yum, etc/module load libfabric
```

In the charm top-level directory, 
```
./build charm++ multicore-linux-x86_64 --with-production -j8
```

In user program, change Makefile to point to charm, for example

```
CHARMC=/path/to/charm/bin/charmc
```

Export the following (we are still working on proper linking of the libraries

```
export LD_LIBRARY_PATH=/path/to/charm/lib:$LD_LIBRARY_PATH
or on mac
export DYLD_LIBRARY_PATH=/path/to/charm/lib:$DYLD_LIBRARY_PATH
```