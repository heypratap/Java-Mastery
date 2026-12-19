# Java fundamentals · Interview questions

[Topic index](./README.md)

## Q1

Why is Java platform-independent? If you compile a Java program on Windows, how can you run it on Linux? Walk me through what happens behind the scenes.

### Answer

Java is platform-independent because its compiler, `javac`, produces bytecode that any compatible Java Virtual Machine can execute.

For example, if I compile `Main.java` on Windows, I get a file called `Main.class`. For a simple program that uses only the standard Java libraries, I can copy that file to Linux and run it with `java Main`. I don’t need to copy the source code or compile it again.

That works because both JVMs understand the same bytecode instructions. Each JVM implementation handles the details of its own operating system and processor.

When I start the program, the JVM loads and verifies the class, initializes it and invokes the `main` method. A typical JVM can interpret the bytecode and use a Just-In-Time compiler to turn frequently executed methods or loops into native machine code.

So the bytecode stays the same across machines, while each platform provides its own compatible runtime. That’s what Java means by **Write Once, Run Anywhere**.

[Q1 notes and diagrams](./Q1-Java-Platform-Independence.md)
