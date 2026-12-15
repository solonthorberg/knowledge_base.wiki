
# Lecture 10 – Binary Exploitation

## Lecture Notes

### 1. CPU Registers and Architecture

Registers are small storage locations inside the CPU.

Important x86-64 registers include:

- RIP (Instruction Pointer): points to the next instruction.
- RSP (Stack Pointer): points to the top of the stack.
- RBP (Base Pointer): commonly references the current stack frame.
- General-purpose registers: used for arithmetic, data movement and function arguments.

Calling conventions differ between operating systems.

- Linux/macOS x86-64: RDI, RSI, RDX, RCX, R8 and R9.
- Windows x64: RCX, RDX, R8 and R9.

### 2. Memory Layout and Endianness

A process contains different memory regions:

- Text: executable instructions.
- Data: global and static variables.
- Heap: dynamically allocated memory.
- Stack: function frames, local variables and return addresses.

On x86-64 Linux, the stack normally grows towards lower memory addresses.

Little-endian systems store the least significant byte of a multi-byte value first.

### 3. Buffer Overflow

A buffer overflow occurs when a program writes more data into a buffer than it can hold.

Possible consequences include:

- Corruption of neighbouring memory.
- Program crashes.
- Modification of control-flow information.
- Unauthorised code execution.

The lecture demonstrates an unsafe program that accepts more input than its allocated buffer can hold.

### 4. Ret2Win and Return-Oriented Programming

Ret2Win is a technique commonly demonstrated in Capture the Flag (CTF) exercises.

It illustrates how corruption of a saved return address can redirect execution to an existing function that was not intended to be called.

Return-Oriented Programming (ROP) uses existing instruction sequences, known as gadgets, to manipulate program behaviour.

These techniques demonstrate why protecting control-flow information is important.

### 5. Debugging and Binary Analysis

Binary analysis helps identify program instructions, functions and memory behaviour.

- Objdump displays assembly instructions.
- GDB allows developers to inspect registers and investigate crashes.
- Checksec identifies binary security protections.
- ROPgadget identifies instruction sequences.
- Pwntools provides Python utilities for binary security exercises.

A segmentation fault occurs when a process performs an invalid memory access.

### 6. Prevention and Compiler Protections

Modern compilers and libraries provide mechanisms to reduce memory-related vulnerabilities.

- Bounds checking and correct input length validation.
- Safer input-handling functions.
- Compiler warnings such as -Wall and -Wextra.
- Stack canaries to detect stack corruption.
- NX to prevent execution from non-executable memory.
- ASLR to randomise memory locations.
- PIE to support randomisation of executable code locations.

The lecture uses deliberately weakened example programs to demonstrate vulnerabilities. Production software should retain security protections.

**Main takeaway:** Memory corruption can affect program control flow. Safe input handling, compiler protections and careful testing are essential.

*Source: T-401-ICYB, Lecture 10 – Binary Exploitation, guest lecture by Milan Petrušić, 2026.*

---

## Further Studies / Q&A

**Q1. Why can a 32-byte buffer be followed by additional stack data?**

A stack frame can contain local variables, alignment padding, saved registers and return information. Its layout depends on the architecture, compiler and optimisation settings.

The size of a buffer alone does not determine the complete stack frame layout.

**Q2. What is the purpose of fflush()?**

The fflush() function flushes buffered output to the underlying stream.

A newline may cause output to be flushed when a stream is line-buffered, but this depends on the buffering mode.

**Q3. Why are compiler protections important?**

Compiler protections make memory corruption easier to detect or harder to exploit. However, they do not remove the underlying programming error.

Correct memory management and input validation remain necessary.

**Q4. What is Pwntools used for?**

Pwntools is a Python library used in authorised binary security exercises. It provides utilities for interacting with programs, handling binary data and communicating with network-based practice services.

---

## Terminology

- **Register:** A small storage location inside the CPU.
- **RIP:** Instruction pointer on x86-64.
- **RSP:** Stack pointer on x86-64.
- **RBP:** Base pointer commonly used for stack frames.
- **Stack Frame:** Memory associated with a function call.
- **Endianness:** The byte order used to represent multi-byte values.
- **Buffer Overflow:** Writing beyond the allocated size of a buffer.
- **Segmentation Fault:** An error caused by invalid memory access.
- **Ret2Win:** A control-flow redirection technique demonstrated in CTF exercises.
- **ROP:** Return-Oriented Programming.
- **Stack Canary:** A value used to detect stack corruption.
- **NX:** A protection preventing execution from designated memory regions.
- **ASLR:** Address Space Layout Randomisation.
- **PIE:** Position Independent Executable.

---

## Tools and Commands

Use these tools only on authorised programs and laboratory environments.

**Objdump (Linux):**

    objdump -d ./program

Displays disassembled machine instructions.

Documentation: https://sourceware.org/binutils/docs/binutils/objdump.html

**GDB (Linux):**

    gdb ./program

Opens a program in the GNU Debugger for inspection.

Documentation: https://sourceware.org/gdb/documentation/

**Checksec (Linux):**

    checksec file ./program

Displays binary security protections. Syntax may vary by version.

Documentation: https://github.com/slimm609/checksec.sh

**File (Linux/macOS):**

    file ./program

Identifies the executable format and architecture.

**GCC (Linux/macOS with GCC installed):**

    gcc -Wall -Wextra program.c -o program

Compiles a C program with additional compiler warnings enabled.

---

## Online Resources

**GNU GDB Documentation**

https://sourceware.org/gdb/documentation/

Documentation for debugging and inspecting programs.

*Tags: Debugging, Binary Analysis*

**Pwntools Documentation**

https://docs.pwntools.com/

Reference material for authorised binary security exercises.

*Tags: Python, CTF, Binary Exploitation*

**MITRE CWE-120**

https://cwe.mitre.org/data/definitions/120.html

Explains classic buffer overflow vulnerabilities and mitigation approaches.

*Tags: Buffer Overflow, Memory Safety*
