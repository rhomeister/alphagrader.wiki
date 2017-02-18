# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in Javascript.

### Step 1: reading from `stdin`

The following program reads from `stdin` and outputs each line to stdout.

```Javascript
var readline = require('readline');
var rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  terminal: false
});

rl.on('line', function(line){
    console.log(line);
})
```

### Step 2: Output to `stdout`

Use the `console.log()` function

```Javascript
console.log('hello world!');
```

### Step 3: Create a `run` script

```
#!/bin/sh
node my_program.js
```