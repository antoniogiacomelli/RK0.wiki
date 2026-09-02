
<h1 align="left"><em>RK0: The Real-Time Kernel '0'</em></h1>


> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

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

### Getting Acquainted

#### 1. The [Execution model](https://kernel0.org/2025/05/16/about-processes-tasks-and-threads/): 

The Execution Image is a _single-process_. Roughly speaking, we enable concurrency within a single process by composing a thread of execution with a unique portion of the running stack. This _composition_ gives us a _schedulable unit_, which we chose to call a _Task_. System Tasks and User Tasks have different stack pointers, but user tasks run privileged. The rationale for this choice is in the Docbook; to summarise, it is a choice of non-compromising analysability and responsiveness for the given target systems. The rationale behind this choice is detailed in the Docbook.  Essentially, it’s about maintaining analysability and responsiveness given the target systems: constrained firms and hard real-time application-specific computers. 
 

#### 2. [The Design](https://antoniogiacomelli.github.io/RK0/#design_approach)

RK0 has an architecture roughly expressed as two layers -- an Executive that is purely logical, defining _policy_ and a Low-Level layer that defines the mechanisms and can be seen as a software extension of the CPU. 

![Logical layers](https://kernel0.org/wp-content/uploads/2026/02/layeredkernel.png)


It is useful to depict the kernel centred around the Task Control Block and how other data structures are aggregated or composed with it to control execution progress, mediated by the Scheduler Policy.

![RK0 Data Structures](https://kernel0.org/wp-content/uploads/2026/08/rk0_simplified.png)

> A full-blown UML diagram can be seen [here](https://kernel0.org/wp-content/uploads/2026/08/rk0-class.png) (too much information)

Most services are optional. Core services are constrained to:  Partition Memory, Task Event Flags and Sleep/Suspension Delays.

#### 3. [Real-Time Model](https://antoniogiacomelli.github.io/RK0/#real_time_and_communication_model):

The real-time model is part of the design; indeed, it guides choices.  

> Model invariant from which everything else derives: _execution progress is expressed in the application code._

![RK0 Real-Time Model](https://antoniogiacomelli.com/wp-content/uploads/2026/07/rtmodel.jpg) 

In a reactive system an Event is the logical representation of a state change that the software was able to capture. Now this representation will have a control and a data plane. 
RK0 clearly distinguishes between Pure Signals, Signal Tokens and Messages. The choice is inherent to the Event's nature: the best the kernel can do is be unambiguous about the representation and how it impacts 
execution.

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
Must    Until       Within a capacity  < How long evidence of it must survive?
Not     Consumed.   Obeying a policy
 │        │          │
Signal   Signal      Complex data < data plane
         Token
 │        │          │
 ▼        ▼          ▼
wake     accumulate  buffered/unbuffered  < control plane
waiter   up to a limit  
if any          
```

What differs a 1-bit message from a signal token? A signal is always consumed on reception; 
the signaller task never blocks by sending a token. Sending a pure signal and sending an unbuffered message
are two edge cases of how an event can be handled. A pure signal never blocks the sender and registers nothing.
An unbuffered `send()` will block the sender until it matches a `recv()` operation.


#### 3. Memory Model: Memory is mapped to the physical memory:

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

### Q&A

*Q: Why is there no release yet?*

_A: A release is serious stuff. v1.0.0 will come when I can push:_

* _a good Trace mechanism (a UART trace is operational but I am targeting something better)_

* _can provide meaningful and honest system characterisation (the Wiki has meaningful measurements, although I want to raise the bar)_

* _the test harness in a way it works for any potential contributors (it [works](https://github.com/antoniogiacomelli/RK0/actions/workflows/ci.yml) on my computer)_

*Q: Why only Cortex-M?*

_A: This is a one-person project. I chose the industry workhorse. Ports to other architectures are **very welcome**._
