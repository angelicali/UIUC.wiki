# Memory Allocation
[See the second answer here for more details](http://stackoverflow.com/questions/8385322/difference-between-static-memory-allocation-and-dynamic-memory-allocation)
## Dynamic Memory Allocation
Allocate memory on the heap using `malloc()` and its family.
## Automatic Memory Allocation
Allocate memory on the call stack for automatic variables when you enter a new scope.
## Static Memory Allocation
Allocate memory at compile time (in contrast to at run time).

# Answers to [Wiki Review Questions](https://github.com/angrave/SystemProgramming/wiki/C-Programming,-Review-Questions)

* What does the following print out
```C
int main(){
    fprintf(stderr, "Hello ");
    fprintf(stdout, "It's a small ");
    fprintf(stderr, "World\n");
    fprintf(stdout, "place\n");
    return 0;
}
```
A:
```
Hello World
It's a small place
```
Note that
```C
int main(){
    fprintf(stderr, "Hello ");
    fprintf(stdout, "It's a small ");
    fprintf(stderr, "World\n");
    fprintf(stdout, "place\n");
    return 0;
}
```
will print out
```
Hello It's a small place
World
```
because the `stdout` stream is buffered, it will only print out what's in the buffer after it reaches a new line or when `fflush(stdout)` is called.  

---
* What are the differences between the following two declarations? What does `sizeof` return for one of them?
```C
char arr[] = "bhuvan";
char *ptr = "another one";
```
A:
`arr` is created on the stack
`arr`'s content can be modified, `ptr`'s can't.
`arr` cannot be reassigned, `ptr` can point to something else.
`sizeof(arr)` returns 7 bytes(6 chars + '\0'), `sizeof(ptr)` returns the size of a pointer(4 or 8).

---
* What is a string in c?
* Code up a simple `my_strcmp`. How about `my_strcat`, `my_strcpy`, or `my_strdup`? Bonus: Code the functions while only going through the strings _once_.
* What should the following usually return?
```C
int *ptr;
sizeof(ptr);
sizeof(*ptr);
```
* What is `malloc`? How is it different than `calloc`. Once memory is `malloc`ed how can I use `realloc`?
* What is the `&` operator? How about `*`?
* Pointer Arithmetic. Assume the following addresses. What are the following shifts?
```C
char** ptr = malloc(10); //0x100
ptr[0] = malloc(20); //0x200
ptr[1] = malloc(20); //0x300
```
     * `ptr + 2`
     * `ptr + 4`
     * `ptr[0] + 4`
     * `ptr[1] + 2000`
     * `*((int)(ptr + 1)) + 3`
* How do we prevent double free errors?
* What is the printf specifier to print a string, `int`, or `char`?
* Is the following code valid? If so, why? Where is `output` located?
```C
char *foo(int var){
    static char output[20];
    snprintf(output, 20, "%d", var);
    return output;
}
```
* Write a function that accepts a string and opens that file prints out the file 40 bytes at a time but every other print reverses the string (try using POSIX API for this).
* What are some differences between the POSIX filedescriptor model and C's `FILE*` (ie what function calls are used and which is buffered)? Does POSIX use C's `FILE*` internally or vice versa?