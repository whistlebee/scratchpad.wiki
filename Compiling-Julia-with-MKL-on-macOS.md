This assumes we are using anaconda.

Steps:
1. Create a new conda environment with mkl and set environment variables.
```
$ conda create -n mkl mkl -c intel
$ export MKLROOT=/usr/local/conda/envs/mkl
```
2. Clone julia repo
```
$ git clone https://github.com/julialang/julia
```
3. Create a Make.user file with the following contents:
```
USE_INTEL_MKL = 1
USE_INTEL_MKL_FFT = 1
MKLLIB = $(MKLROOT)/lib
USE_INTEL_LIBM ?= 0
USE_INTEL_JITEVENTS ?= 0
USEICC ?= 0
USEIFC ?= 0
```
4. Start compiling
```
make
```
The build will likely break here. Create a symlink from `$MKLROOT/lib/libmkl.rt` to `./usr/lib/julia`

5. Packaging
Run the Makefile under `./contrib/mac/app`. To make it actually distributable, replace the symlink with a copy instead. Also `march=haswell`.