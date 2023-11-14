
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

## Livermore Computing (LC)
```
> module load gcc/8.3.0
> module load cuda/11.7.0
> cd LEAP
> ./etc/build.sh
```

## Windows
```
> cd LEAP
> .\etc\win_build.bat
```
After running the command above, one may use Visual Studio to make changes and re-compile by using the solution file here: LEAP\win_build\leap.sln
