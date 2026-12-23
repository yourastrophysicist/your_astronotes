---
title: "CPU, GPU and TPU as hardware for machine learning"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - hardware
  - GPU
---

# CPU, GPU and TPU as hardware for machine learning

> *A CPU does a few complex operations one after the other. A GPU does the same simple operation on many numbers at once, which is exactly what training a model needs.*

## The processors

| unit | name | built for | picture given in class |
| :--- | :--- | :--- | :--- |
| CPU | central processing unit | general serial work, low data density | one input, one output, then the next |
| GPU | graphics processing unit | the same operation on a whole array | many small cores on a two-dimensional grid, like an image |
| TPU | tensor processing unit | tensor operations of neural networks | the grid extended to a third dimension, for data cubes such as video |
| QPU | quantum processing unit | quantum algorithms | a change of paradigm, still experimental |

- A CPU contains an arithmetic unit, a control unit, cache and memory. Modern ones run a handful of threads in parallel.
- A GPU was designed to process images, and an image is a matrix. Training a model is made of matrix products, so the same hardware fits.
- IBM offers free access to small, noisy quantum processors of a few qubits. Outside the scope of the course.

## Why it matters

- The rise of machine learning since the 2000s followed the hardware and not only the algorithms ([[AI winters and the milestones from McCulloch and Pitts to deep networks]]).
- Libraries such as PyTorch and TensorFlow hide the difference. The same code runs on CPU or GPU, already parallelised ([[Linear regression in PyTorch, module, loss, optimiser and training loop]]).
- In the course the code is developed and tested in a CPU or GPU environment.
- The gain is bounded by the part of the code that stays serial ([[Parallel computing architectures and Amdahl scaling laws]]). Threads on one CPU share memory, while MPI distributes work over many machines ([[MPI distributed memory programming with mpi4py]]).

---

## Wikipedia definitions

- **Central processing unit**. The component of a computer that executes the instructions of a program. ([Wikipedia](https://en.wikipedia.org/wiki/Central_processing_unit))
- **Graphics processing unit**. A circuit designed for image processing whose parallel structure makes it efficient for algorithms that process large blocks of data. ([Wikipedia](https://en.wikipedia.org/wiki/Graphics_processing_unit))
- **Tensor Processing Unit**. An application-specific chip developed by Google to accelerate neural network computations. ([Wikipedia](https://en.wikipedia.org/wiki/Tensor_Processing_Unit))
- **Quantum computing**. Computation that uses quantum states such as superposition and entanglement. ([Wikipedia](https://en.wikipedia.org/wiki/Quantum_computing))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slides 8 to 9
- [[CloudVeneto HPC OpenStack infrastructure and remote clusters]]
- [[Computational complexity and speed]]
- **Verify**. The TPU is a Google chip. In class it was attributed to NVIDIA, and the "three-dimensional grid" is an image and not the real layout. The number of qubits of the free IBM machines.
