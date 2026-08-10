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

# STM32CubeIDE Ready-to-import Projects

These are ready to be imported into the STM32CubeIDE. Note: these are older RK0 versions. 

Still, they can give you a baseline. 

Debugging assumes SEGGER J-LINK. If not, just reconfigure the debugger for ST-LINK.

**Nucleo-F030R8 (Cortex-MO / RK0 v0.8.6-dev)** 📦 [Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2025/12/rk0_085_nuf030r8_cube-1.zip)

**Nucleo-F401RE (Cortex-M4F / RK0 v0.8.0-dev)** 📦 [Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2025/10/rk0_080_f401re_cube.zip)

<img width="750" height="480" alt="image" src="https://github.com/user-attachments/assets/6cf0fe58-9d4f-477f-8422-fb04b0a0620f" />
