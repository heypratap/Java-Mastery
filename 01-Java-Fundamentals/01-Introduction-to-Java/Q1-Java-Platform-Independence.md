# Q1. Why is Java platform-independent?

**Java fundamentals · SDE-1 interview preparation**  
[Jump to the spoken interview answer](./Interview-Questions.md#q1)

## 1. What is platform independence?

Imagine compiling a program on Windows and sending it to a friend who runs Linux. What should you send? For a simple, self-contained Java class, you can send the compiled `Main.class` file. Your friend can run it with a compatible Java runtime without compiling the source again.

That is the idea behind **Write Once, Run Anywhere (WORA)**. The compiled bytecode stays the same. Each machine provides a runtime that knows how to execute it.

## 2. What is a platform?

Two parts of a platform matter most when running a native program.

- The **processor architecture** determines which machine instructions the CPU understands.
- The **operating system** determines how to load an executable and how programs access services such as files, threads and memory.

| Machine | Operating system | Processor architecture |
| --- | --- | --- |
| A | Windows | x86-64 |
| B | Linux | x86-64 |
| C | Linux | ARM64 |
| D | macOS | ARM64 |

Compare A and B. Their CPUs understand the same instruction set, but their operating systems load different executable formats. Now compare B and C. They both run Linux, but a native program built for one CPU generally needs a different build for the other.

## 3. Why does platform dependency exist?

A typical C++ build compiles source files into object files. A linker combines those files and references to required libraries into a native executable. The build targets a particular operating system and processor architecture.

![Native builds for Windows, Linux and macOS](./Diagrams/q1-native-builds.png)

| Operating system | Common executable format |
| --- | --- |
| Windows | PE (Portable Executable) |
| Linux | ELF (Executable and Linkable Format) |
| macOS | Mach-O |

A Windows executable expects a loader that understands PE and may call functions supplied by Windows libraries. A standard Linux environment generally cannot run it directly, even on the same processor. The source code may still be portable enough to compile for Linux.

## 4. How does Java solve this problem?

The Java compiler, `javac`, targets a virtual machine. It produces **bytecode**, a set of instructions defined by the Java Virtual Machine (JVM) specification.

The JVM implementation on each machine handles the details of the local operating system and CPU. That division of work lets developers distribute one compiled version of a portable Java application.

## 5. What is bytecode?

A `.class` file contains bytecode for methods along with information about the class, its fields and the other classes it uses. One source file can produce several class files.

Save this example as `Main.java`.

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int sum = a + b;
        System.out.println(sum);
    }
}
```

Compile it, run it and inspect the instructions with the JDK tools.

```bash
javac Main.java
java Main
javap -c Main
```

The program prints `30`. In the output from `javap`, look for the following sequence inside `main`. The exact output can vary by compiler.

```text
0: bipush        10
2: istore_1
3: bipush        20
5: istore_2
6: iload_1
7: iload_2
8: iadd
9: istore_3
```

| Instruction | What happens |
| --- | --- |
| `bipush 10` | Pushes the integer 10 onto the operand stack |
| `istore_1` | Moves that value from the stack into local variable slot 1 |
| `iload_1`, `iload_2` | Push the two values back onto the stack |
| `iadd` | Pops both values, adds them and pushes 30 |
| `istore_3` | Stores 30 in the slot for `sum` |

The single source line `int sum = a + b;` takes four instructions in this example. That is why an interpreter executes bytecode **instruction by instruction**.

## 6. What is the JVM?

The JVM specification defines an abstract machine. An implementation such as HotSpot provides the software that runs Java bytecode on a particular platform.

![How a JVM executes bytecode](./Diagrams/q1-jvm.png)

This diagram groups the main responsibilities of a typical JVM. The operating system provides services such as memory allocation and thread scheduling throughout execution.

## 7. How does the JVM execute bytecode?

When you run `java Main`, the Java launcher starts a JVM and asks it to run the application.

### Loading, linking and initialization

![Class loading, linking and initialization](./Diagrams/q1-loading.png)

1. **Loading** brings the class definition into the JVM.
2. **Linking** includes verification, preparation and resolution. Verification checks rules such as operand types and valid control flow. Preparation creates static fields and gives them default values. Resolution connects symbolic references to actual classes, fields and methods. It can happen early or when a reference is first used.
3. **Initialization** runs the required static initializers before the launcher invokes `main`.
4. **Execution** begins with `main`. Other classes may load as the program uses them.

### Runtime memory

| Area | What it holds |
| --- | --- |
| Heap | Objects and arrays shared across threads |
| JVM stack | Each thread’s method frames, including local variables and operand stacks |
| Method area | Class information, runtime constant pools and method code |
| Program counter | Each thread’s current JVM instruction when running a non-native method |
| Native method stacks | Support for native methods where the JVM uses these stacks |

The garbage collector reclaims heap memory from unreachable objects. Collection can happen while an application runs.

## 8. What does the interpreter do?

An interpreter reads a bytecode instruction and performs its operation. It can start executing a method before the JVM has compiled that method into native code.

Consider this loop inside a method.

```java
int sum = 0;
for (int i = 0; i < 10_000; i++) {
    sum += i;
}
System.out.println(sum);
```

The loop adds the numbers from 0 through 9,999 and prints `49995000`. If the JVM interprets the entire loop, it repeatedly processes the instructions for comparison, addition and branching. That repeated work is one reason a JVM may compile a frequently executed loop.

## 9. What does the JIT compiler do?

The **Just-In-Time (JIT) compiler** translates selected bytecode into native machine code while the program runs. A JVM such as HotSpot collects information about methods and loops as they execute. Frequently executed sections are often called *hot spots*.

![How runtime profiling guides JIT compilation](./Diagrams/q1-jit.png)

The compiler may inline small methods, simplify loops or remove work that cannot affect the result. If an optimization relies on an assumption that later becomes false, the JVM can switch back to less optimized execution. This is called **deoptimization**.

| Feature | Interpreter | JIT compiler |
| --- | --- | --- |
| Main job | Executes individual bytecode instructions | Generates native code for selected methods or loops |
| Startup | Can begin immediately | Compilation takes time and CPU resources |
| Repeated work | Repeats instruction handling | Generated code can be reused |
| Optimization | Limited | Can use runtime profiling information |

### Why performance may change after warm-up

![Illustrative execution time with and without JIT compilation](./Diagrams/q1-warmup.png)

The flat line represents interpretation alone. The falling line illustrates a possible warm-up pattern with JIT compilation. The brief rise shows potential compilation overhead. **These values are hypothetical.** A real JVM can compile in the background, and a short program may finish before compilation helps.

## 10. How does Java achieve platform independence?

The key distinction is **what travels between machines**. The class file travels. Each machine supplies its own compatible JVM and Java libraries.

![One class file runs on three platforms](./Diagrams/q1-portability.png)

The Java compiler produces the same portable artifact for all three destinations. If a JIT compiler generates native code, that work happens locally on the machine running the program.

## 11. Practical example — Compile on Windows and run on Linux

Use the `Main.java` example from section 5. Open a terminal in the directory containing the file.

**On Windows**, compile the program once.

```bash
javac Main.java
```

Copy the resulting `Main.class` file to an empty directory on Linux. This example uses only the standard Java libraries, so no other application files are needed.

**On Linux**, open a terminal in that directory and run the compiled class.

```bash
java -cp . Main
```

The `-cp .` option tells Java to look in the current directory. Use the class name `Main` without the file extension.

![Compile on Windows and run on Linux](./Diagrams/q1-transfer.png)

The Linux machine needs a compatible Java runtime. It does not need `javac` for this step. Copying the source and recompiling it on Linux would miss the point of this experiment.

## 12. Is Java completely platform-independent?

Portable bytecode still depends on a suitable runtime and the resources the program uses.

| Possible problem | What to check |
| --- | --- |
| Older runtime rejects a newer class file | Check the target Java version. For Java 17, a supporting JDK can compile with `javac --release 17 Main.java`. |
| A hard-coded Windows path fails on Linux | Build paths with `Path` and choose a directory available on the current system. |
| A native library cannot load | Supply a build of the library for the target OS and CPU. |
| A shell command is missing | Prefer a standard Java API when one is available. |
| An application dependency is missing | Include the required classes or JARs on the classpath. |

For example, a fixed path such as `C:\Users\Pratap\file.txt` assumes a specific computer and user account. This Java 11+ example builds a path relative to the current user's home directory.

```java
import java.nio.file.Path;

public class HomePath {
    public static void main(String[] args) {
        Path file = Path.of(System.getProperty("user.home"), "file.txt");
        System.out.println(file);
    }
}
```

The printed path can differ between systems. The program still follows the same rule on each machine.

## 13. C++ and Java portability compared

| Question | Typical native C++ build | Typical Java build |
| --- | --- | --- |
| What does the developer distribute? | Native executable and dependencies | Class files or a JAR and dependencies |
| What does the compiler target? | A particular OS and CPU combination | A JVM class file version |
| What runs the program? | The OS loads the executable and the CPU runs it | A compatible JVM executes the bytecode |
| What changes when moving to another OS? | Usually the native build | Usually the installed Java runtime |
| What can be portable? | Source code | Source code and compiled bytecode |

## 14. Interview takeaways

- **What makes Java portable?** A standard bytecode format and compatible JVM implementations on different platforms.
- **Which file moves from Windows to Linux?** For this example, only `Main.class`.
- **What does each compiler do?** `javac` compiles source into bytecode. A JIT compiler can translate selected bytecode into native code at runtime.
- **Is JIT required for portability?** No. A JVM can interpret bytecode without a JIT compiler.
- **What can break portability?** An incompatible runtime, missing dependencies or assumptions about the operating system.

[Practice the spoken answer for Question 1](./Interview-Questions.md#q1)

[Topic index](./README.md)
