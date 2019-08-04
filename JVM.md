JVM is a stack based interpreted machine. A class is loaded by the virtual machine before execution can begin by different classloaders. The initial classloader is known as Bootstrap classloader and contains classes of Java core. The next classloader is Extension. The Application classloader is created next.

* javac - convert Java code into .class files that contain bytecode
* javap - file disassembler

JIT compiler optimization techniques:
1. Inlining
2. Loop unrolling
3. Escape analysis
4. On stack replacement
5. Intrinsics
6. Lock elision and lock coarsening
7. Monomorphic dispatch


 