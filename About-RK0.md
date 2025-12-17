
## **_About software, systems, and the software engineering as we know it_**

The embedded software ecosystem has increasingly been pushed toward a framework-centric view — the belief that we can assemble systems by pulling modules and following what has been long developed for hosted, purely transformative software.

As a result, microcontrollers with 24 KiB of RAM now carry device trees, and “bare metal” is often treated as a derogatory term, reduced to “toaster firmware”.

Creating a computer system is what makes embedded so interesting. It is different from programming on the top of a system that runs on a computer.

In the embedded realm, we can still experience some of the joy, all those names from the 1960s and 1970s have experienced, crafting operating systems for machines no larger than a piano — when they had to tame the machine. Stiching software and hardware.

I have genuine respect for anyone who builds software, regardless of approach. However, I have little technical sympathy for gospel. While we see overall software deteriorating, many of the very same recipes are now taking place into embedded systems as if they were novelty. They are not. 

In the early 1990s, Rob Pike declared systems programming dead. It is not. It is alive in embedded.

⸻

## _**The Real-Time Kernel ‘0’**_

_0 ∈ N_.

RK0 stems from a long-standing engagement with systems programming, operating systems, and real-time design. 
Embedded systems operate along two inseparable dimensions: data and time. It twists any 'XYZ' acronym clean or virtuous design rule we read everywhere. 

RK0 has no gospel and no ambition to suit every embedded application. Instead, it is a curated set of consolidated software system concepts, with an embedded real-time perspective.

Its purpose is not to hide complexity behind fashionable abstractions, but to make system behavior explicit, deterministic, and analyzable — so software remains accountable to the hardware and physical processes it controls.