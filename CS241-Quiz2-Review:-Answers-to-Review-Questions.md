# Processes
What is the difference between execs with a p and without a p? How do you pass in command line arguments to `execl*`? How about `execv*`? What should be the first command line argument by convention?
---
With a `p`: They'll use the env variable **PATH** to look for the executable.   
With a `l`: Arguments are individually passed in the parameter list.   
With a `v`: Arguments are passed in as an arrays of pointers.   
[(More about different versions of exec)](http://stackoverflow.com/questions/5769734/what-are-the-different-versions-of-exec-used-for-in-c)   
First argument: the filename of the file being executed.

How do you know if `exec` or `fork` failed?
---
They'll return -1.

What is the `int *status` pointer passed into wait? When does wait fail?
---
`wait` stores status information in it.   
`wait` fails when there's no more unwaited-for children or when the process specified by pid is not found.    

What are some differences between `SIGKILL`, `SIGSTOP`, `SIGCONT`, `SIGINT`? What are the default behaviors? Which ones can you set up a signal handler for?
---
See [wikibook](https://github.com/angrave/SystemProgramming/wiki/Process-Control%2C-Part-1%3A-Wait-macros%2C-using-signals#whats-a-signal)   
p.s. all information available on `man 7 signal`   
p.p.s. `/word` can search for 'word' in the current page   
p.p.s. if forgot which section something's in: `man -k signal`

What signal is sent when you press `CTRL-C`?
---
SIGINT   
My terminal is anchored to PID = 1337 and has just become unresponsive. Write me the terminal command and the C code to send `SIGQUIT` to it.
---
`kill -3 1337`
`kill(1337,SIGQUIT);`

Can one process alter another processes memory through normal means? Why?
---
NO. Each process gets its own address space.

Where is the heap, stack, data, and text segment? Which segments can you write to? What are invalid memory addresses?
---
See [wikibook](https://github.com/angrave/SystemProgramming/wiki/Processes%2C-Part-1%3A-Introduction#memory-layout)   
You can write to heap, stack, data segments.  
If you try to read from invalid memory addresses: segfault.  

Code me up a fork bomb in C (please don't run it).
---
`while(1) fork();`   

What is an orphan? How does it become a zombie? How do I be a good parent?
---
**Orphan**: Children finishes after the parent exits. Children will be assigned to `init`(process with pid 1) and become orphans.   
**Zombie**: Children finishes before the parent exits(if nobody waited for them).   
Good parent: Wait for children. 

Don't you hate it when your parents tell you that you can't do something? Write me a program that sends `SIGSTOP` to your parent.
---
`kill(getppid(),SIGSTOP);`  

Write a function that fork exec waits an executable, and using the wait macros tells me if the process exited normally or if it was signaled. If the process exited normally, then print that with the return value. If not, then print the signal number that caused the process to terminate.
---
...

# Memory [*](https://github.com/angelicali/UIUC/wiki/CS241-Quiz2-Review#memory-allocation)#
