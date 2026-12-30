# Kernel Review

To pracitce with gpu's, its good to first use CPU, then on GPU.
This practice is a decent manner to conincide expectations and 
logic. CPU and GPU funciton should take in the same input x, and
generate the same output. 

For example, practice vector addition and matrix multiplication.

# Compiling 

using nvcc to compile,
`nvcc -o [desired_binary_file_name] [target_c_file]`.

To run, use `./[desired_binary_file_name]`.

# Hardware Mapping

CUDA cores handle threads
Streaming Multiprocessors (SMs) handle blocks (typically multiple blocks per SM depending on resources required)
Grids are mapped to the entire GPU since they are the highest level of the hierarchy

# Memory Model

Registers & Local Memory
Shared Memory ⇒ allows threads within a block to communicate
L2 cache. acts as buffer between cores/registers and global mem. also is a shared memory across SMs
L2 cache and Shared/L1 cache both use the same circuitry as SRAM so they run at about the same speed. L2 cache is bigger and gives
Speed: While both use SRAM, L2 is generally slower than L1. This is not due to the underlying technology, but rather due to:
Size: L2 is larger, which increases access time.
Shared nature: L2 is shared among all SMs, requiring more complex access mechanisms.
Physical location: L2 is typically further from the compute units than L1.
Global Memory ⇒ Stores data copies to and from Host. Everything on device can access Global mem
Host ⇒ 16/32/64GB DRAM depending on your rig (those 4 RAM sticks on the motherboard)
Arrays too big to fit into the Register will spill into local memory. our goal is to make sure this doesn’t happen because we want to keep our program running as fast as possible

# what is RAM

Random refers to the nature of instantly getting information from a given random index (without relying on having to index anything else). we are provided with an abstraction that seems like memory is a giant line but on chip its actually layed out as a grid (circuitry takes care of things here)


Efficient Matrix Tranpose Nvidia Blog Post: https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/


