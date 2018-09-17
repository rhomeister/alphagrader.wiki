When you make a submission for Java there are special requirements that need to be follow.
1. You main class must be called `Main` (with capital 'M', as the standard requires)
2. You have to upload a zipped jar file called `program.jar`

## How to make a JAR file

If your main class is called Main, therefore your java program should be called `Main.java`. To compile it, you should do the following:

`javac Main.java`

Then, you have to create a JAR file with the created class that is called `program.jar`. For that, you should do the following:

`jar -cvf program.jar Main.class`

Alphagrader will require you to zip the JAR file, to do so, you can do the following:

`zip -r program.zip program.jar`

Now, you can upload the file `program.zip` on the submission page.
