# Processes #
- Processes are **isolated** (i.e. CAN'T communicate with each other)   

## Memory Layout / Address Space [*](https://github.com/angrave/SystemProgramming/wiki/Processes%2C-Part-1%3A-Introduction#memory-layout) ##
- **Stack**
- **Heap**
- **Data Segment** Stores all your globals. Writable.
- **Text Segment** Stores your code. The only executable section.   

## Fork, Exec, Wait ##
### Child processes #
**Orphan**: Children finishes after the parent exits. Children will be assigned to `init`(process with pid 1) and become orphans.   
**Zombie**: Children finishes before the parent exits(if nobody waited for them).

# Memory Allocation #
## Placement Strategy #
**Best Fit** O(n); high external fragmentation   
**Worst Fit** O(n); bad for large allocations   
**First Fit** average O(1)  

**Buddy Allocator** fast(easy coalescing, like the game 2048); high internal fragmentation   
**Slab Allocator/Memory Pool** fixed size blocks   

**Natural Alignment**[*](https://www.quora.com/What-is-natural-alignment-Why-should-a-generic-pointer-be-aligned) when an object is aligned to its size. (A memory address A is said to be *n-byte aligned* when n is a power-of-2 and A is a multiple of n)   
**Boundary Tags** allows constant time coalescing

## Fragmentation #
**External**: unallocated heap memory is fragmented into smaller pieces.   
**Internal**: give a block larger than allocation size.