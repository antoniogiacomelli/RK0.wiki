# Prototyping boards

RK0 does work in real hardware and has been tested in several boards based on ARMv6/7M, some of them:

- STM32F0 Discovery (Cortex-M0)
- Nucleo-F030R8 (Cortex-M0)
- Nucleo-G071RB (Cortex-M0+)
- Nucleo-F103RB (Cortex-M3)
- Nucleo-F401RE (Cortex-M4F)
- Nucleo-F767ZI (Cortex-M7)
- Arduino DUE (Cortex-M3)


> Though these versions are outdated, the overall file organisation is similar across versions.

## RK0 v0.60.0 / Nucleo-F103RB (CM3) 

This package was made using the STM32 BSP for this board.
Anyway, you are not locked to any specific IDE. 
The provided Makefile builds the image and flashes, using either ST-LINK or J-LINK.

📦 [Download .zip](https://kernel0.org/wp-content/uploads/2026/08/RK0_V0600_NUF103RB.zip)

`README.md` contains specific instructions for VSCode. You might use it as a general guideline for other IDEs.

***
