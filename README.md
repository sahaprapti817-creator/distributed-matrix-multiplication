# Distributed Matrix Multiplication Using MPI in C

## Description
This project performs parallel matrix multiplication using MPI in C.

## Technologies
- C
- MPI (OpenMPI)
- Ubuntu

## Features
- Parallel matrix multiplication
- Row-wise work distribution
- Execution time measurement

## Compile
mpicc src/mpi_matrix.c -o mpi_matrix

## Run
mpirun -np 2 ./mpi_matrix 4

## Conclusion
This project demonstrates distributed computing using MPI.
