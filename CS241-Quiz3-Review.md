# Threads #
### Thread's Stack ###
Located in the heap or stack.   
### Race Condition[*](http://stackoverflow.com/questions/34510/what-is-a-race-condition) ###
When multiple threads are "racing" to access/change shared data.
# Synchronization #


## Synchronization Primitives/Methods/Solutions ##
**Atomic Operation**: An uninterruptible operation  
**Mutex**: A lock that provides mutual exclusion.     
**Semaphore**: A counter that we can `post` and `wait`. Place Ordering on scheduling of threads. (Producer/Consumer Problem)   
**Condition Variable**: Allows threads to sleep until someone wakes them up. Used with a mutex and a loop.   
**Barrier**: Allows threads to wait for each other at every level.