# Cache Behavior Lab: Analysis

**Cameron Oliver**

Test machine: Intel Xeon @ 2.30 GHz (2 cores), 48 KB L1d per core, 2 MB L2 per core, gcc 13.3.0 on Ubuntu 24.04. Each program was run 3 times, and the tables show the **median** time in milliseconds. Both functions returned the same sum at every size, so both implementations are correct.

## Section 1: Performance Measurements

Compiled with the default command `gcc cache_lab.c -o cache_lab` (no optimization flag, so gcc uses -O0).

| Matrix size | Row-major (ms) | Column-major (ms) | Ratio (col / row) |
|---|---|---|---|
| 1000 x 1000 | 2.03 | 2.79 | 1.37x |
| 2000 x 2000 | 8.09 | 12.82 | 1.58x |
| 4000 x 4000 | 32.12 | 73.29 | 2.28x |
| 8000 x 8000 | 146.39 | 390.69 | 2.67x |

The gap grows as the matrix gets bigger. At 1000 x 1000 the matrix is about 4 MB, so much of it still fits in the caches. At 8000 x 8000 it is 256 MB, much bigger than any cache, so column-major has to go to main memory over and over.

## Section 2: Optimization Level Comparison

| Size | -O0 row | -O0 col | -O0 ratio | -O2 row | -O2 col | -O2 ratio | -O3 row | -O3 col | -O3 ratio |
|---|---|---|---|---|---|---|---|---|---|
| 1000 | 1.91 | 2.85 | 1.49x | 0.45 | 0.91 | 2.02x | 0.89 | 0.94 | 1.06x |
| 2000 | 7.46 | 12.39 | 1.66x | 1.72 | 5.82 | 3.38x | 1.64 | 5.72 | 3.49x |
| 4000 | 30.91 | 75.03 | 2.43x | 12.70 | 89.03 | 7.01x | 8.07 | 89.09 | 11.04x |
| 8000 | 126.91 | 370.24 | 2.92x | 51.31 | 477.88 | 9.31x | 34.58 | 480.19 | 13.89x |

**Does -O3 eliminate the gap? No, it makes it bigger.** Optimization made row-major about 3.5x faster (127 ms down to 35 ms at 8000), because the compiler removed extra instructions and at -O3 used SIMD to add several neighboring ints at once. Column-major barely changed, and even got a little slower, because its speed is limited by waiting on memory, not by the number of instructions, so trimming instructions does not help it. (The 1000 x 1000 result at -O3 is mostly timing noise, since these runs are under 1 ms and `clock()` is not precise at that scale.)

## Section 3: Assembly Analysis

Both functions compiled in Compiler Explorer with **x86-64 gcc 13.2, -O2**.

**Row-major:**

![Row-major assembly at -O2](https://lh3.googleusercontent.com/d/1fYHx7Ndw2nJG1Z22A3gR1lQdtM5o3l4q)

**Column-major:**

![Column-major assembly at -O2](https://lh3.googleusercontent.com/d/1ZBcT4WSV64kg0StBPz-1sI567SmQb0wg)

The two outputs are almost the same: both are about 20 instructions with two nested loops, using the same `movsx` (load an int), `add`, `cmp`, and `jne` pattern. The only real difference is in the inner loop. Row-major loads the row pointer once per row and then steps through memory 4 bytes at a time (`add rax, 4`). Column-major has to load a different row pointer on every iteration (`mov rcx, QWORD PTR [rax]`, then `add rax, 8`) and then read the int at offset `rsi` inside that row. That is just one extra load per element, which cannot explain a 9x to 14x slowdown. Since the instructions are nearly identical but the speed is not, the difference has to come from the memory system, specifically how well each pattern uses the CPU cache, not from the code the compiler generates.

## Section 4: Cache Behavior Explanation

C stores 2D arrays in **row-major order**, which means all the elements of row 0 sit next to each other in memory, followed by row 1, and so on. In this lab each row is its own `malloc` block of `size` ints, so every row is contiguous, while different rows can be far apart in memory. When the CPU needs a value that is not in the cache, it does not fetch just those 4 bytes. It fetches a whole **cache line**, which is 64 bytes on x86, or 16 ints. In **row-major traversal**, the inner loop walks across one row, so the next 15 ints are already in the cache line the CPU just loaded. That means only about 1 in 16 accesses is a miss, and the other 15 are fast L1 hits. The access pattern is also a simple forward stride, so the hardware prefetcher can predict it and load the next lines before they are needed. That is why row-major speeds up so much with optimization: once the extra instructions are gone, the loop runs close to the speed of memory bandwidth.

In **column-major traversal**, every step of the inner loop jumps to a different row, which is a different 64-byte cache line, often in a different memory page. The CPU fetches a full 64-byte line but uses only 4 bytes of it. With an 8000 x 8000 matrix, one column touches 8000 different lines (about 512 KB), so by the time the loop comes back for column `j+1`, many of those lines have already been evicted from the 48 KB L1 cache. Nearly every access becomes a cache miss that has to go to L2, L3, or main memory, and each of those costs many times more than an L1 hit. Jumping between pages also causes more TLB misses.

The **compiler cannot fix this** because the problem is not in the instructions, it is in the order the program asks for memory. To fix it, GCC would have to swap the two loops (loop interchange) or reorganize the data in memory. It does not do that here at -O2 or -O3, because through the `int**` pointers it cannot prove the swap is safe and worth it, and compilers never change how data is laid out in memory. The programmer has to choose the access pattern.

**Connection to my final project:** My final project is a particle simulation in C, where I compared a baseline array of structs (AoS) with an optimized struct of arrays (SoA) version. Using SoA, each field like `x`, `y`, `vx`, and `vy` is stored in its own contiguous array, so the update loop reads memory in order, the same way row-major does, and uses every byte of each cache line. I also process particles in tiles small enough to stay in L1 and L2, and loop over the innermost data in order so the compiler can use SIMD. This lab showed me why those choices matter, since the same math can be several times slower if the memory access pattern is wrong.
