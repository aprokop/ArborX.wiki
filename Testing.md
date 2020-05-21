<img src="https://www.jenkins.io/images/logos/stay-safe/stay-safe.png" width="100">

Build | `CUDA-9.2-NVCC-CUDA-AWARE-MPI` | `CUDA-10.2-NVCC` | `CUDA-10.0-Clang` | `Clang` | `PGI`
--- | --- | --- | --- | --- | ---
Kokkos | 3.1.00 | 3.1.00 | 3.1.00 | 3.1.00 | 3.1.00
Serial | :heavy_check_mark: | :heavy_check_mark: | | | :heavy_check_mark:
OpenMP | | :heavy_check_mark: | | :heavy_check_mark: | :heavy_check_mark:
POSIX Threads | | | :heavy_check_mark: | |
Cuda | 9.2 | 10.2 | 10.0
MPI | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
OpenMPI | 3.1.3 | 3.1.3 | 3.1.3 | 3.1.3 | 3.1.3
CUDA-aware | :heavy_check_mark:
CXX compiler | nvcc_wrapper | nvcc_wrapper | clang++ | clang++ | pgc++
Compiler ID | GNU 7.4.0 | GNU 7.4.0 | Clang 10.0.0 | Clang 10.0.0 | PGI 19.4.0
Clang-Tidy | | | | :heavy_check_mark:
CMake | 3.13.4 | 3.13.4 | 3.13.4 | 3.13.4 | 3.13.4
Boost | 1.67.0 | 1.67.0 | 1.67.0 | 1.67.0 | 1.71.0
Benchmark | 1.4.1 | 1.4.1 | 1.4.1 | 1.4.1 | 1.4.1

### Known issues
LLVM 10.0.0 fails with CUDA-9.2 due to a `ptx` issue (also producing warnings like ` Instruction 'shfl' without '.sync' may produce unpredictable results on sm_70 and later architectures` despite not using `__shfl` anywhere. However, LLVM 7.0.1 with CUDA-9.2 works fine.
