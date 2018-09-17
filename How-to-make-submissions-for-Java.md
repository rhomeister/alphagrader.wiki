When you make a submission for Java there are special requirements need to be follow than in other programming languages are not necessary.
1. You main class must be called Main (with capital 'M' as the standard requires)
2. You have to upload a jar file called 'program.jar'

## How to make a JAR file

If your main class is called Main, therefore your java program should be called 'Main.java'. To compile it, you should do the following:

javac Main.java

Then, you have to create a JAR file with the created class that is called 'program.jar'. For that, you should do the following:

jar -cvf program.jar Main.class

Alphagrader will require you to zip the JAR file, to do so on, you can do the following:

zip -r program.zip program.jar

