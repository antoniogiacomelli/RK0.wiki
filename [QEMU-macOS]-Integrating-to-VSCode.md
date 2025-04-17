# 👹 Debugging with VSCodium on macOS

This guide demonstrates how to debug RK0 using **QEMU** and **VSCodium** (or **VS Code**) on macOS.

> Unlike Windows, macOS provides a UNIX-like shell out of the box — no extra terminal configuration required.
> 
> The `cortex-debug` extension is **recommended**, since `cppdbg` often fails to attach to GDB correctly.

---

## Tools Used

- Homebrew (package manager)
- ARM Embedded Toolchain
- QEMU for ARM
- VSCodium / VS Code with extensions:
  - **C/C++**
  - **Cortex-Debug**

---

## Installing Dependencies

### ARM Embedded Toolchain

```bash
brew tap ArmMbed/homebrew-formulae
brew install arm-none-eabi-gcc
```

### QEMU

```bash
brew install qemu
```

---

## Building RK0

Run from the RK0 project root:

```bash
make ARCH=armv6m      # or armv7m
```

To debug:

```bash
make qemu-debug-armv6m   # or qemu-debug-armv7m
```

This will start QEMU and open a GDB server on `localhost:1234`.

---

## Configure VS Code / VSCodium

### `tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build RK0 for ARMv7-M",
      "type": "shell",
      "command": "make ARCH=armv7m",
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "Start QEMU in Debug Mode",
      "type": "shell",
      "command": "make qemu-debug-armv7m",
      "isBackground": true,
      "problemMatcher": {
        "pattern": {
          "regexp": "."
        },
        "background": {
          "activeOnStart": true,
          "beginsPattern": "Start GDB with:",
          "endsPattern": "localhost:1234"
        }
      }
    }
  ]
}
```

### `launch.json`

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 (QEMU on macOS)",
      "cwd": "${workspaceFolder}",
      "executable": "${workspaceFolder}/build/armv7m/rk0_demo.elf",
      "request": "attach",
      "type": "cortex-debug",
      "servertype": "external",
      "gdbTarget": "localhost:1234",
      "gdbPath": "arm-none-eabi-gdb",
      "device": "Cortex-M3",
      "runToEntryPoint": "main",
      "preLaunchTask": "Start QEMU in Debug Mode"
    }
  ]
}
```

> 🔁 Adjust the architecture and paths accordingly if using ARMv6-M (`armv6m`).

---

## Running

1. Build and start QEMU in the background using the Run Panel (⏵).
2. Launch the **Debug** configuration — VSCodium will attach to QEMU.

![UART + GDB integration](https://github.com/user-attachments/assets/791f90e7-09e5-4269-81eb-f3b2fe26ea8c)
*VSCodium attached to QEMU GDB server, UART output visible.*

