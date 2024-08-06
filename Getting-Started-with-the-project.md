# Getting Started with Elena Lang

Welcome to the Elena Lang project! 

Follow the steps below to get started with the project, from cloning the repository to running the tests.

## Prerequisites
Before you start, make sure you have the following applications installed:

[Visual Studio 2022](https://visualstudio.microsoft.com/vs/)

Note: Building the project on previous versions of Visual Studio may not be possible.

[CMake](https://cmake.org/)

## Steps to Set Up and Build the Project
### 1. Fork the Repository
Go to the [Elena Lang GitHub repository](https://github.com/your-repo-link).

Click on the "Fork" button at the top right of the page to create a copy of the repository under your GitHub account.

![image](https://github.com/user-attachments/assets/ccd77229-683d-486b-8291-90fdc9dde53f)

### 2. Clone the Forked Repository
Open your visual studio.

Choose the "clone a repository" option.

![image](https://github.com/user-attachments/assets/510772bf-9e13-429e-bafb-99d5caf069c1)

Clone the repository:

![image](https://github.com/user-attachments/assets/ea1940bc-c165-4a9f-b240-b27c4e7ac4ec)

the repo location is: https://github.com/your-username/elena-lang.git

Replace your-username with your GitHub username.

Click on the "Clone" button at the bottom right.

### 3. Build and Execute the Project
Click on "File" > "open" > "project/solution".

![image](https://github.com/user-attachments/assets/47f4a4e2-1567-47b8-9bf8-f8e4f1c2e94c)

navigate to the project directory and choose the sln file (path/to/elena-lang/elenasrc3):

![image](https://github.com/user-attachments/assets/c7af44a3-215f-41cc-b56d-6c2f4660391d)

Click "open".


Click on "build" > "build solution" to execute the code.

### 4. Run Test Files

Open PowerShell and navigate to the project directory:

"cd path/to/elena-lang"

Run the recompiler.bat file to build the project:

".\recompiler60.bat"

if everything is working you should get in the end:

--- Passed ---

=== Done ===

After you complete this process, run the test files to ensure everything is working correctly. 

The test executables are located in the project directory at /bin and can be executed directly.

<img width="347" alt="image" src="https://github.com/user-attachments/assets/8924c48d-9b19-4807-b70b-900001ec6b85">

if everything runs - the set up is done!

## Project Structure Overview

The ELENA project is a complex system consisting of multiple components that work together to support the ELENA programming language. 
This is an overview of the project structure, the role of each component.

<img width="235" alt="image" src="https://github.com/user-attachments/assets/07068870-223d-418e-9239-4a8ac3c52db9">

### 1.	asmc (Assembly / Byte-Code Compiler)

**Purpose**: Converts assembly code and byte-code to a format usable by the ELENA compiler.

**Details**:

Compiles assembly files located in ./asm/*/*.asm.

Processes byte-code files used in the ELENA API (e.g., ./src60/core/*.esm).

**Background**: In the context of compilers, assembly code is a low-level representation of source code that is easier for a machine to execute. Byte-code is an intermediate representation, typically used by virtual machines to execute programs.

### 2.	ecv (Byte Code Disassembler / Module Viewer)

**Purpose**: Allows viewing and analyzing the contents of compiled modules and byte-code.

**Details**:

Views compiled module files (.nl files).

Displays generated methods and symbols' byte-code.

**Background**: Byte-code disassembly is useful for debugging and understanding how high-level code is transformed into a lower-level representation that the virtual machine can execute.

### 3.	elc (ELENA Compiler)

**Purpose**: The main compiler for the ELENA programming language.

**Details**:

Takes source code, parses it, and translates it into a format suitable for execution or further processing.

**Background**: This is a classic compiler that transforms high-level code into intermediate code (byte-code) and is central to the development workflow.

### 4.	elenart (ELENA Run-Time Library)

**Purpose**: Provides low-level routines for ELENA programs that are executed outside of the virtual machine.

**Details**:

Includes garbage collection, type routines, and message routines.

**Background**: A run-time library is crucial for managing memory, handling types, and providing essential services that support the execution of programs.

### 5.	elenasm (ELENA Script Engine)

**Purpose**: Parses and executes runtime and compile-time scripts.

**Details**:

Handles GUI schemes and script execution (e.g., ./examples60/scripts/*).

**Background**: This engine allows for dynamic behavior and customization at runtime, often used for scripting and automating tasks within applications.

### 6.	elena-tests

**Purpose**: Contains unit tests for the ELENA compiler.

**Details**:

Ensures that the compiler functions correctly through automated tests.

### 7.	elenavm (ELENA Virtual Machine)

**Purpose**: Executes programs written in ELENA.

**Details**:

Includes similar low-level routines as elenart, but supports runtime class loading.

**Background**: Virtual machines provide a layer of abstraction between the compiled code and the hardware, allowing for features like dynamic class loading and platform independence.

### 8.	elide (IDE)

**Purpose**: Integrated Development Environment for ELENA.

**Details**:

Provides tools and interfaces for developing ELENA applications.

### 9.	elt (Virtual Machine Terminal)

**Purpose**: A terminal for interacting with the ELENA virtual machine.

**Details**:

Allows direct interaction and testing of ELENA programs within the virtual machine environment.

### 10.	ldbg (Debug Protocol Adapter)

**Purpose**: Enables debugging of ELENA programs in VSCode.

**Details**:

Integrates with VSCode for debugging features, facilitating the development process.

### 11.	ldoc (Documentation Generator)

**Purpose**: Generates documentation for the ELENA project.

**Details**:

Produces manuals and guides for users and developers.

### 12.	og (Byte-Code / Build Tape Optimization Rule Generator)

**Purpose**: Generates optimization rules for the compiler.

**Details**:

Uses rules located in ./dat/og/*.

Helps the compiler recognize and apply optimization patterns.

**Background**: Optimization is critical for improving the performance of the compiled code. The rules help the compiler make decisions about how to transform and optimize the code.

### 13.	sg (Grammar Rule Generator)

**Purpose**: Generates grammar rules for the compiler.

**Details**:

Uses rules from ./dat/sg/*.

Produces syntax60.dat, which is used by the compiler’s parser.

**Background**: Grammar rules define the syntax of the programming language. The parser uses these rules to analyze and understand the source code.

## Compiler Flow (elc)

![image](https://github.com/user-attachments/assets/2f43b9fa-2390-41f4-9873-a5426cd3cfa0)


1.	{source code}: The starting point is the ELENA source code.

2.	[elena_lang::Parser]: Parses the source code to generate a syntax tree. 
The syntax tree represents the hierarchical structure of the source code.

3.	{syntax tree}:   An intermediate representation of the source code's structure.

4.	[elena_lang::Compiler]:   Compiles the syntax tree into a build tree, which represents the code in a more detailed intermediate format.

5.	{build tree>}:   Contains class tables and methods, represented in byte-code.

6.	[elena_lang::ByteCodeWriter]:   Writes the build tree to a .nl module, which includes class tables and methods in byte-code format.

For Executables:

1.	{class tables, class methods in byte codes}: The .nl module containing byte-code.

2.	[elena_lang::JITLinker]: Converts the byte-code into native image sections, preparing it for linking.

3.	{native image sections}: The intermediate representation for the native executable.

4.	[elena_lang::Linker]: Links the native image sections to produce the final executable.

## Finally this is how everything works together:
### 1.	sg (Grammar Rule Generator)
**Role**: Generates grammar rules used by elena_lang::Parser to understand and process the source code. The rules are critical for transforming the source code into an intermediate representation.

### 2.	elc (ELENA Compiler)
**Role**: Main compiler that uses the grammar rules from sg to parse source code, compile it into a build tree, and then into byte-code. The elena_lang::ByteCodeWriter component produces .nl files from the build tree.

### 3.	asmc (Assembly / Byte-Code Compiler)
**Role**: Compiles assembly code and byte-code used by the compiler. The byte-code produced by asmc can be incorporated into the .nl files generated by elena_lang::ByteCodeWriter.

### 4.	og (Byte-Code / Build Tape Optimization Rule Generator)
**Role**: Provides optimization rules that the elena_lang::Compiler uses to optimize the byte-code during the compilation process.

### 5.	ecv (Byte Code Disassembler / Module Viewer)
**Role**: Disassembles and analyzes .nl files produced by ByteCodeWriter. This tool helps in debugging and understanding the structure of the compiled byte-code.

### 6.	elenasm (ELENA Script Engine)
**Role**: Handles script parsing that may be utilized during compilation, especially for runtime or compile-time scripts, and for configuring GUI schemes.

### 7.	elide (IDE)
**Role**: Provides an integrated development environment for coding in ELENA. It integrates with elc to facilitate code development and testing.

### 8.	ldbg (Debug Protocol Adapter)
**Role**: Provides debugging capabilities for ELENA programs in VSCode, integrating with elc for compiling and elenavm for runtime debugging.

### 9.	elenart (ELENA Run-Time Library)
**Role**: Provides runtime support for stand-alone ELENA programs, including essential routines for execution.

### 10.	elenavm (ELENA Virtual Machine)
**Role**: Executes programs written in ELENA, providing low-level routines and supporting dynamic class loading. The virtual machine interacts with the compiled .nl files and byte-code.

### 11.	elt (Virtual Machine Terminal)
**Role**: Allows interaction with and testing of programs running on the ELENA virtual machine.

### 12.	ldoc (Documentation Generator)
**Role**: Generates documentation related to the compiler and the entire ELENA project, including details about the integration and usage of various components.

This order follows the flow from source code preparation and compilation through optimization, debugging, and final execution, showing how each component integrates into the overall process.


