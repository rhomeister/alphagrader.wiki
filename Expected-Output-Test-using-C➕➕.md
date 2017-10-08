# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in C++.

### Step 1: reading from `stdin`

The following program reads from stdin and puts each line in the lines vector.

```C++
#include <string>
#include <vector>
#include <iostream>

int main(int argc, char* argv[]) {
  std::string line;
  std::vector<std::string> lines;

  while(std::getline(std::cin, line)) {
    lines.push_back(line);
  }

  // do something with the lines array

  return 0; // don't forget to return 0!
}
```

### Step 2: Output to `stdout`

```
std::cout << "Hello World\n";
```

### Step 3: Create a `run` script

```
#!/bin/sh
g++ program.cpp -o program
./program
```

# Example

This example covers a submission to pass the Demo Calculator Assignment

```C
#include <string>
#include <vector>
#include <iostream>

int main(int argc, char* argv[]) {
  int a, b;

  std::cin >> a;
  std::cin >> b;

  std::cout << a + b;

  return 0;
}

```
