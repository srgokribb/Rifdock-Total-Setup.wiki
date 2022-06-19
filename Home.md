Welcome to the Rifdock-Total-Setup wiki!

## Glossaries
### Basic programming concepts
- compile: Change a file written in one language to another language
- build: a compiled version of a program
- bin: bin stands for the binary file which is a "non-text file". A Binary file is compiled file which could be directly understood and used by a computer.
- cxx: C++
- gcc: GNU Compiler Collection includes front ends(like UI for C, C++, Objective-C, Fortran, Ada, Go, and D, as well as libraries for these languages (libstdc++,...). It is the basic compiler of Unix and Linux-based systems.
- front end: Front part of the system which is close to the user. The starting point or input part of the system. GUI, FEP, etc.
- back end: The part that supports the system on the backside like the database. Only accessible to programmers or administer.
- MPI: Massage Passing Interface is a standardized and implantable message-passing standard that is designed to function in paralleled computing architectures.
- Bash: Bourne Again Shell(BASH) is the free software that replaces Bourne shell. BASH is the basic UNIX shell of GNU, Linux, Mac OS X. Shell is the interface that is used when executing the command and program. Shell connects the kernel and user, it receives the command from the user and executes the program.
- UNIX: A multitasking, multiuser computer operating system(OS)
- Kernel: The core program of OS. It manages Security, Resource, Memory, and Abstraction of complicated information.
- CMake: The program which generates build files(such as Makefile) that build a specific project. It is not the building program itself, but it is a program to generate build files. CMakeList.txt --(CMake)--> Makefile --(make)--> Excutables 
In CMakeList.txt, there are two kinds of information. One is the minimum required version of CMake and another is the information about the project. For CMake has been changed from previous old ones(especially ver. 2.x), you need to identify whether the CMake which is installed in your computer is compatible to do its proper function.
- make: File Management Utility which execute compile based on the dependencies described in "Makefile"
- makefile: Setting file for "make" program, which could simplify the iterative compile process. It defines macro, targets, rules, commands, and dependencies to compile source files with make command.
- C++11: New standard of C++. ISO assigned it at 12th August 2011. It made from gcc 4.3 to 4.8. Multi-threading programming API was standardized in this version. So, multi-thread programming could be performed without limitation of OS(Windows, Linux, IOS, and Android).
- API: Application Programming Interface (API) is a connection between computers or between softwares. It is an mechanism that enables the communication between two software using a set of definitions and protocols.
- OpenMP: Open Multi-Processing is API that supports multi-platform shared-memory multiprocessing programming in C, C++, and Fortran. OpenMP uses multi-threads and shared memory. Even though OpenMP runs well under multi-core system, but it cannot be used on the distributed memory system like parallelly connected computers.
- OpenMPI: Open MPI is Message Passing Interface (MPI) library which is necessary for parallel computing. MPICH, LAM MPI, OpenMPI are majorly used.

### Basic concepts and commands to install programs in linux
- / - root directory
- ./ - current directory
- ../ - superior directory
- ~ - home directory which is the directory that login user can use.
- ./program - run 'program' in current directory
- program - run 'program' in available address
- cp file1 /path/to/the/directory1 - Copy file1 to directory1
- cp -r direcroty1 /path/to/the/directory2 - Copy direcroty1 and it's all of subdirectories to direcroty 2 
- rm -rf file1 - Remove file1 without asking any questions.
- rm -rf directory1 - Remove directory1 and it all files under the directory without asking any questions.
- /usr - Univeral System Resources Basically most binary files and libraries are installed in here.
- export PATH=$PATH:/path/to/the/file - add the specific address(/path/to/the/file) to $PATH 
- export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path/to/the/file - add the specific address (of library) to $LD_LIBRARY_PATH
- ldconfig: Refreshes shared library cache. It is needed to be used after changing LD_LIBRARY_PATH or adding .conf file to /etc/ld.so.conf.d/
- pkg-config: The software which can search specific library which is needed to compile a program from the source code of the program. It uses "x.pc" file which contains the details about the library "x".