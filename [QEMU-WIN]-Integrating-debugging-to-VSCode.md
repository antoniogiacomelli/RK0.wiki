# 🟦 Debugging with VS Code on Windows

_The build system uses GDB in text mode by default. This guide shows how to connect VS Code to QEMU on Windows._

> There are several ways to do this. This method requires no modification to the Makefiles, and provides an integrated workflow. It configures **MSYS2 Bash** as the default terminal in VS Code (instead of PowerShell).

To debug and view UART output as an RS232 terminal, run `make qemu-debug` and attach VS Code to the GDB server.

---

## 🧰 Tools Used

- [Chocolatey](https://chocolatey.org/) (Windows package manager)
- ARM Embedded Toolchain
- MSYS2 / MINGW64 (UNIX-like shell)
- QEMU for ARM
- VS Code with extensions:
  - **C/C++**
  - **Cortex-Debug**

---

## 🛠 Install Dependencies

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

## ⚙️ Configure MSYS2 as the VS Code Terminal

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

📝 Adjust the path if needed based on your MSYS2 installation.

---

## 🔧 Set PATH for ARM Toolchain in MSYS2

The Chocolatey-installed `arm-none-eabi-gcc` is outside MSYS2’s default path.

Edit your MSYS2 `~/.bashrc`:

```bash
export PATH=$PATH:/c/ProgramData/chocolatey/bin  # adjust path if needed
```

Then reload:

```bash
source ~/.bashrc
```

---

## 🐞 Configure Debugging in VS Code

### Option 1: Using Cortex-Debug

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 (Connect to QEMU)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "external",
      "gdbPath": "arm-none-eabi-gdb",
      "gdbTarget": "localhost:1234",
      "cwd": "${workspaceRoot}",
      "executable": "${workspaceRoot}/Build/rk0_app.elf",
      "armToolchainPath": "C:/ProgramData/chocolatey/bin"
    }
  ]
}
```

---

### Option 2: Using `cppdbg` (if preferred)

```json
{
  "name": "Debug RK0 (cppdbg)",
  "type": "cppdbg",
  "request": "launch",
  "program": "${workspaceRoot}/Build/rk0_app.elf",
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

---

## ▶️ Running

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

## ✅ Notes

- This setup avoids modifying kernel Makefiles
- UART output appears within the GDB session, via QEMU semihosted console
- MSYS2 simplifies integration with GNU Make for future portability
