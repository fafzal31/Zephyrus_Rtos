Zephyr RTOS – Operating Systems Lab



This repository contains my work for the Operating Systems Lab, where I explored the Zephyr Real-Time Operating System (RTOS) on Ubuntu using QEMU.



The work is divided into two clear parts:



How Zephyr RTOS was built and set up on Ubuntu



How Zephyr works internally (OS concepts and functionality)Part 1: Building Zephyr RTOS on Ubuntu (Step-by-Step)



This section explains how Zephyr RTOS was set up on Ubuntu using QEMU.



Step 1: System Preparation



Ubuntu was used as the host operating system (via WSL).



Required build tools such as Python, CMake, and Git were installed.



Step 2: Installing west



west is Zephyr’s meta-tool used to manage repositories and builds.



It was installed using Python’s package manager.



Step 3: Fetching Zephyr Source Code



A Zephyr workspace was initialized using west init.



The Zephyr kernel and all required modules were downloaded using west updateStep 4: Setting Up the Zephyr SDK



The Zephyr SDK was installed to provide the required cross-compilers.



The SDK path was added to the environment so the build system could detect it.



Step 5: Using QEMU as the Target Platform



Since no physical hardware was used, QEMU was selected as the virtual board.



The board target used was qemu\_riscv32.



Step 6: Building the Sample Application



The built-in hello\_world sample was used.



The project was built using:



Zephyr’s CMake system



west build command



QEMU was used to run the compiled image.



This confirmed that Zephyr RTOS was correctly built and running on the virtual RISC-V platform.Part 2: Understanding Zephyr RTOS Functionality



This section explains how operating system concepts are implemented in Zephyr RTOS.1. Zephyr RTOS Architecture



Zephyr follows a monolithic kernel architecture with a modular design.



Main components:



Kernel



Scheduler



Device drivers



Memory management



IPC and synchronization primitives



Source references:



kernel/



arch/



drivers/



subsys/Kernel Initialization and Main Thread



When the application starts:



The Zephyr kernel initializes system services.



A main thread is automatically created.



The scheduler starts running immediately after initialization.



In the hello\_world sample:



The main() function runs inside a kernel-managed thread.



This demonstrates basic thread creation.



Source references:



kernel/init.c



kernel/thread.cMultithreading in Zephyr



Zephyr supports multiple threads running concurrently.



Each thread has:



Its own stack



Priority



Execution state



Threads can sleep, yield, or be preempted.



Source references:



kernel/thread.c



include/zephyr/kernel.hScheduling and Scheduling Algorithms



Zephyr uses priority-based preemptive scheduling.



Key points:



Lower number = higher priority



Higher priority threads preempt lower priority ones



Threads with the same priority can use round-robin scheduling



Scheduler activation:



Starts after kernel initialization



Manages context switching automatically



Source references:



kernel/sched/



kernel/sched.c5. Thread Scheduling Behavior (Hello World Example)



The hello world application demonstrates:



Creation of the main thread



Scheduler activation



Execution of application code



Console output via drivers



Flow:



Kernel boots



Scheduler starts



Main thread runs



printk() outputs text to console6. Inter-Process Communication (IPC)



Zephyr provides multiple IPC mechanisms:



Semaphores



Mutexes



Message queues



Events



These allow safe communication and synchronization between threads.



Source references:



kernel/sem.c



kernel/mutex.c



kernel/msg\_q.c7. Mutexes, Semaphores, and Deadlocks



Mutexes protect shared resources.



Semaphores control access to limited resources.



Deadlocks can occur if multiple threads wait on each other indefinitely.



Zephyr helps reduce deadlocks by:



Priority inheritance in mutexes



Explicit lock management by the programmer



Source references:



kernel/mutex.c



kernel/sem.c8. Memory Management



Zephyr uses:



Static memory allocation by default



Optional dynamic allocation via memory pools and heaps



Memory features:



Separate stacks per thread



No traditional paging (common in RTOS)



Predictable memory usage for real-time behavior



Source references:



kernel/mem\_slab.c



kernel/mem\_pool.c



lib/heap/9. Console I/O and Drivers



printk() is used for console output.



Output goes through Zephyr’s driver layer.



In QEMU, output is displayed using a virtual UART.



Source references:



drivers/console/



subsys/console/

