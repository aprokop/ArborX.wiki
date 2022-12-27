<img src="https://www.jenkins.io/images/logos/stay-safe/stay-safe.png" width="100">

Build                                 | Category   | CXX compiler   | Compiler ID  | CMake  | Kokkos                    | MPI                        | TPLs                                  | Other
---                                   | ---        | ---            | ---          | ---    | ---                       | ---                        | ---                                   | ---
**`CUDA-11.5.2-NVCC-CUDA-AWARE-MPI`** | Continuous | `nvcc_wrapper` | GNU 9.4.0    | 3.16.9 | 3.6.00 Serial+CUDA        | OpenMPI 4.1.3 (CUDA-aware) | Boost 1.75.0, Google benchmark v1.6.1
**`CUDA-11.5.2-NVCC`**                | Continuous | `nvcc_wrapper` | GNU 9.4.0    | 3.16.9 | 3.6.00 Serial+OpenMP+CUDA | OpenMPI 4.1.3              | Boost 1.75.0, Google benchmark v1.6.1
**`CUDA-11.0.3-Clang`**               | Continuous | `clang++`      | Clang 14.0.0 | 3.16.9 | 3.7.00 Threads+CUDA       | :heavy_multiplication_x:   | Boost 1.75.0, Google benchmark v1.6.1
**`Clang`**                           | Continuous | `clang++`      | Clang 14.0.0 | 3.16.9 | 3.6.00 OpenMP             | OpenMPI 4.1.3              | Boost 1.75.0, Google benchmark v1.6.1 | Clang-Tidy
**`GCC-12.2`**                        | Continuous | `g++`          | GNU 12.2.0   | 3.16.9 | 3.6.00 OpenMP             | OpenMPI 4.1.3              | Boost 1.75.0, Google benchmark v1.6.1
**`HIP-5.0`**                         | Continuous | `hipcc`        | Clang 14.0.0 | 3.22.4 | 3.6.00 OpenMP+HIP         | OpenMPI 4.0.3              | Boost 1.79.0, Google benchmark v1.6.1
**`SYCL`**                            | Continuous | `clang++`      | Clang 13.0.0 | 3.19.0 | 3.7.00 Serial+OpenMP      | OpenMPI 3.1.3              | Boost 1.72.0, Google benchmark v1.5.0 | 2022-01-06 (https://github.com/intel/llvm/releases/tag/sycl-nightly%2F20220106)
**`CUDA-11.4.2`**                     | Nightly    | `nvcc_wrapper` | GNU 9.4.0    | 3.16.3 | develop Serial+CUDA       | :heavy_multiplication_x:   | Boost 1.71.0, Google benchmark v1.5.0
**`ROCm-5.2`**                        | Nightly    | `hipcc`        | Clang 14.0.0 | 3.16.3 | develop Serial+HIP        | :heavy_multiplication_x:   | Boost 1.71.0, Google benchmark v1.5.0

### Known issues
- The SYCL backend can't be compiled without optimization flags (ptxas link errors), `printf` and `assert` don't work on the device.
