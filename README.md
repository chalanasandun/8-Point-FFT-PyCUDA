# 8-Point FFT Implementation Using PyCUDA

## Overview

This project implements an 8-point Fast Fourier Transform (FFT)
using the radix-2 butterfly algorithm on an NVIDIA GPU through
PyCUDA.

The implementation demonstrates how FFT butterfly operations
can be executed using CUDA kernels.

## Features

- 8-point Fast Fourier Transform
- Radix-2 butterfly algorithm
- GPU-based computation using CUDA
- Python integration through PyCUDA
- Three-stage FFT computation

## Algorithm

The 8-point radix-2 FFT consists of three butterfly stages.

Number of FFT stages:

log2(8) = 3

Each stage performs butterfly operations to compute the
frequency-domain output.

## Requirements

- Python 3
- NVIDIA CUDA-capable GPU
- CUDA Toolkit
- PyCUDA
- NumPy

## Execution

Run the Python script:

python fft8_pycuda.py

## Applications

- Digital Signal Processing
- Wireless Communications
- GPU Computing
- Parallel FFT Processing
