# What does this do?

An Expected Output Test checks that your program is behaving correctly: it provides some input to your program and checks that the output is correct. 

For example, if the purpose of your program is to add two numbers, the teacher can setup the following example tests:

Input | Expected Output
------| --------------
`1 1`   | `2`
`-1 -1` | `-2`
`1000 1000` | `2000`

## General instructions
_Or: How do I make my program pass a test?_

**IMPORTANT**

The general instructions below explain how Alphagrader runs your program. These are slightly different for each programming language. At the [bottom of the page](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test#instructions-for-specific-programming-languages) you can find links to specific instructions for a couple of programming languages.

### Step 1: reading from `stdin`

Your program should take zero (0) parameters and read all input from the keyboard, also called `stdin`.  **It should not read any input from a file.**

To test your program, you can run it in a terminal using the following command:

`my_program < [problem_input_file]`

This feeds the contents of the file `problem_input_file` into your program via `stdin`.

### Step 2: Output to `stdout`

This part is easy: your program should print all its output to `stdout`, which is the standard terminal.

### Step 3: Create a `run` script

Alphagrader needs to know how to run your program. To do this, it looks for a script called `run`, and executes

`run < [problem_input]`

The contents of this script depend on the programming language you use. Below are examples for a couple of programming languages.


## Instructions for specific programming languages

- [Ruby](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test-using-Ruby)
- [Python](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test-using-Python)
- [Java](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test-using-Java)
- [C](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test-using-C)
- [C++](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test-using-C%E2%9E%95%E2%9E%95)
- [Javascript](https://github.com/rhomeister/alphagrader/wiki/Javascript)

