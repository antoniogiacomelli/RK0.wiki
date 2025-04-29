<h1 align="left">RK0 running on QEMU<img src="https://github.com/user-attachments/assets/5d5a15bf-9a3b-4abb-94f7-6449243e8948" width="10%" align="center" alt="image"></h1>



**This page describes how to run RK0 on an emulated ARMv7M CPU**

---

#### ⚠️  QEMU 10.0 (tag 22-Apr-2025) is incompatible with the RK0 `lm3s6965evb` target  

- The upstream QEMU 10.0 release (tagged 22 Apr 2025) introduces M-profile/NVIC changes that crash the `lm3s6965evb` board *before your RK0 firmware even starts*.  

- The fault is entirely in the new QEMU code.

-  Until upstream fixes the regression, build or install **QEMU 9.2.x**.

---

## Requirements

- ARM GCC Toolchain (`arm-none-eabi-gcc`)
- QEMU for ARM (`qemu-system-arm`)

:information_source:  The standard C lib within ARM GCC toolchain is Newlib. It is not included with RK0 source code.

## Target Platforms

This configuration supports two QEMU machine models:

- **ARMv7-M (Cortex-M3)**: `lm3s6965evb` (TI Stellaris LM3S)

> ❌ **DEPRECATED** micro:bit ARMv6M emulated platform is failing. These failures **do not happen on real Cortex-M0 hardware**.



## File Structure

```text
├── app/
│   ├── armv6m/           # Application code for Cortex-M0
│   │   ├── inc/
│   │   └── src/
│   └── armv7m/           # Application code for Cortex-M3
│       ├── inc/
│       └── src/
├── arch/
│   ├── armv6m/           # ARMv6M port
│   │   ├── kernel/
│   │   │   ├── inc/
│   │   │   └── src/
│   │   └── linker.ld
│   └── armv7m/           # ARMv7M port
│       ├── kernel/
│       │   ├── inc/
│       │   └── src/
│       └── linker.ld
├── core/
│   ├── inc/
│   └── src/
├── build/                # Output directory (created automatically)
└── Makefile              # Cross-platform build system with QEMU targets
```

## Building and Running

To build and run for ARMv7-M (Cortex-M3):

```bash
make ARCH=armv7m qemu
```

To start in debug mode:

```bash
make ARCH=armv7m qemu-debug  
```

Then connect with GDB in a second terminal:

```bash
arm-none-eabi-gdb build/rk0_demo.elf -ex "target remote localhost:1234"
```

## Customising the Application

The kernel expects a platform-specific application under `app/<arch>/`. You may define your tasks in `application.c` and configure the kernel in:

- `<arch>/inc/kconfig.h`
- `<arch>/inc/kenv.h`

## Screenshots

Here’s RK0 running on QEMU, showing UART output via GDB semihosting (QEMU 9.2.0 / macOS 15.2):

![UART output shown in GDB TUI mode](https://github.com/user-attachments/assets/9059c565-80ba-4829-9a45-683f4a7312c2)

Debugging from VSCodium:

![GDB session in VSCodium using Cortex-Debug](https://github.com/user-attachments/assets/b9074038-06b3-49ee-a693-1fe4ee3568a9)


📖 See the Wiki pages that describe how integrate VSCode with QEMU+GDB for a unified debugging environment