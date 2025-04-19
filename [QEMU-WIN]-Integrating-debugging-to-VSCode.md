# 🟦 Debugging with VS Code on Windows

_The build system uses GDB in text mode by default. This guide shows how to connect VS Code to QEMU on Windows._

> This workflow requires no modification to the Makefile. It configures **MSYS2 Bash** as the default terminal in VS Code and integrates GDB with QEMU semihosting output.

To debug and view UART output as an RS232 terminal, run `make qemu-debug-<arch>` and attach VS Code to the GDB server.

---

## Tools Used


- ARM Embedded Toolchain
- MSYS2 / MINGW64 (UNIX-like shell) or WSL
- [Chocolatey](https://chocolatey.org/) (Windows package manager, if not using WSL)
- QEMU for ARM
- VS Code with extensions:
  - **C/C++**
  - **Cortex-Debug**

---

## Using WSL

> ℹ️ You can integrate WSL to VSCode. https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode

> On WSL terminal you run (assuming you are with the default Ubuntu)

```bash
sudo apt update 
sudo apt install make 
sudo apt install gcc-arm-none-eabi
sudo apt install qemu-system-arm
```

![image](https://github.com/user-attachments/assets/7bba6fae-0950-4166-a65d-b59401d4cdef)

And as you started VSCode from a UNIX terminal,follow the [recipe for the json files](https://github.com/antoniogiacomelli/RK0/wiki/%5BQEMU-macOS%5D-Integrating-to-VSCode#configure-vs-code--vscodium) described for macOS.


## Using MSYS2/MINGW64

1. **Install Chocolatey**

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = `
[System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

2. **Install toolchain and QEMU**

```bash
choco install gcc-arm-embedded
choco install msys2
choco install qemu
```

---

## Configure MSYS2 as the VS Code Terminal

In VS Code:

1. Open **Settings**
2. Search for: `terminal.integrated.profiles.windows`
3. Edit your `settings.json`:

```json
"terminal.integrated.profiles.windows": {
  "MSYS2 Bash": {
    "path": "C:\\msys64\\usr\\bin\\bash.exe",
    "args": ["--login", "-i"],
    "env": {
      "MSYSTEM": "MINGW64",
      "CHERE_INVOKING": "1"
    }
  }
},
"terminal.integrated.defaultProfile.windows": "MSYS2 Bash"
```

---

## Set PATH for ARM Toolchain in MSYS2

Edit your MSYS2 `~/.bashrc`:

```bash
export PATH=$PATH:/c/ProgramData/chocolatey/bin  # adjust path if needed
```

Then reload:

```bash
source ~/.bashrc
```

---

## Configure Debugging in VS Code

### Option 1: Using Cortex-Debug

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 (QEMU ARMv6-M)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "external",
      "gdbPath": "arm-none-eabi-gdb",
      "gdbTarget": "localhost:1234",
      "cwd": "${workspaceRoot}",
      "executable": "${workspaceRoot}/build/armv6m/rk0_demo.elf",
      "armToolchainPath": "C:/ProgramData/chocolatey/bin",
      "device": "Cortex-M0"
    },
    {
      "name": "Debug RK0 (QEMU ARMv7-M)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "external",
      "gdbPath": "arm-none-eabi-gdb",
      "gdbTarget": "localhost:1234",
      "cwd": "${workspaceRoot}",
      "executable": "${workspaceRoot}/build/armv7m/rk0_demo.elf",
      "armToolchainPath": "C:/ProgramData/chocolatey/bin",
      "device": "Cortex-M3"
    }
  ]
}
```

---

### Option 2: Using `cppdbg`

```json
{
  "name": "Debug RK0 (cppdbg - ARMv7M)",
  "type": "cppdbg",
  "request": "launch",
  "program": "${workspaceRoot}/build/armv7m/rk0_demo.elf",
  "miDebuggerPath": "arm-none-eabi-gdb",
  "miDebuggerServerAddress": "localhost:1234",
  "cwd": "${workspaceRoot}",
  "stopAtEntry": false,
  "environment": [],
  "MIMode": "gdb",
  "setupCommands": [
    {
      "description": "Enable pretty-printing for GDB",
      "text": "-enable-pretty-printing",
      "ignoreFailures": true
    }
  ]
}
```

Update the path to match your target architecture if switching to `armv6m`.

---

## Running

1. **Start QEMU in Debug Mode**

```bash
make qemu-debug-armv6m   # or qemu-debug-armv7m
```

2. **Launch Debugger in VS Code**

Open the Run panel and press `F5`.

---

![UART + GDB integration](https://github.com/user-attachments/assets/791f90e7-09e5-4269-81eb-f3b2fe26ea8c)
*VS Code attached to QEMU GDB server, UART output visible.*

---

> ⚠️ ARMv6M emulated platform is failing on some RK0 use-cases. These failures do not happen on real Cortex-M0 hardware and I still could not find a workaround.
