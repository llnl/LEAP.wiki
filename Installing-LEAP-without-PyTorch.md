
LEAP is mostly a C/C++/CUDA library and thus can be used without PyTorch and used for general tomographic reconstruction.  The library can be used from other C/C++ software or from Python with the provided wrapper class.

## Dependencies
cmake version 3.0 or newer

CUDA toolkit 11.7 or newer

gcc compiler for Linux, Visual Studio 2019 for Windows

If using the Python binding (leapctype.py), one only needs the standard Python packages, including numpy.

## Linux
```
> cd LEAP
> ./etc/build.sh
```

## Windows
Run the command below and then open the solution file LEAP\win_build\leap.sln
```
> cd LEAP
> .\etc\win_build.bat
```

Note that cuda compiler (nvcc) does not support gcc higher than 7.5.
