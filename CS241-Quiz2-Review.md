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

# Memory #
## Fragmentation #
**External**: unallocated heap memory is fragmented into smaller pieces.   
**Internal**: give a block larger than allocation size\
.