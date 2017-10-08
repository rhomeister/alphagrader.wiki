# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in C.

### Step 1: reading from `stdin`

The following program reads three integers from stdin and puts them in the `a`, `b` and `c` variables.

```C
#include <stdlib.h> //Standard library
#include <stdio.h> //Standard input / output

int main() {
    int a = 0;
    int b = 0;
    int c = 0;
    scanf("%i%*c", &a);
    scanf("%i%*c", &b);
    scanf("%i%*c", &c);

    return 0;
}
```

### Step 2: Output to `stdout`

```
printf("Hello world\n");
```

### Step 3: Create a `run` script

```
#!/bin/sh
gcc program.c -o program
./program
```
# Example

This example covers a submission to pass the Demo Calculator Assignment

```C
#include <stdlib.h> //Standard library
#include <stdio.h> //Standard input / output

int main() {
    int a = 0;
    int b = 0;

    scanf("%i%*c", &a);
    scanf("%i%*c", &b);

    int result = a + b;

    printf("%i", result);

    return 0;
}
```