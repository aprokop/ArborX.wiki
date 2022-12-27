<img src="https://www.jenkins.io/images/logos/stay-safe/stay-safe.png" width="100">

Build                            | CXX compiler   | Compiler ID  | CMake  | Kokkos                      | MPI                            | TPLs                                     | Other
---                              | ---            | ---          | ---    | ---                         | ---                            | ---                                      | ---
`CUDA-11.5.2-NVCC-CUDA-AWARE-MPI`| `nvcc_wrapper` | GNU 9.4.0    | 3.16.9 | 3.6.00 w Serial+CUDA        | OpenMPI 4.1.3 using CUDA-aware | Boost 1.75.0 and Google benchmark v1.6.1
`CUDA-11.5.2-NVCC`               | `nvcc_wrapper` | GNU 9.4.0    | 3.16.9 | 3.6.00 w Serial+OpenMP+CUDA | OpenMPI 4.1.3                  | Boost 1.75.0 and Google benchmark v1.6.1
`CUDA-11.0.3-Clang`              | `clang++`      | Clang 14.0.0 | 3.16.9 | 3.7.00 w Threads+CUDA       | :x:                            | Boost 1.75.0 and Google benchmark v1.6.1
`Clang`                          | `clang++`      | Clang 14.0.0 | 3.16.9 | 3.6.00 w OpenMP             | OpenMPI 4.1.3                  | Boost 1.75.0 and Google benchmark v1.6.1 | Clang-Tidy
`GCC-12.2 `                      | `g++`          | GNU 12.2.0   | 3.16.9 | 3.6.00 w OpenMP             | OpenMPI 4.1.3                  | Boost 1.75.0 and Google benchmark v1.6.1
`HIP-5.0`                        | `hipcc`        | Clang 14.0.0 | 3.22.4 | 3.6.00 w OpenMP+HIP         | OpenMPI 4.0.3                  | Boost 1.79.0 and Google benchmark v1.6.1
`SYCL`                           | `clang++`      | Clang 13.0.0 | 3.19.0 | 3.7.00 w Serial+OpenMP      | OpenMPI 3.1.3                  | Boost 1.72.0 and Google benchmark v1.5.0 | 2022-01-06 (https://github.com/intel/llvm/releases/tag/sycl-nightly%2F20220106)

### Known issues
- The SYCL backend can't be compiled without optimization flags (ptxas link errors), `printf` and `assert` don't work on the device.
