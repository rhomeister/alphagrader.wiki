# Introduction

This page explains how to set up your submission to pass the [Expected Output Test](https://github.com/rhomeister/alphagrader/wiki/Expected-Output-Test) if your program is written in Java.

### Step 1: reading from `stdin`

The following program reads from `stdin` and puts each line in the `lines` array. Note that the `Scanner` class also has lots of useful functions to read individual integers and characters, such as `nextInt()`. See [here](http://docs.oracle.com/javase/7/docs/api/java/util/Scanner.html) for details.

```Java
import java.util.Scanner;
import java.util.ArrayList;
import java.util.List;

class Main {
  public static void main(String[] args) {
    List<String> lines = new ArrayList<String>();
    Scanner stdin = new Scanner(System.in);
    while(stdin.hasNextLine()) {
      lines.add(stdin.nextLine());
    }
    stdin.close();

    // do something with the lines array
  }
}
```

### Step 2: Output to `stdout`

Use the `System.out.println()` function

```
System.out.println("Hello world!");
```

### Step 3: Create a `run` script
Create a JAR file with all the dependencies for your project.

```
#!/bin/sh
java -jar myjar.jar
```