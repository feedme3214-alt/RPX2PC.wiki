# How RPX2PC Works

## What Is Static Recompilation?

Static recompilation translates instructions from one CPU architecture into another form before the application runs.

The Wii U uses a PowerPC-based CPU, while most Windows gaming PCs use x86-64 processors. Their machine code is not directly compatible.

## Proposed Pipeline

```text
Wii U RPX / RPL
       |
       v
Executable Parser
       |
       v
PowerPC Instruction Analysis
       |
       v
Control-Flow and Relocation Processing
       |
       v
C++ / Intermediate Representation
       |
       v
Native Compiler
       |
       v
Windows EXE + Compatibility Runtime
```

## Compatibility Runtime

Translated CPU instructions are only part of the problem. Wii U games also depend on Nintendo's operating-system interfaces and GX2 graphics API.

RPX2PC aims to supply clean-room compatibility implementations for supported services and translate graphics operations to PC graphics APIs.

## Recompilation vs Emulation

Unlike conventional whole-system emulation, RPX2PC aims to generate native application code ahead of execution. It may still require runtime support for hardware and system behavior.

This does not automatically guarantee better performance or broader compatibility than Cemu.