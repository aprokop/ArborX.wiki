<img src="https://www.jenkins.io/images/logos/stay-safe/stay-safe.png" width="100">

Build         | `CUDA-11.0.3-NVCC-CUDA-AWARE-MPI` | `CUDA-11.1.1-NVCC`   | `CUDA-11.0.3-Clang`  | `Clang`            | `HIP-5.0`          | `SYCL`
  ---         | ---                               | ---                  | ---                  | ---                | ---                | ---
Kokkos        | 3.5.00                            | 3.5.00               | 3.6.00               | 3.5.00             | 3.5.00             | 3.5.99 ([bb34078](https://github.com/kokkos/kokkos/pull/4493/commits/bb340781ba774eb0829de03735fe25e89b1176fc))
Serial        | :heavy_check_mark:                | :heavy_check_mark:   |                      |                    | :heavy_check_mark: | :heavy_check_mark:
OpenMP        |                                   | :heavy_check_mark:   |                      | :heavy_check_mark: |                    |
Threads       |                                   |                      | :heavy_check_mark:   |                    |                    |
Cuda          | 11.0.3                            | 11.1.1               | 11.0.3               |                    |                    |
HIP           |                                   |                      |                      |                    | 5.0                |
SYCL          |                                   |                      |                      |                    |                    | 2022-01-06 (https://github.com/intel/llvm/releases/tag/sycl-nightly%2F20220106)
MPI           | :heavy_check_mark:                | :heavy_check_mark:   |                      | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
OpenMPI       | 4.1.3                             | 4.1.3                | 4.1.3                | 4.1.3              | 4.0.3              | 3.1.3
CUDA-aware    | :heavy_check_mark:                |                      |                      |                    |                    |
CXX compiler  | nvcc_wrapper                      | nvcc_wrapper         | clang++              | clang++            | hipcc              | clang++
Compiler ID   | GNU 7.4.0                         | GNU 7.4.0            | Clang 14.0.0         | Clang 14.0.0       | Clang 14.0.0       | Clang 13.0.0
Clang-Tidy    |                                   |                      |                      | :heavy_check_mark: |                    |
CMake         | 3.16.9                            | 3.16.9               | 3.16.9               | 3.16.9             | 3.22.4             | 3.19.0
Boost         | 1.75.0                            | 1.75.0               | 1.75.0               | 1.75.0             | 1.79.0             | 1.72.0
Benchmark     | 1.4.1                             | 1.4.1                | 1.4.1                | 1.4.1              | 1.6.1              | 1.5.0

### Known issues
- LLVM 10.0.0 fails with CUDA-9.2 due to a `ptx` issue (also producing warnings like ` Instruction 'shfl' without '.sync' may produce unpredictable results on sm_70 and later architectures` despite not using `__shfl` anywhere. However, LLVM 7.0.1 with CUDA-9.2 works fine.
- HIP hits a compiler bug in functions calling `assert`, e.g. in the tree traversal for nearest predicates. A workaround is to define globally via adding `NDEBUG` to `CMAKE_CXX_FLAGS`.
- The SYCL backend can't be compiled without optimization flags (ptxas link errors), `printf` and `assert` don't work on the device.
