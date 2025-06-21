
## Building system

RK0 does work in real hardware and has been tested in several boards based on ARMV6/7M. These boards include, but are not limited to:

- STM32F0Discovery (Cortex-M0)
- Nucleo STM32F030R8 (Cortex-M0)
- Nucleo STM32G071RB (Cortex-M0+)
- Nucleo STM32F401RB (Cortex-M4F)
- Nucleo STM32F767ZI (Cortex-M7)
- Arduino DUE with (Atmel/Microchip SAM32X8ECortex-M3)

### Here you can find a building system for an STM32F013RB (Cortex M3). The source code includes the STM32 HAL and a Makefile.

[Download .zip](https://kernel0org.wordpress.com/wp-content/uploads/2025/06/rk0_nuf103rb.zip)

### Setup

* ARM Embedded Toolchain

  * Already covered on the QEMU wiki

> Note the Makefile assumes the firmware in the debug pod is *JLink*. 
> Segger JLink provides better debugging capabilities than the ST-Link.
> You can find out how to update your firmware here: https://www.segger.com/products/debug-probes/j-link/models/other-j-links/st-link-on-board/

### OpenOCD

  * Linux:

```bash
sudo apt install openocd
```

  * macOS

```shell
brew install openocd # or open-ocd
```

  * Windows
    
_Use WSL or MSYS2_.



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

### The Demo Application

The demo application is the one depicting one of the most advanced _RK0_ features that is the ability to handle priority inversion within nested locks.

![image](https://kernel0.org/wp-content/uploads/2025/06/prioinvstm32f103rb.png)

_For the record, the extensive use of printf adds code and stack overhead. Nevertheless, I kept the STM32HAL entirely so you can use as a platform. So, the image is quite fat. Anyway, when building, the makefile prints the size of the objects, and you will see _RK0_ itself still keeps the announced footprint (core features compiled for RELEASE!)._

## Using STM32CubeIDE from back to back

You can simply avoid any quirks from dealing with makefiles and deal with the quirks of an EclipseIDE, there are benefits and drawbacks. It facilitates debugging and configuration.

In this [link](https://kernel0.org/deploying-rk0-v0-4-0-on-a-real-board-nucleo-f030r8/) you find a very detailed tutorial to integrate RK0 to a NUCLEOF030R8 using STM32CubeIDE on Windows (it is the same thing for Linux and macOS).

Note that it is an older RK0 version. While there are differences in the file tree and the API, the most important aspects for using the tool apply for deploying RK0 on any NUCLEO BOARD using the IDE.

