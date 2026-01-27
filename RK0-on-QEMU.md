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


##  🍎 macOS
This page describes how to debug RK0 using **QEMU** and **VSCodium** (or **VS Code***) on macOS. 

---

### Installing Dependencies

#### ARM Embedded Toolchain

```bash
brew install arm-none-eabi-gcc
```

#### QEMU

```bash
brew install qemu
```

---

### Building RK0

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

#### `launch.json`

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

### Running

1. Build and start QEMU in the background using the Run Panel.
2. Launch the **Debug** configuration — VSCodium will attach to GDB server.

![image](https://kernel0org.wordpress.com/wp-content/uploads/2025/06/qemumacos.png)

---

##  🟦 Windows

This tutorial shows how to integrate VSCode with GDB+QEMU on Windows. 

---

### Using WSL

The easiest way is using the WSL subsystem.

- In this case, I prefer connecting VSCode to the WSL (and having the source code in the subsystem instead of accessing a /mnt/ partition in Win). 

- Install the same packages as described for [Debian-based Linux](https://github.com/antoniogiacomelli/RK0/wiki/%5BQEMU%E2%80%90Linux%5D-Debugging-on-Linux-(Debian%E2%80%90based))

- For .json files, follow the same [setup for macOS](https://github.com/antoniogiacomelli/RK0/wiki/%5BQEMU-macOS%5D-Integrating-to-VSCode), replacing `arm-none-eabi-gdb` for `gdb-multi-arch`.

- You call `code` from the WSL bash terminal. It will dispatch the VSCode installed on your Windows:
```bash
antonio@winbox:~$ uname -a
Linux winbox 5.15.167.4-microsoft-standard-WSL2 #1 SMP Tue Nov 5 00:21:55 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
antonio@winbox:~$ which code
/mnt/c/Users/anton/AppData/Local/Programs/Microsoft VS Code/bin/code
```

![image](https://github.com/user-attachments/assets/3588341c-4af5-4894-a050-9c8a6985ca4d)
*VSCode forwarded to WSL and GDB server*

## The following steps work if you do not wish to use WSL for some reason

To be compatible with the Makefile, these steps install a UNIX-like bash environment for Windows (MSYS2), configure it, and set MSYS2 bash as the VSCode terminal.

### Use MSYS2/MINGW64

1. **Install Chocolatey**

At a _Win PowerShell_:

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

### Set PATH for ARM Toolchain in MSYS2

Edit your MSYS2 `~/.bashrc`:

```bash
export PATH=$PATH:/c/ProgramData/chocolatey/bin  # adjust path if needed
```

Then reload:

```bash
source ~/.bashrc
```

---

### Configure Debugging in VS Code

_Install the extensions `cortex-debug` and `C/C++`._


### Option 1: Using Cortex-Debug

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 (QEMU ARMv7-M)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "external",
      "gdbPath": "arm-none-eabi-gdb", 
      "cwd": "${workspaceRoot}",
      "executable": "${workspaceRoot}/build/armv7m/rk0_demo.elf",
      "armToolchainPath": "C:/ProgramData/chocolatey/bin",
      "device": "Cortex-M3"
    }
  ]
}
```

---

#### Option 2: Using `cppdbg`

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

## Running

1. **Start QEMU in Debug Mode**

```bash
make qemu-debug
```

2. **Launch Debugger in VS Code**

Open the Run panel and press `F5`.

---

![UART + GDB integration](https://github.com/user-attachments/assets/791f90e7-09e5-4269-81eb-f3b2fe26ea8c)
*VS Code attached to QEMU GDB server, UART output visible.*

---

## 🐧 Linux (Debian-based) 

(No MS VSCode, after all you use Linux, you use `vim`, `nano`, `pico` – proudly 😄)
(Kidding, if using VSCode just follow the WSL steps, if you are lost)

---

### Dependencies

```bash
sudo apt install gcc-arm-none-eabi qemu-system-arm 
```

>For Debian-based you install and use:

```bash
sudo apt install gdb-multiarch # not gdb-arm-none-eabi
```
 
---

### Text Debug Flow

```bash
make qemu-debug   # starts QEMU and waits for GDB
```

Open another terminal 

```bash
# within the project directory
gdb-multiarch  build/armv7m/rk0_demo.elf -ex 'target remote localhost:1234' 

```

![image](https://github.com/user-attachments/assets/3508f919-06d1-4f9a-ab24-71ae270275c3)
_Debugging on pure text mode on a Gnome terminal._


