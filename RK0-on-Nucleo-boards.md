# Prototyping boards

RK0 does work in real hardware and has been tested in several boards based on ARMv6/7M, some of them:

- STM32F0 Discovery (Cortex-M0)
- Nucleo-F030R8 (Cortex-M0)
- Nucleo-G071RB (Cortex-M0+)
- Nucleo-F103RB (Cortex-M3)
- Nucleo-F401RE (Cortex-M4F)
- Nucleo-F767ZI (Cortex-M7)
- Arduino DUE (Cortex-M3)

## STM32CubeIDE projects
STM32CubeIDE projects are quick integrations of RK0 executive to the standard generated STM environment.
You might only need to import the project using the [IDE](https://www.st.com/en/development-tools/stm32cubeide.html) (Win/Linux/macOS).

The debugger configuration is assuming a debug pod updated to SEGGER J-LINK firmware. If not the case, just reconfigure the Debug Launch.


## RK0 v0.9.8 / Nucleo-F103RB (CM3) 

This package was made using the STM32 BSP for this board.
Although you are not locked to any specific IDE. 
There is Makefile to build the image and flash to the device using OpenOCD.


📦 [Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2026/01/rk0_v098_nuf103rb.zip)

Below instructions:

### Setup

* ARM Embedded Toolchain

  * Already covered on the QEMU wiki

> Note the Makefile assumes the firmware in the debug pod is *JLink*. 
> Segger JLink provides better debugging capabilities than the ST-Link.
> You can find out how to update your firmware here: https://www.segger.com/products/debug-probes/j-link/models/other-j-links/st-link-on-board/

### OpenOCD

*Open On-Chip Debugger* is used to _flash_ the image on the chip.

  * Linux (Debian-based):

```bash
sudo apt install openocd
```

  * macOS

```shell
brew install openocd # or open-ocd
```

  * Windows
    
_Use WSL (apt) or MSYS2 (pacman)_.

(Windows-only: create a project on STM32CubeIDE for the NUCLEO-F103RB board and re-use the file tree).

### Using it

I assume you have the board with the jumpers correctly connected for flashing and debugging (that is the way it is delivered).

#### Configuring the kernel

In `kconfig.h` you set the macro `RK_CONF_SYSCORECLK` to `0` so the kernel will use the CMSIS standard `SystemCoreClock` variable as its reference clock.
The macro `RK_CONF_SYSTICK_DIV` sets the divisor for configuring the Kernel Tick interval. 
Other important configurations as wich services are enabled, error checking, the number of tasks and the maximum priority are also to be configured in `kconfig.h`, and the file 
is quite well documented.

#### Building and flashing

You use `make all` (optionally with `BUILD=RELEASE` -- but it will remove debug symbols.)

Then, with the board connected issue `make flash`. You should see the OpenOCD output:

```shell
% make flash
Flashing build/rk0_demo.bin via J-Link / OpenOCD …
openocd \
            -f interface/jlink.cfg \
            -c "transport select swd" \
            -f target/stm32f1x.cfg \
            -c "adapter speed 1000" \
            -c "init; reset halt;" \
            -c "flash write_image erase build//rk0_demo.bin 0x08000000" \
            -c "verify_image       build//rk0_demo.bin 0x08000000" \
            -c "reset run; shutdown"
Open On-Chip Debugger 0.12.0
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
swd
adapter speed: 1000 kHz

Info : J-Link STLink V21 compiled Aug 12 2019 10:29:20
Info : Hardware version: 1.00
Info : VTarget = 3.300 V
Info : clock speed 1000 kHz
Info : SWD DPIDR 0x1ba01477
Info : [stm32f1x.cpu] Cortex-M3 r1p1 processor detected
Info : [stm32f1x.cpu] target has 6 breakpoints, 4 watchpoints
Info : starting gdb server for stm32f1x.cpu on 3333
Info : Listening on port 3333 for gdb connections
[stm32f1x.cpu] halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08003db8 msp: 0x20005000
Info : device id = 0x20036410
Info : flash size = 128 KiB
Warn : Adding extra erase range, 0x080032c4 .. 0x080033ff
auto erase enabled
wrote 12996 bytes from file build//rk0_demo.bin in 0.811253s (15.644 KiB/s)

verified 12996 bytes in 0.203253s (62.441 KiB/s)

shutdown command invoked
```

For a instant check, use a terminal connected on the proper tty @ 115200/8N1.

<img width="757" height="312" alt="image" src="https://github.com/user-attachments/assets/ea436e97-0099-488c-b82b-d4c448f62af6" />


### STM32Cube IDE Project for Nucleo-F030R8 (CM0 / RK0 v0.8.5)

Nucleo-F030R8 is a tiny (8KiB RAM/64KiB Flash) Cortex-M0 based board. Launch debugging assumes SEGGER J-LINK.

v0.8.5 is ARMv6M only.

📦 [Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2025/12/rk0_085_nuf030r8_cube-1.zip)

### STM32Cube IDE Project for Nucleo-F401RE (CM4F / RK0 v0.8.0-dev)

An STM32Cube exported project of _RK0 v0.8.0-dev_ integrated to a _Nucleo F401RE_ board.


📦 [Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2025/10/rk0_080_f401re_cube.zip)


![image](https://kernel0org.wordpress.com/wp-content/uploads/2025/10/stm32f401remacos.png)


***

