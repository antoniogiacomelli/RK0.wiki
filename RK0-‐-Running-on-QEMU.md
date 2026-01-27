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

## Target platform

- **ARMv7-M (Cortex-M3)**: `lm3s6965evb` (TI Stellaris LM3S)


## File Structure

```text

├── arch/
│   ├── armv6m/           # ARMv6M port
│   │   └── kernel/
│   │       ├── inc/
│   │       └── src/
|   |
│   └── armv7m/           # ARMv7M port
│        └──kernel/
│           ├── inc/
│           └── src/
├── core/                # System core  
│   ├── inc/
│   └── src/
|
├── app/                 # Application  
│   ├── inc/
│   └── src/
|
├── build/               # Output directory 
└── Makefile             # Build system for QEMU target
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
# for a Debian-based OS, use `gdb-multiarch`
```

## Screenshots

Here’s RK0 running on QEMU, showing UART output via GDB semihosting (QEMU 9.2.0 / macOS 15.2):

![UART output shown in GDB TUI mode](https://kernel0org.wordpress.com/wp-content/uploads/2025/06/qemumacos2-1.png)

Debugging from VSCodium:

![GDB session in VSCodium using Cortex-Debug](https://kernel0org.wordpress.com/wp-content/uploads/2025/06/qemumacos.png)


---

# :green_apple:   Debugging with VSCodium on macOS

This page describes how to debug RK0 using **QEMU** and **VSCodium** (or **VS Code***) on macOS. 

---

## Installing Dependencies

### ARM Embedded Toolchain

```bash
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
make ARCH=armv7m   
```

To debug:

```bash
make qemu-debug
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
      "command": "make qemu-debug",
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

> PS: On macOS, the `cppdbg` debugger type often fails to attach to GDB/LLDB. I use the `cortex-debug` only. I can't say if using pure VSCode (and not VSCodium as I do) would solve the issue.


```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 - ARMv7M",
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


---

## Running

1. Build and start QEMU in the background using the Run Panel.
2. Launch the **Debug** configuration — VSCodium will attach to GDB server.

![image](https://kernel0org.wordpress.com/wp-content/uploads/2025/06/qemumacos.png)


