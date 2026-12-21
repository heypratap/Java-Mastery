# Q3. Why combine interpretation and compilation?

[Topic index](./README.md) · [Spoken answer](./Interview-Questions.md#q3) · [Run the example](./Practice/Main.java)

## 1. Separate the build from execution

The word *compiler* can refer to two different steps in a typical Java workflow.

| Component | Input | What it does |
| --- | --- | --- |
| Java compiler (javac) | Java source | Writes portable bytecode into class files before execution |
| Interpreter | Bytecode | Performs each instruction using the JVM’s own native routines |
| Just-in-time compiler (JIT) | Selected bytecode and runtime profiles | Produces native code that the process can reuse |

The CPU always executes native instructions. During interpretation it runs the interpreter’s own instructions. After JIT compilation it can execute native instructions generated specifically for the application method.

## 2. Compare three ways to run the same calculation

For a fair comparison, start the clock after the build. Startup means time to begin application work. Throughput means how much work finishes per unit of time once the program is running.

| Factor | Ahead-of-time native build (AOT) | Interpreter only | Interpreter with JIT |
| --- | --- | --- | --- |
| Portability | Build per OS and CPU target | Same class file on compatible runtimes | Same class file on compatible runtimes |
| Startup | Often quick because compilation happened earlier | Can begin after JVM setup and class loading | Can begin interpreted while the compiler warms up |
| Repeated execution | Native from the start | Repeated instruction handling can add overhead | Often fast once hot code is compiled |
| Optimization | Mostly at build time, possibly using profiles from earlier runs | No JIT-generated native versions | Can specialize code using observations from this run |
| Memory | Includes native code and runtime data | Avoids JIT compiler and compiled-method costs | Additional profiles, compiler resources and code cache |

There is no fixed memory ranking. The heap, loaded libraries, compiler settings and workload all matter. A short command-line utility might finish before JIT compilation pays off. A server processing millions of similar requests has more chances to reuse compiled code.

## 3. What makes a loop hot?

```java
public class Main {
    public static void main(String[] args) {
        long sum = 0;
        for (int i = 0; i < 10_000_000; i++) {
            sum += i;
        }
        System.out.println(sum);
    }
}
```

The main method is called once. The loop body runs ten million times. The print statement runs once. That distinction explains why counting method calls alone would miss the main source of work.

HotSpot can track jumps back to the loop header, called backedges. When enough activity accumulates, the JVM may request compilation. The threshold and timing depend on the JVM, its settings and the workload.

![Possible HotSpot execution path for one long loop](./Diagrams/q3-loop.png)

## 4. Can the switch happen halfway through main?

Yes. **On-stack replacement (OSR)** lets an active method continue in compiled code. Suppose the first 100 iterations have finished. The next value of i is 100 and sum is 4,950. A switch at that point must preserve both values. The next addition gives 5,050. This is an illustration, not a claim about the exact switching point.

The JIT can optimize how the calculation is performed. It does not simply remember the answer and skip the remaining work. Compiled code must preserve the observable result.

## 5. Reproduce the experiment

From the topic folder, run these commands with a HotSpot JDK such as JDK 21.

```bash
java -Xint Practice/Main.java
java -XX:+PrintCompilation Practice/Main.java
```

The first command uses interpretation. The second enables compilation logging in normal mixed mode. The source-file launcher also compiles Java source, so the log includes unrelated methods. Search for Main::main.

An actual OpenJDK 21 run produced these lines.

```text
587 1180 %     3       Main::main @ 4 (29 bytes)
588 1181       3       Main::main (29 bytes)
588 1182 %     4       Main::main @ 4 (29 bytes)
```

The percent sign marks an OSR compilation. The number after @ is the bytecode entry position, not the loop iteration. The log shows that HotSpot compiled an entry for an already-running method. It does not measure the speedup or identify the exact iteration when execution switched.

Both modes printed **49999995000000**. Check it by summing 0 through 9,999,999 using 10,000,000 × 9,999,999 ÷ 2. The result exceeds the range of int, which explains the long accumulator.

## 6. Interview wording

- Say “frequently executed methods and loops” instead of “boilerplate code.” Boilerplate describes repetitive source text.
- Say “the JVM avoids repeated interpretation” instead of “the program stops repeating the calculation.”
- Say “the print statement runs once here.” Its location alone does not determine whether it is in compiled code.
