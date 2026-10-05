
<h1 align="left"><em>RK0: The Real-Time Kernel '0'</em></h1>


> _Electronics Technology Delivers Timeliness and the overlaying software abstractions discard it. (Lee, 2006)_

“Real-time” has become a catch-all term, often used to describe online interactive or simply fast systems. However, this isn’t a correct definition. With so many loose terms, at least this one is solid:

>**_A system is real-time if any of its responses must be completed within a guaranteed time frame, regardless of execution time, considering interference from other tasks, if it is concurrent._** 

So, if concurrency is already difficult, when you need to bind it to real-time responsiveness, you will eventually start asking yourself whether we have the right tools for the job. The crude answer is: _we don't_. Response time _emerges_ from implementation. To increase our chances of getting it right, we need a simple mental model.

---
>
> **The [Docbook](https://antoniogiacomelli.github.io/RK0/) provides design internals, rationale for design choices, some theory, and rich usage examples.**
>
>**The [User manual](https://github.com/antoniogiacomelli/RK0/wiki/User-Manual) is a streamlined description of the services (no kernel internals or rationales are exposed).**
>
---

## Getting Acquainted

### The [Execution model](https://rkernel0.org/2025/05/16/about-processes-tasks-and-threads/): 

The Execution Image is a _single-process_. Roughly speaking, we enable concurrency within a single process by composing a thread of execution with a unique portion of the running stack. This _composition_ gives us a _schedulable unit_, which we chose to call a _Task_. System Tasks and User Tasks have different stack pointers, but user tasks run in privileged mode. The rationale for this choice is in the Docbook; to summarise, it balances analysability and responsiveness for the given target systems. The rationale behind this choice is detailed in the Docbook.  Essentially, it’s about maintaining analysability and responsiveness given the target systems: constrained firms and hard real-time application-specific computers. 

#### Scheduling Policy

The scheduler dispatches the most urgent task, and it runs until it is pre-empted by a higher priority task, blocks on a condition, or yields. There is no built-in time-slice. The most urgent task is the one at the head of the lowest nominal index of the priority ready table. (A Ready Table is an array of Task Queues, indexed by priority; the lowest the value the higher the priority).
The scheduler chooses the next task to run in constant time O(1). 

The number of tasks is theoretically unlimited. The number of priorities is 32. 


```
Priority 
HEAD                   TAIL                     
[31]                    ^  (Higher number, lower urgency)
[32]                    |
                        |
                        | CPU Intensive
[0] [T00]       ...[T0K]|
  <---------------------
HEAD  I/O intensive  TAIL   
```
A good way to organise tasks is to split them between CPU-intensive and I/O-intensive. 
ISR-deferred tasks are normally higher priority and are most of the time blocked.

When a task yields, it is telling the scheduler it has finished its cycle. It is then placed at the tail of its ready queue. On the other hand, when a task is preempted by bu more urgent task, it is placed back at the head of its ready queue, so it resumes as soon as it is the most urgent task again. When a task blocks for a condition, when it is ready again, it goes to the tail of its ready queue.

To round-robin between tasks of the same priority, you should explicitly yield or wait.

### [The Design](https://antoniogiacomelli.github.io/RK0/#design_approach)

RK0 has an architecture roughly expressed as two layers -- an Executive that is purely logical, defining _policy_ and a Low-Level layer that defines the mechanisms and can be seen as a software extension of the CPU. 

![Logical layers](https://rkernel0.org/wp-content/uploads/2026/02/layeredkernel.png)


It is useful to depict the kernel centred around the Task Control Block and how other data structures are aggregated or composed with it to control execution progress, mediated by the Scheduler Policy.

![RK0 Data Structures](https://rkernel0.org/wp-content/uploads/2026/08/rk0_simplified.png)


> A full-blown UML diagram can be seen [here](https://rkernel0.org/wp-content/uploads/2026/08/rk0-class.png) (too much information)

Most services are optional. Core services are limited to: Partition Memory, Task Event Flags, and Sleep/Suspension Delays.

### [Real-Time Model](https://antoniogiacomelli.github.io/RK0/#real_time_and_communication_model):

The real-time model is part of the design; indeed, it guides choices.  

> The model should enable that: _Execution progress is expressed in the application code._

![RK0 Real-Time Model](https://rkernel0.org/wp-content/uploads/2026/07/rtmodel.jpg) 


1. An Event happens.
2. A Condition is satisfied.
3. A relation might exist that defines which conditions should be satisfied before an event can be properly handled.


```
REAL WORLD / COMPUTATION
          │
          ▼
        EVENT
    "something changed"
          │
          ▼
          │
 ┌────────┼──────────┐
 │        │          │
 │        │          │
Pure      Token     Message
Signal  
```
- Pure Signal: an operation that assumes no conditions need to be checked or are already satisfied to signal a task. A task will transition to a sleeping state when pending for a pure signal.
- Signal Token: it registers that a condition is true. Represented by an integer, boolean or bit string. A task tests a signal token when pending on an object that carries a token. If the token exists, it is consumed. If not the task either blocks or returns an error, depending on the call.
- Message: complex information. The main difference from a token is not only the payload size, is that the operation of sending a message can affect the sender, while signalling does not alone change the flow of the task which signals. Receiving a message can be non-destructive. 

These definitions are not details. They impact the meaning of operations and should be understood. 


###  Memory Model: Memory is mapped to the physical memory:

We are talking about CPUs with 8-256 KiB of RAM. Application-specific needs for dynamic allocation and deallocation, as well as some kernel mechanisms, make use of an [allocator](https://antoniogiacomelli.github.io/RK0/#memory_allocator) that suits real-time demands: fixed-size blocks, word-aligned, O(1). 

#### 4. Programming with RK0: 

Shared-state and message-passing are supported. In theory, you could use both, but that would be counterintuitive, as they are different ways of thinking of an application design and would probably just complicate things, mainly when ownership is a matter. The application.c in the repo has many examples.

***


### Target applications (and non-target):

* RK0 is a suitable system whose quality of service degrades quickly when not meeting time constraints. Tasks can't be unaware of each other and are actually cooperating concurrent units. The solution is domain-dependent. The hardware is domain-dependent. The deployed application was tested and is trusted. This is the typical closed model that most real-time critical applications fit. 
 
* It doesn't target any solution that until recently was handled by MMU-equipped, moderately powerful devices, running tailored full-fledged OSes (historically BSDs, until Linuxes prevailed); anything that faces it on the web, exposing to a high attack surface.

***

### Functional [Requirements mapping to test cases](https://github.com/antoniogiacomelli/RK0/wiki/Requirements-Mapping) 

Every modular mechanism has a list of requirements identified by a unique ID, along with a unit test case.

***

### Simulating with Pthreads or Win32 API

#### Pthreads 
Linux and macOS can run RK0 as a native process using the Pthreads simulator.
Each RK task runs in a host thread while RK0 retains control of priorities,
blocking, timeouts, and tick preemption.

```bash
make pthread-test
make pthread
./build/pthread/debug/rk0_demo
```

See `arch/pthread/README.md` for make variables,
configuration, and host API constraints.

#### Quick Start: Visual Studio / Win32

RK0 also runs as a native Windows console application, using the Win32 API to
simulate task contexts, interrupt masking, and tick interrupts. Install Visual
Studio 2022 with Desktop development with C++, including its Windows SDK and
CMake tools. Double-click win32.cmd to generate and open a Visual Studio
solution.

From a developer command prompt, generate and test an x86 solution with:

```shell
cmake -S . -B build/win32/vs -G "Visual Studio 17 2022" -A Win32
cmake --build build/win32/vs --config Debug
ctest --test-dir build/win32/vs -C Debug --output-on-failure
build\win32\vs\Debug\rk0_demo.exe
```
This port targets x86 / Win32, including on 64-bit Windows. RK0's current
kernel data layout requires 32-bit pointers. See
[the Win32 port guide](https://github.com/antoniogiacomelli/RK0/wiki/Home/arch/win32/README.md) for configuration, debugging, and
host API constraints.

***

### Q&A

*Q: Why is there no release yet?*

_A: A release is serious stuff. v1.0.0 will come when I can push:_

* _a good Trace mechanism (a UART trace is operational, but I am targeting something better)_

* _can provide meaningful and honest system characterisation (the Wiki has meaningful measurements, although I want to raise the bar)_

* _the test harness in a way it works for any potential contributors (it [works](https://github.com/antoniogiacomelli/RK0/actions/workflows/ci.yml) on my computer)_

*Q: Why only Cortex-M?*

_A: This is a one-person project. I chose the industry workhorse. Ports to other architectures are **very welcome**._
 