# My Programming Journey: C++, C, and C#

Welcome to my personal learning repository! This space is dedicated to mastering three foundational and powerful programming languages, following a structured, hands-on approach. Each language has its own dedicated "workshop" where I will complete exercises, build projects, and document my progress.

## The Workshops

This repository is divided into three main sections, each corresponding to a comprehensive guide:

### Cpp_Foundry  forge

My journey into **Modern C++**, from first principles to advanced techniques. This path follows "The C++ Foundry" guide, focusing on performance, control, and abstraction. The goal is to master everything from the language core and OOP to the STL and the latest features in C++17, C++20, and beyond.

* **Core Concepts**: Manual memory management, RAII, smart pointers, and move semantics.
* **Key Skills**: Object-Oriented Programming, templates, the Standard Template Library (STL), and concurrency.
* **Projects**: Focuses on implementing modern C++ idioms and refactoring legacy code.

---

### C_Anvil 🔨

My exploration of the **C programming language**, the bedrock of modern systems programming. Following "The C Anvil" guide, this section focuses on understanding how computers work at a lower level. The emphasis is on pointers, memory management, and direct interaction with the operating system.

* **Core Concepts**: Pointers, memory addresses, the stack vs. the heap, and manual memory management (`malloc`/`free`).
* **Key Skills**: Data structures from scratch, file I/O, process management (`fork`, `execvp`), and systems programming.
* **Projects**: Includes building classic command-line tools like `wc` and a simple shell.

---

### CSharp_Crucible 💎

My path to mastering **C# and the .NET platform**. Based on "The C# Crucible" guide, this section covers building robust, modern applications for web, desktop, and cloud environments. The focus is on the .NET ecosystem, object-oriented design, and high-level application development.

* **Core Concepts**: The .NET runtime (CLR), garbage collection, value vs. reference types, and `async`/`await`.
* **Key Skills**: Object-Oriented Programming, LINQ, building Web APIs with ASP.NET Core, and game development with Unity.
* **Projects**: Includes building a REST API, a console-based weather app, and a data manager with Entity Framework Core.

# The C++ Foundry: A Comprehensive Guide

This directory contains all my work, notes, and projects related to mastering Modern C++. The structure follows "The C++ Foundry" guide, organized by parts and sections.

## Structure

* **/Part_01_Igniting_the_Forge**: Introduction to the C++ ecosystem, compilation model, and setting up the macOS development environment.
* **/Part_02_Mastering_the_Language_Core**: Covers the fundamentals from "Hello, World!" to variables, pointers, functions, and control flow.
* **/Part_03_Object_Oriented_Programming**: Deep dive into classes, structs, constructors, destructors, inheritance, and polymorphism.
* **/Part_04_The_Standard_Template_Library**: Exploring STL containers, iterators, and algorithms.
* **/Part_05_Forging_Modern_Cpp**: Focuses on C++11/14 features like smart pointers, move semantics, and lambdas. Includes guided exercises.
* **/Part_06_Cpp_In_The_Real_World**: Explores the application of C++ in various domains like game development and systems programming.
* **/Part_07_Professional_Engineering_Practices**: Covers essential tools like CMake, package managers (vcpkg, Conan), and unit testing with Google Test.
* **/Part_08_Advanced_Modern_Cpp**: Delves into features from C++17 and C++20, including structured bindings, `std::optional`, concepts, and ranges.

Each section contains subdirectories for specific concepts and exercises, including markdown files with code and explanations.

# The C Anvil: From First Principles to Systems Mastery

This directory holds all my projects and notes for the C programming language, following the structure of "The C Anvil" guide. The focus here is on low-level systems programming concepts.

## Structure

* **/Part_01_Introduction**: Covers the philosophy of C, the compilation pipeline, and the memory model of a C program.
* **/Part_02_MacOS_Development_Environment**: Details setting up the toolchain (Clang, LLDB) and VS Code for C development.
* **/Part_03_Mastering_the_Language_Core**: From "Hello, World!" to data types, control flow, functions, and C-style strings.
* **/Part_04_Pointers_Memory_and_Data_Structures**: A deep dive into pointers, memory management (`malloc`/`free`), and implementing data structures like linked lists, stacks, and hash tables from scratch.
* **/Part_05_Building_Real_World_Tools**: Focuses on applying C skills to build command-line utilities.
* **/Part_06_Systems_Programming_and_Concurrency**: Explores process management (`fork`, `execvp`), inter-process communication (pipes), and multithreading with Pthreads.

The `Projects` subdirectory contains a folder for each of the guided projects, with source code and explanations.

### Projects

1.  **Hello, macOS!**: Verifying the development environment.
2.  **The Simple Calculator**: User input, operators, and `switch` statements.
3.  **The Number Guessing Game**: Random numbers and `while` loops.
4.  **The Caesar Cipher**: Character arrays and string manipulation.
5.  **Building a Dynamic Array**: `malloc`, `realloc`, and `structs`.
6.  **Tic-Tac-Toe**: 2D arrays and game logic.
7.  **Simple Contact Management System**: File I/O with `fread` and `fwrite`.
8.  **Building Your Own `wc` Tool**: Command-line arguments and file processing.
9.  **Text-Based Adventure Game Engine**: Advanced `structs` and function pointers.
10. **Crafting a Simple Shell**: `fork`, `execvp`, and `wait`.
11. **Basic HTTP GET Client**: Socket programming.

# The C# Crucible: From First Code to Enterprise Craft

This directory contains my work for learning C# and the .NET platform, based on "The C# Crucible" guide. The focus is on building modern, high-level applications.

## Structure

* **/Part_01_Forging_Your_Foundation**: Introduction to the .NET ecosystem, the CLR, and setting up the development environment.
* **/Part_02_Mastering_the_Fundamentals**: Covers the C# basics, including the type system (value vs. reference), collections, control flow, and methods.
* **/Part_03_Object_Oriented_Programming**: Deep dive into the four pillars of OOP as implemented in C#: Encapsulation, Inheritance, Polymorphism, and Abstraction.
* **/Part_04_Stepping_into_Intermediate_CSharp**: Explores powerful features like LINQ, delegates, events, lambdas, and asynchronous programming with `async`/`await`.
* **/Part_05_Exploring_Application_Models**: Practical introductions to building:
    * Web APIs with ASP.NET Core.
    * Data-driven apps with Entity Framework Core.
    * Games with Unity.
* **/Part_06_Guided_Projects**: A series of projects integrating the concepts learned.
* **/Part_07_Professional_Practices**: Covers solution structure, unit testing with xUnit/MSTest, and recommended tools.

Each section contains subdirectories for specific topics and exercises, allowing for a structured approach to mastering the language.