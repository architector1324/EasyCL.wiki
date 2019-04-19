### Windows
1. Download and install one of lastest SDK (accoding to your videocard vendor):
- [Intel SDK](https://software.intel.com/en-us/intel-opencl)
- [AMD SDK](https://community.amd.com/thread/203821)
- [NVIDIA Cuda SDK](https://developer.nvidia.com/cuda-toolkit)

2. If you are using CMAKE, add this line to you `CMakeList.txt` file:
```cmake
FIND_PACKAGE(OpenCL REQUIRED)
```

3. If you are using VS 2015 (and higher), just add paths to downloaded SDK in project settings

### Linux
1. Find and download `opencl-headers`, `ocd-icd`, `clinfo` with you package manager
2. If you are using CMAKE, add this line to you `CMakeList.txt` file:
```cmake
FIND_PACKAGE(OpenCL REQUIRED)
```
3. If you are using `gcc` just use this option:
```sh
g++ -lOpenCL ...
```