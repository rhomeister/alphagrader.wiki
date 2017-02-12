# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in Ruby.

### Step 1: reading from `stdin`

The following program reads from `stdin` and puts each line in the `lines` array.

```Ruby
lines = []
$stdin.readlines.each do |line|
  lines << line
end

# do something with the lines array
```

### Step 2: Output to `stdout`

Use the `puts` function

```
puts 'hello world!'
```

### Step 3: Create a `run` script

```
#!/bin/sh
ruby program.rb
```