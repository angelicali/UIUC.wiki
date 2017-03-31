topics: threading, deadlock, dining philosophers, page tables, and pipes    
Things to review:   
  - threading
     - given code using mutex lock, spot problems/issues in code (spurious wakeup, etc.)
     - given (incorrect) barrier code, predict its behavior
     - given code using semaphore(s), figure out the correct initial value for semaphore
  - deadlock
     - identify Coffman condition given specific situations
     - draw resources allocation graph and identify deadlock
  - dining philosophers
     - given potential dining philosopher code, decide if there's deadlock
  - page tables
     - calculate bits needed for the offset given size of a page 
     - know the definition of TLB, dirty bit
  - pipe
     - know how to initialize and use a pipe
  - file
     - know how to use `fseek`(`SEEK_END`, `SEEK_SET`) `ftell`