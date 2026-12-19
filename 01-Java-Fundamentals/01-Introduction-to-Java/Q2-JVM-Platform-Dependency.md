# Q2. Why is the JVM platform-dependent?

**SDE-1 interview practice · Java fundamentals**

Can a Windows x86-64 JVM run natively if we copy it to Linux x86-64 or Windows ARM64?

**Neither destination can run that build natively.** The same Java bytecode can run on both with the appropriate runtime.

![Two reasons the Windows x86-64 JVM needs a different native build](./Diagrams/q2-jvm-platform.png)

## What changes in each scenario?

| Destination | What stays the same | Why the original build cannot run natively |
| --- | --- | --- |
| Linux x86-64 | CPU instruction set | The Windows launcher uses the PE executable format and depends on Windows APIs. Linux normally loads ELF programs and provides different system interfaces. |
| Windows ARM64 | OS family | The JVM contains x86-64 machine instructions. An ARM64 CPU uses a different instruction set. Emulation can translate instructions, but that is a different execution path. |

## Why a shared JVM design still needs native builds

The JVM specification defines how bytecode behaves. A project such as HotSpot can share much of its source code across platforms. Its compiled native components must still work with each target operating system and CPU.

For example, the runtime asks the operating system for memory and threads. Its interpreter is itself compiled for a target CPU. A JIT compiler also needs to generate machine instructions for the execution target.

Even a JVM with the JIT disabled still needs a compatible interpreter and OS interfaces. Processor speed affects how fast the program runs. The instruction set determines which machine instructions the processor can execute directly.

[Practice the spoken answer](./Interview-Questions.md#q2) · [Topic index](./README.md)
