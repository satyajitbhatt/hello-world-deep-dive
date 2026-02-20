# hello-world-deep-dive
A foundational deep dive into how Java executes Hello World, covering compilation, bytecode analysis, class loading, JVM memory model, stack frames, and native interaction. 
Demonstrates strong understanding of Java internals beyond surface-level coding.

# Hello World – Under The Hood
  - What really happens when you write:
  ```
  System.out.println("Hello, World!");
  ```
  - Most developers write it.
  - Few understand what actually happens behind it.

This repository explains the complete journey from: Java Source Code → Bytecode → JVM → Memory → Native Code → Operating System → Console Output
  ```
  public class HelloWorld {
      public static void main(String[] args) {
          // This one line triggers multiple layers of execution inside the JVM and Operating System.
          System.out.println("Hello World!!");
      }
  }
  ```

It's very simple.

**Compilation Process**

When you run: javac HelloWorld.java 
  - The Java compiler converts the source code into bytecode.

This generates:
  ```
  HelloWorld.class
  The bytecode is executed by the Java Virtual Machine (JVM).
  The JVM is platform-independent, which is why Java is called: "Write Once, Run Anywhere"
```

**Inspecting the Bytecode**

Run:
  javap -c HelloWorld.class

* You will see something like:
    getstatic     #2  // Field java/lang/System.out:Ljava/io/PrintStream;
    ldc           #3  // String Hello, World!
    invokevirtual #4  // Method java/io/PrintStream.println:(Ljava/lang/String;)V
    return

Let’s decode this.

**getstatic**
  - Fetches the static field System.out.
  - Equivalent to: **System.out**

**ldc**
  - Loads the constant string "Hello, World!" from the constant pool.

**invokevirtual**
  - Calls the method: PrintStream.println()

**return**
  - Exits the main() method.

```
What is System.out.println() Really ?
```
- Let’s break it down.

**System**
  - System is a class in the java.lang package.
  - It is automatically imported.

**out**
  - Inside System class: public static final PrintStream out;

      So:
  - System.out means accessing a static object of type PrintStream.

**println()**
  - println() is a method inside: java.io.PrintStream

      It:
        Converts the string into bytes
        Writes it to output stream
        Flushes the stream buffer
        Calls native methods

```
What Happens Inside the JVM ?
```

When you run: java HelloWorld

**The following steps occur:**

Step 1: Class Loading
        The JVM loads HelloWorld.class using ClassLoader.
        There are three main ClassLoaders:
        Bootstrap ClassLoader
        Extension ClassLoader
        Application ClassLoader

Step 2: Bytecode Verification
      The JVM verifies:
      Type safety
      Stack safety
      Access permissions
      Valid instructions

Step 3: Memory Allocation
      JVM memory is divided into:
      Heap
      Stack
      Method Area
      Program Counter Register
      Native Method Stack

* Heap :
    - Objects are stored here.
    - The string "Hello, World!" is created in the heap.

* Stack :
    - Method calls are stored in stack frames.
    - When main() runs, a stack frame is created.

* Method Area :
    - Class metadata and bytecode are stored here.
 

**Native Interaction with Operating System**
    - The println() method eventually calls a native method.
    - Native methods are written in languages like C or C++.
```
The flow becomes:
Java → JVM → Native Code → Operating System → Console
```

Finally, the OS prints the output to the terminal.
```
**Visual Execution Flow**

HelloWorld.java
   ↓
javac
   ↓
Main.class (Bytecode)
   ↓
JVM ClassLoader
   ↓
Bytecode Verification
   ↓
Memory Allocation
   ↓
Method Execution
   ↓
Native Call
   ↓
Operating System
   ↓
Console Output
```
