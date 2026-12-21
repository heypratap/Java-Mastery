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

## Q2

Why is the JVM platform-dependent? Can a Windows x86-64 JVM run natively on Linux x86-64 or Windows ARM64?

### Answer

I wouldn’t expect the Windows x86-64 JVM to run natively on either machine. The reason is different in each case.

On Linux x86-64, the CPU understands the instructions, but the Windows launcher expects a Windows executable loader and Windows libraries. On Windows ARM64, the operating system family stays the same, but the CPU cannot directly execute the x86-64 instructions in the JVM.

The JVM specification is shared across platforms, and much of the source code can be shared too. For native execution, I’d install the appropriate JVM build on each machine and run the same compatible class file on both.

[Q2 notes and diagram](./Q2-JVM-Platform-Dependency.md)

## Q3


Why do modern JVMs often use both interpretation and compilation? Compare ahead-of-time native compilation, bytecode interpretation alone and interpretation with JIT compilation. Discuss portability, startup time, execution speed and runtime optimization.

### Answer

Java can run without a JIT. The reason many JVMs use both strategies is that they pay off at different times. An interpreter can start running bytecode immediately, while a JIT compiler spends time and memory generating native code for work that repeats often.

Ahead-of-time compilation moves that cost to the build and can give fast startup, but the resulting executable targets a specific platform. Both bytecode approaches keep the same class file portable. Interpretation alone avoids JIT memory costs, but repeated instruction handling can slow down long loops.

In our ten-million-iteration example, even though main runs once, the JVM can detect that the loop is hot. HotSpot can switch to compiled code during that same call and carry forward the current counter and sum. It saves the overhead of interpreting the same instructions repeatedly while preserving the calculation.

[Q3 notes and experiment](./Q3-Compiler-vs-Interpreter.md)
