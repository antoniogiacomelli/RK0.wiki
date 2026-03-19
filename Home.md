
<h1 align="left"><em>RK0: The Real-Time Kernel '0'</em></h1>

The [Docbook](https://antoniogiacomelli.github.io/RK0/) provides design internals, design choice rationale, some theory and rich usage examples. 

---

### **Zero: Not a minimal RTOS...**
<img src="https://github.com/user-attachments/assets/5d5a15bf-9a3b-4abb-94f7-6449243e8948" width="10%" align="right" alt="image">

It is neither minimal nor an RTOS in the strict sense. It is a real-time kernel – or Executive – which services embody policy for the recurring coordination problems of real-time system design. That does not remove choice; it makes choosing easier, because the APIs [convey meaning](https://github.com/antoniogiacomelli/RK0/wiki/Service-Semantics). The result is analysable execution progress and a no-surprises programming model.

>_RK0_ supports both shared-state and message-passing paradigms. The [application example](https://github.com/antoniogiacomelli/RK0/blob/main/app/src/application.c) showcases this
duality.

### **[Execution model](https://kernel0.org/2025/05/16/about-processes-tasks-and-threads/)**

* The Execution Image is a _single-process_. Roughly, we enable concurrency over a single process by composing a thread of execution with a unique portion of the running stack. This _composition_ gives us a _schedulable unit_, we chose to call a _Task_:
   * User Tasks and System Tasks have the same privilege, while running on separate stack pointers.
   * Rationale for both decisions are on the Docbook.   


### Memory Model

* Memory is mapped to the physical memory - we are talking about CPUs on the range of 8-256 KiB of RAM. 

* Tasks are strictly allocated on compile time.  Cannot be created on runtime, fork, or join. 

* Application-specific needs for dynamic allocation and deallocation, as well as some kernel mechanisms, make use of an allocator that suits real-time demands: fixed-size blocks, word-aligned, O(1). 


### Where RK0 fits and where it doesn't

* RK0 is suitable systems which quality of service degrades quickly when not meeting time constraints. Tasks can't be unaware of each other and are actually cooperating concurrent units. The solution is domain-dependent. The hardware is domain-dependent. The deployed application was tested and is trusted. This is the typical closed-model which most real-time critical applications fit. 
 
* It doesn't target any solution that until recently was handled by MMU equipped, moderately powerful devices, runnning tailored full-fledged OSes (historically BSDs, until Linuxes prevailed); anything that face it on the web, exposing to high attack surface.

***

---

## Answers

*Q: Why there is no release yet?*

_A: A release is serious stuff. v1.0.0 will come when I can push:_

* _a good Trace mechanism (it is ongoing)_

* _can provide meaningful and honest system characterisation (it is ongoing)_

* _the test harness in a way it works for any potential contributors (it [works](https://github.com/antoniogiacomelli/RK0/actions/workflows/ci.yml) on my computer)_

