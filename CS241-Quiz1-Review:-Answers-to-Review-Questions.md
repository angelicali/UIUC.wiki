
# Answers to [Wiki Review Questions](https://github.com/angrave/SystemProgramming/wiki/C-Programming,-Review-Questions)

What does the following print out
---
```C
int main(){
    fprintf(stderr, "Hello ");
    fprintf(stdout, "It's a small ");
    fprintf(stderr, "World\n");
    fprintf(stdout, "place\n");
    return 0;
}
```
It'll print out
```
Hello World
It's a small place
```
Note that
```C
int main(){
    fprintf(stderr, "Hello ");
    fprintf(stdout, "It's a small \n");
    fprintf(stderr, "World\n");
    fprintf(stdout, "place\n");
    return 0;
}
```
will print out
```
Hello It's a small
World
place
```
because the `stdout` stream is buffered, it will only print out what's in the buffer after it reaches a new line or when `fflush(stdout)` is called.  


What are the differences between the following two declarations? What does `sizeof` return for one of them?
---
```C
char arr[] = "bhuvan";
char *ptr = "another one";
```    
`"bhuvan"` is on the stack, `"another one"` is in the data or code segment.  
`arr`'s content can be modified, `ptr`'s can't.  
`arr` cannot be reassigned, `ptr` can point to something else.  
`sizeof(arr)` returns 7 bytes(6 chars + '\0'), `sizeof(ptr)` returns the size of a pointer(4 or 8).  

What is a string in c?  
--- 
Null terminated char array.

Code up a simple `my_strcmp`. How about `my_strcat`, `my_strcpy`, or `my_strdup`? Bonus: Code the functions while only going through the strings _once_.  
---
...  
What should the following usually return?
---
```C
int *ptr;
sizeof(ptr); //8
sizeof(*ptr); //4
```

What is `malloc`? How is it different than `calloc`. Once memory is `malloc`ed how can I use `realloc`?   
--- 
`calloc` also sets the memory to zero.  
`void *realloc(void *ptr, size_t size);`  


What is the `&` operator? How about `*`?  
---
`&i` returns the address of i.   
`*ptr` returns the value `ptr` points to.   

Pointer Arithmetic. Assume the following addresses. What are the following shifts?
---
```C
char** ptr = malloc(10); //0x100
ptr[0] = malloc(20); //0x200
ptr[1] = malloc(20); //0x300
```
* `ptr + 2` 0x100 + 8*2 = 0x110
* `ptr + 4` 0x100 + 8*4 = 0x120
* `ptr[0] + 4` 0x200 + 1*4 = 0x204
* `ptr[1] + 2000` 2000>20
* `*((int)(ptr + 1)) + 3` ???

How do we prevent double free errors?
---
```C
free(ptr);
ptr=NULL;
```
What is the printf specifier to print a string, `int`, or `char`?
---
int: `%d`   
char: `%c`

Is the following code valid? If so, why? Where is `output` located?
---
```C
char *foo(int var){
    static char output[20];
    snprintf(output, 20, "%d", var);
    return output;
}
```
Yes, static variables are in the static memory, so it will exist outside the function as well.

Write a function that accepts a string and opens that file prints out the file 40 bytes at a time but every other print reverses the string (try using POSIX API for this).
---
See [Piazza](https://piazza.com/class/ixno44ysm6i2u0?cid=826)

What are some differences between the POSIX filedescriptor model and C's `FILE*` (ie what function calls are used and which is buffered)? Does POSIX use C's `FILE*` internally or vice versa?
---
See [stackoverflow](http://stackoverflow.com/questions/2423628/whats-the-difference-between-a-file-descriptor-and-file-pointer) for more details.

`FILE*` is buffered, filedescriptor is not.   
System calls (e.g. `open()`, `read()`) -> filedescriptor   
Standard C functions (e.g. `fopen()`, `fread()`) -> `FILE*`   