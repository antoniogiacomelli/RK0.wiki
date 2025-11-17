# About

_RK0_ is built for MCU-based control systems where deterministic behaviour is critical. Determinism and clear semantics are core design guidelines. 

It supports two complementary programming models on the top of a O(1) priority-based preemptive scheduling:

- Shared-memory (procedural) – the classic model: tasks synchronise via semaphores, event flags and condition variables to share data and coordinate execution.

- Message-passing – tasks exchange data through message queues, ports, and mailboxes, sending fixed-size messages between 'isolated' contexts.

Fixed-size memory pools avoid fragmentation and unpredictable memory latency. The kernel implements fully transitive priority inheritance on mutex and supports priority boosting/demotion when a client-server model fits.

Low-overhead timers are employed for delays, periodic sleeps, bounded waiting, and time-triggered callouts. 


*** 

* The examples provided within this repo and/or projects for Nucleo boards along with the [Docbook](https://antoniogiacomelli.github.io/RK0/) provide enough guidance on creating tasks and initialising the kernel. The configuration is on the file `kconfig.h` and is self-documented. API is on `kapi.h` and is also self-documented. 

* Sections explaining QEMU building system and its integration to VSCode on macOS, Windows and Linux are available on the Wiki links.

* Nucleo boards: an STM32CubeIDE project and a building system that is not attached to any specific IDE, are available for download.
