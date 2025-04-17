
This page describes how to build RK0 to run on emulated Cortex-M platforms using QEMU.

> ⚠️ Microbit ARMv6M emulated platform is failing on some RK0 use-cases. These failures do not happen on real Cortex-M0 hardware and I still could not find a workaround. Recommend trying Cortex-M3 build only.

## Requirements

- ARM GCC Toolchain (`arm-none-eabi-gcc`)
- QEMU for ARM (`qemu-system-arm`)

> Newlib is the C Standard lib for ARM GCC; it is not within the RK0 source code.

## Target Platforms

This configuration supports two QEMU machine models:

- **ARMv6-M (Cortex-M0)**: `microbit` (BBC Microbit)
- **ARMv7-M (Cortex-M3)**: `lm3s6965evb` (TI Stellaris LM3S)

Use `ARCH=armv6m` or `ARCH=armv7m` to select the target.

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
│   ├── armv6m/           # 🐰 ARMv6M port
│   │   ├── kernel/
│   │   │   ├── inc/
│   │   │   └── src/
│   │   └── linker.ld
│   └── armv7m/           # 🐰 ARMv7M port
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

To build and run for ARMv6-M (Cortex-M0):

```bash
make ARCH=armv6m qemu
```

To start in debug mode:

```bash
make ARCH=armv7m qemu-debug   # or qemu-debug-armv6m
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