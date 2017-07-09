# threading #
  - possible errors in thread code:
     - free memory used by thread before it finishes
  - possible errors in mutex_lock code:
     - spurious wakeup
     - cv needs to be used with mutex
  - barrier implementation
     - make sure ALL threads can go through when the nth thread arrives
  - semaphores
     - semaphore with initial value 1 can be used as mutex
# deadlock #
  - identify Coffman condition (not satisfied) given specific situations
     - Circular Wait, Mutual Exclusion, Hold and Wait, No Pre-emption
  - draw resources allocation graph and identify deadlock
     - ALL processes blocked are deadlocked (not just the ones in cycle)
  - dining philosophers
     - given potential dining philosopher solution, decide if there's deadlock
# page tables #
  - calculate bits needed for the offset given size of a page 
  - terms:
     - TLB
     - dirty bit, read only bit
# pipe #
  - know how to initialize and use a pipe
# files #
  - `fseek`: set position
     - `SEEK_SET`, `SEEK_CUR`, `SEEK_END`
  - `ftell`: get position