# Introduction

deal.II recently added support for running computations of GPUs. There are two different approaches that are supported for 
solving linear systems on devices:
1. Using existing linear algebra libraries and solvers for assembled matices (using PETSc/HYPRE or Trilinos)
2. Using the deal.II Portable Matrix-free framework (using Kokkos)

For now, we only discuss the matrix-free approach as used in [step-64](https://dealii.org/developer/doxygen/deal.II/step_64.html) and [step-104](https://dealii.org/developer/doxygen/deal.II/step_104.html).

# Portable Matrix-free support

The Portable Matrix-free support is a new feature in deal.II that allows for the use of GPU-accelerated matrix-free solvers. It 
is built using the Kokkos library for performance portability. As such, it can be run on a CPU (slow, for debugging purposes)
and on modern GPUs from all major vendors (NVIDIA, AMD, Intel).

To enable GPU support, Kokkos needs to be configured with one of the GPU backends enabled. For this, Kokkos needs to be configured
as an external library. For a normal deal.II build, we bundle a version of Kokkos, but this only supports the serial backend (running on CPUs).

You can either configure Kokkos separately or within a build of Trilinos. The easiest way to achieve this is to use 
[candi](https://github.com/dealii/candi) and enabling CUDA, HIP, or SYCL support in the `candi.cfg` and installing
`kokkos` as a package.

## Manual Kokkos configuration

If you do not want to use candi, a manual CUDA configuration of Kokkos (this is also what candi does)
would look like this:
```
cmake -D BUILD_SHARED_LIBS=ON -D Kokkos_ENABLE_CUDA=ON -D Kokkos_ENABLE_CUDA_CONSTEXPR=ON ..
```
with SYCL and HIP configurations looking slightly different.

With a working Kokkos installation, deal.II with external Kokkos can be configured using
```
      -D DEAL_II_WITH_KOKKOS=ON \
      -D KOKKOS_DIR=${KOKKOS_DIR} \
      -D DEAL_II_MPI_WITH_DEVICE_SUPPORT=OFF
```
where you can turn on MPI device support if your MPI installation is "device aware". This is typically
available on supercomputers but not on a standard workstation. Enabling device aware MPI significantly improves performance on computations with more than one GPU. 

Finally, you also need to specify the correct compiler wrapper for deal.II to use. For CUDA
this is
```
      -D CMAKE_CXX_COMPILER=${KOKKOS_DIR}/bin/nvcc_wrapper
```
for HIP you should use
```
      -D CMAKE_CXX_COMPILER=hipcc
```
and for SYCL
```
      -D CMAKE_CXX_COMPILER=icpx
```

# 