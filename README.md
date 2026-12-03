# Operating Systems – Parallel Word Frequency Analysis

## Project Overview

An academic project developed for the Operating System Concepts course (ENCS3390) at Birzeit University.

The project focuses on identifying the top 10 most frequent words in a large text dataset using three computational approaches and evaluating their execution performance and scalability.

## Implementation Approaches

### 1. Sequential Processing
- Single-process execution.
- File processing and word frequency calculation.
- Merge sort implementation.
- Baseline execution time measurement.

### 2. Multiprocessing
- Child process creation using fork().
- Shared memory allocation using mmap().
- Inter-process communication (IPC).
- Process synchronization using semaphores.
- Child process management using waitpid().
- Workload distribution across multiple processes.

### 3. Multithreading
- Thread creation using the POSIX Threads library.
- Shared resource management.
- Thread synchronization using mutex locks.
- Race condition prevention mechanisms.
- Thread completion using pthread_join().

## Performance Analysis

- Execution time benchmarking.
- Sequential and parallel processing comparison.
- CPU resource utilization considerations.
- Synchronization and processing overhead analysis.
- Scalability evaluation using Amdahl's Law.

## Development Environment

- Windows 10
- Ubuntu 20.04 LTS
- Windows Subsystem for Linux (WSL2)
- C Programming Language
- GCC Compiler
- CLion IDE

## Skills Demonstrated

- Linux environment management
- Operating system fundamentals
- Process and thread management
- Shared memory management
- Concurrent and parallel programming
- System performance analysis
- Problem-solving and troubleshooting
- Technical documentation

## Project Documentation

This repository contains the academic project report, including algorithm explanations, implementation approaches, synchronization mechanisms, execution screenshots, performance comparisons, and technical analysis.
