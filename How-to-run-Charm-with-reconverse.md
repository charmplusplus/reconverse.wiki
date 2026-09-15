# Build and run Charm++ with Reconverse

Reconverse is the new communication and scheduling layer being developed as a
replacement for Converse. The `reviewed-with-reconverse` Charm++ branch builds
Reconverse from `contrib/reconverse`, a pinned Git submodule. Reconverse can be
built with an LCI network backend, an LCW/MPI backend, both backends, or no
network backend for single-process development.

## Get the source

Clone the reviewed Charm++ branch and its submodules:

```bash
git clone --branch reviewed-with-reconverse --recurse-submodules \
  https://github.com/charmplusplus/charm.git
cd charm
git submodule status contrib/reconverse
```

If Charm++ was cloned without `--recurse-submodules`, initialize Reconverse
with:

```bash
git submodule update --init --recursive -- contrib/reconverse
```

The recorded submodule commit is the tested version of Reconverse for that
Charm++ commit. A normal `git submodule update --init` checks out that exact
commit; it does not silently update Reconverse to the tip of `main`.

To test a different Reconverse branch or commit in the submodule:

```bash
git -C contrib/reconverse fetch origin
git -C contrib/reconverse checkout <branch-or-commit>
```

To use a Reconverse source tree outside the Charm++ checkout instead, pass:

```bash
--with-reconverse-dir=/absolute/path/to/reconverse
```

This option expects a **source tree**, not an already-built or installed
Reconverse. The old spelling, `--with-fetch-reconverse-dir`, is retained as an
alias but should not be used in new instructions.

## Select the Charm++ build triplet

Use the triplet for the build machine:

- Linux x86-64: `reconverse-linux-x86_64`
- Linux AArch64: `reconverse-linux-arm8`
- Apple Silicon macOS: `reconverse-darwin-arm8`

The examples below use `reconverse-linux-x86_64`; substitute the appropriate
triplet on other systems.

## Build with LCI

[LCI](https://github.com/uiuc-hpc/lci) is the preferred backend for
InfiniBand, RoCE, Slingshot-11, Ethernet, and local multi-process runs. LCI
needs at least one network provider:

- libibverbs (`ibv`) for InfiniBand or RoCE
- libfabric (`ofi`) for Slingshot-11, Ethernet, and laptop/local-process use

Install the provider and development headers using the system package manager
or the cluster module system before configuring Charm++.

### Autofetch LCI

For a Reconverse triplet, `./build` autofetches the LCI version pinned by
Reconverse when it cannot find a compatible installed LCI:

```bash
./build charm++ reconverse-linux-x86_64 --with-production -j8
```

LCI probes both `ibv` and `ofi` by default and enables the providers it finds.
It is often clearer to select the intended provider explicitly:

```bash
# libfabric: laptops, Ethernet, or Slingshot-11
./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --with-cmake-args=-DLCI_NETWORK_BACKENDS=ofi

# libibverbs: InfiniBand or RoCE
./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --with-cmake-args=-DLCI_NETWORK_BACKENDS=ibv
```

The configure output should contain `LCIv2 found. Enabling LCIv2 backend.`

### Use a local LCI source tree

This is useful when developing LCI. The source tree is compiled inside the
Charm++ build directory; it does not need to be installed first.

```bash
git clone https://github.com/uiuc-hpc/lci.git /absolute/path/to/lci

./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --with-cmake-args="-DFETCHCONTENT_SOURCE_DIR_LCI=/absolute/path/to/lci -DLCI_NETWORK_BACKENDS=ofi"
```

`RECONVERSE_AUTOFETCH_LCI2` remains enabled here, but CMake's source override
uses the local checkout instead of downloading LCI.

### Use an installed LCI

Install a compatible LCI v2, then disable Charm++'s fetch fallback and point
Reconverse at the installation prefix:

```bash
git clone https://github.com/uiuc-hpc/lci.git
cmake -S lci -B lci/build \
  -DCMAKE_INSTALL_PREFIX=/absolute/path/to/lci-install \
  -DLCI_NETWORK_BACKENDS=ofi
cmake --build lci/build --parallel 8 --target install

./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --without-reconverse-fetch-lci \
  --with-cmake-args="-DLCI_ROOT=/absolute/path/to/lci-install -DRECONVERSE_TRY_ENABLE_COMM_LCW=OFF"
```

Use `-DLCI_NETWORK_BACKENDS=ibv` instead when building for InfiniBand/RoCE.
Disabling LCW in the last command is optional; it simply makes this an
LCI-only build.

## Build with LCW and MPI

[LCW](https://github.com/JiakunYan/lcw) provides an MPI-backed alternative to
LCI. It requires an MPI implementation and LCT (the Lightweight Communication
Tools library distributed with LCI). The LCW dependency may therefore fetch
or find LCI for LCT even though Reconverse's direct LCI backend is disabled.

### Autofetch LCW

Make the desired MPI compiler/runtime discoverable, then run:

```bash
./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --without-reconverse-fetch-lci \
  --with-cmake-args="-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF -DRECONVERSE_AUTOFETCH_LCW=ON"
```

This fetches the LCW commit pinned by Reconverse. LCW will use an installed
LCI/LCT found through `LCI_ROOT`, or fetch its LCI/LCT dependency. If it must
build all of LCI, a provider such as libfabric or libibverbs is also required.
To supply an existing LCI/LCT installation, add
`-DLCI_ROOT=/absolute/path/to/lci-install` to `--with-cmake-args`.

The configure output should contain `LCW found. Enabling LCW backend.` and
should report that MPI was found.

### Use a local LCW source tree

Use CMake's source override to develop against a local LCW checkout. LCW still
needs LCT, so the example points it at an LCI/LCT installation:

```bash
git clone https://github.com/JiakunYan/lcw.git /absolute/path/to/lcw

./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --without-reconverse-fetch-lci \
  --with-cmake-args="-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF -DRECONVERSE_AUTOFETCH_LCW=ON -DFETCHCONTENT_SOURCE_DIR_LCW=/absolute/path/to/lcw -DLCI_ROOT=/absolute/path/to/lci-install"
```

Despite the `AUTOFETCH` option name, setting `FETCHCONTENT_SOURCE_DIR_LCW`
means LCW is taken from the local directory and is not downloaded.

### Build both LCI and LCW

Leave LCI enabled and enable LCW autofetch:

```bash
./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --with-cmake-args=-DRECONVERSE_AUTOFETCH_LCW=ON
```

When both are present, Reconverse uses LCI by default. Select LCW at run time
with `+backend lcw`.

## Build without LCI, LCW, libfabric, or libverbs

For a laptop or development machine without network-library dependencies,
build Reconverse with no communication backend:

```bash
./build charm++ reconverse-linux-x86_64 --with-production -j8 \
  --without-reconverse-fetch-lci \
  --with-cmake-args="-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF -DRECONVERSE_TRY_ENABLE_COMM_LCW=OFF"
```

This is a **single-process** build. It can still use multiple Charm++ PEs as
threads in that process:

```bash
./my-program +pe 8
```

Do not launch this build with `lcrun`, `mpirun`, or multiple `srun` tasks; it
has no transport between OS processes.

## Build a Charm++ program

Point the application's Makefile at the resulting `charmc`:

```make
CHARMC = /absolute/path/to/charm/bin/charmc
```

`charm/bin`, `charm/lib`, and `charm/include` point at the most recent build in
that checkout. If the checkout contains multiple Charm++ configurations, use
the unambiguous path instead, for example:

```make
CHARMC = /absolute/path/to/charm/reconverse-linux-x86_64/bin/charmc
```

Current Reconverse Charm++ builds put the required runtime search paths into
programs linked by `charmc`. Setting `LD_LIBRARY_PATH` or
`DYLD_LIBRARY_PATH` is not normally required. If an older executable lacks
those paths, relink it with the current `charmc` rather than permanently
exporting a library-path workaround.

## Run programs

`+pe <N>` is the total number of Reconverse PEs (worker threads) across all
processes. For a multi-process run, the PE count must be at least the process
count and divisible by it.

### One process

No launcher is needed:

```bash
./my-program +pe 8
```

### Multiple processes with LCI

When LCI was autofetched, `lcrun` is normally located at:

```text
<charm>/<build-triplet>/_deps/lci-src/lcrun
```

For example:

```bash
reconverse-linux-x86_64/_deps/lci-src/lcrun \
  -n 2 ./my-program +pe 8
```

For a manually installed LCI, use `<LCI_ROOT>/bin/lcrun`.

Inside a Slurm allocation, use the site's supported PMI/PMIx plugin. Even a
one-process run inside an allocation should go through `srun`, because LCI can
observe the inherited Slurm job size:

```bash
srun --mpi=pmi2 -n 2 ./my-program +pe 8
```

Replace `pmi2` with the plugin required by the site, such as `cray_shasta`.

### Multiple processes with LCW/MPI

Launch through the MPI implementation used to build LCW. The explicit options
below select Reconverse's LCW backend and LCW's MPI backend:

```bash
mpirun -n 2 ./my-program +backend lcw +lcw_backend mpi +pe 8
```

On a managed cluster, use its corresponding `srun` or MPI launcher instead.

## Reconverse-related build controls

- `--with-reconverse-dir=<source>`: use an external Reconverse source tree.
- `--without-reconverse-fetch-lci`: do not fetch LCI if no installation is
  found. To prevent even probing for LCI, also pass
  `-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF` through `--with-cmake-args`.
- `-DRECONVERSE_AUTOFETCH_LCI2=ON|OFF`: control the LCI fetch fallback. The
  Charm++ wrapper sets it to `ON` for Reconverse unless
  `--without-reconverse-fetch-lci` is used.
- `-DRECONVERSE_AUTOFETCH_LCW=ON|OFF`: control the LCW fetch fallback. It is
  `OFF` by default.
- `-DFETCHCONTENT_SOURCE_DIR_LCI=<source>` and
  `-DFETCHCONTENT_SOURCE_DIR_LCW=<source>`: use local dependency source trees.
- `-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF` and
  `-DRECONVERSE_TRY_ENABLE_COMM_LCW=OFF`: omit the corresponding backends.
- `--with-cmake-args="..."`: pass these CMake settings through `./build`; quote
  the value when supplying more than one setting.
