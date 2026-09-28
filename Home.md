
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

### The [Execution model](https://kernel0.org/2025/05/16/about-processes-tasks-and-threads/): 

The Execution Image is a _single-process_. Roughly speaking, we enable concurrency within a single process by composing a thread of execution with a unique portion of the running stack. This _composition_ gives us a _schedulable unit_, which we chose to call a _Task_. System Tasks and User Tasks have different stack pointers, but user tasks run privileged. The rationale for this choice is in the Docbook; to summarise, it is a choice of non-compromising analysability and responsiveness for the given target systems. The rationale behind this choice is detailed in the Docbook.  Essentially, it’s about maintaining analysability and responsiveness given the target systems: constrained firms and hard real-time application-specific computers. 
 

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


In particular, RK0 clearly distinguishes between time and control and/or data planes.


### Events: Pure Signals, Signal Tokens and Messages

An Event is a state change that the software could sense. Now it needs to be represented as a logical entity.
RK0 clearly distinguishes between _Pure Signals, Signal Tokens and Messages_. 

- A _Pure Event_, in RK0 we call a **_Pure Signal_**, is realised as an operation of _signalling_: it has an 
effect on tasks already waiting for that signal. As it does not record anything, a task does not 'test' for 
a pure signal; it switches to a WAITING state until another task/ISR wakes it (or it times out). Thus, 
pure signals can be lost if the signaller races ahead of the waiting task. 

- A _Condition_ or a _Predicate_, which we call a **_Signal Token_**, is a _mark_
that keeps track that an event has happened. The meaning of a signal token 
is sometimes fully determined by the kernel object in which it is registered. A task tests for a 
signal token. If it has happened, **_it is consumed_.** If it has not happened yet, in most cases 
the task chooses to wait using `FOREVER` or a given `N` ticks -- or to give up using `NO_WAIT`.
A person walks by, the lights turn on. The person takes distance; the lights turn off.


- A **_Message_** is complex information. Sending a message differs from sending a signal in several 
ways. The meaning of a message is
normally somehow attached to the object it is registered to, but it might not be the case -- 
that is to say, a message can never be completely defined by the object where it is registered. 
It needs to be interpreted. 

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

For example, a Mailbox might be associated with a specific sensor read (e.g., `pressurePascalMbox`) or might convey arbitrary sensor reads following a message protocol `sensedDataMbox` that must be parsed to identify what the former already made implicit (a pressure and its units). A counter semaphore `messagesWaiting` must be `3` when 3 messages are pending. An Event Register might have the 5th and 8th bits high to indicate airflow is below a certain range and humidity is above the desired. 

The crucial difference between a Signal Token and a Message, though, is that a Signal Token, when received, _is always consumed_. This differs from most kernels, which typically provide some kind of service where you might receive a registered event (a Signal Token) react to the notification and KEEP it. 

The rationale in RK0 is that otherwise we could classify everything as a Message: a Token would be a degenerated 1-bit message.

Therefore, sending and receiving _Pure Signals_, _Signal Tokens_, and _Messages_ are not prone to blurring. This is very important for the interaction-based service design RK0 aims for. 

 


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

### Q&A

*Q: Why is there no release yet?*

_A: A release is serious stuff. v1.0.0 will come when I can push:_

* _a good Trace mechanism (a UART trace is operational, but I am targeting something better)_

* _can provide meaningful and honest system characterisation (the Wiki has meaningful measurements, although I want to raise the bar)_

* _the test harness in a way it works for any potential contributors (it [works](https://github.com/antoniogiacomelli/RK0/actions/workflows/ci.yml) on my computer)_

*Q: Why only Cortex-M?*

_A: This is a one-person project. I chose the industry workhorse. Ports to other architectures are **very welcome**._
 