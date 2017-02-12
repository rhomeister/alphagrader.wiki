# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in Python.

### Step 1: reading from `stdin`

The following program reads from `stdin` and puts every line into the `lines` array.

```Python
import fileinput

lines = []
for line in fileinput.input():
    lines.append(line)

# do something with the lines array
```

### Step 2: Output to `stdout`

Use the `print` function. The parentheses are required in Python version 3.x.

```
print('hello world')
```

### Step 3: Create a `run` script

For Python version 2.x

```
#!/bin/sh
python2 program.py
```

For Python version 3.x

```
#!/bin/sh
python3 program.py
```