_(a) 0 ∈ N. _
_(b) ∀ n ∈ N, S(n)=(n+1)∈ N. _
_(c) ∄ n ∈ N such that S(n)=0._
_(Giuseppe Peano, 1889)_

## **_About software, systems, and the so-called “software engineering”_**

The embedded software ecosystem has increasingly been pushed toward a framework-centric view — the belief that we can assemble systems by pulling modules and abstractions long developed for hosted, purely transformative software.

As a result, microcontrollers with 24 KiB of RAM now carry device trees, and “bare metal” is often treated as a derogatory term, reduced to “toaster firmware”.

This shift is not only counterproductive; it is also intellectually corrosive. It replaces the craft of programming the computer with the act of programming on top of a system. In doing so, it deprives embedded systems programming of what has always made it pleasant, challenging, and deeply rewarding.

Those working with small machines can still experience some of the joy felt by the pioneers of the 1960s and 1970s, when operating systems were built for machines no larger than a piano — where every decision had tangible, physical consequences.

I have genuine respect for anyone who builds software, regardless of approach. However, I have little technical sympathy for claims of a “holy grail” or a universal gospel. While the software industry at large struggles under the weight of its own abstractions, many of the very same recipes are now reintroduced into embedded systems as if they were novelty. They are not.

In the early 1990s, Rob Pike declared systems programming dead. It is not. It survives — and thrives — in embedded systems software.

⸻

## _**The Real-Time Kernel ‘0’**_

RK0 stems from a long-standing engagement with systems programming, operating systems, and real-time design. 
Embedded systems operate along two inseparable dimensions: data and time. 

RK0 has no gospel and no ambition to suit every embedded application. Instead, it is a curated set of consolidated computer science concepts, interpreted from an embedded real-time perspective.

Its purpose is not to hide complexity behind fashionable abstractions, but to make system behavior explicit, deterministic, and analyzable — so software remains accountable to the hardware and physical processes it controls.