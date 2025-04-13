## 👹  Debugging on macOS (VSCodium + QEMU)

On macOS, I encountered an issue where the standard `cppdbg` debugger type would not attach to GDB.  
Using the `cortex-debug` extension solved the problem — I haven't investigated why.

Since macOS provides a UNIX environment by default, setup is straightforward.  
I used **VSCodium**, but this also applies to standard **VS Code**.

Unlike on Windows, you can launch QEMU directly from the IDE — no need for manual terminal steps.

---

### 🛠 `tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build RK0 for Cortex-M3",
      "type": "shell",
      "command": "make m3",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": []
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
          "beginsPattern": "Starting QEMU in debug mode",
          "endsPattern": "Connect with"
        }
      }
    },
    {
      "label": "Clean Project",
      "type": "shell",
      "command": "make clean",
      "problemMatcher": []
    }
  ]
}
```

---

### 🐞 `launch.json`

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RK0 in QEMU",
      "cwd": "${workspaceRoot}",
      "executable": "${workspaceRoot}/Build/rk0_app.elf",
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

### 📦 Installing Dependencies

#### 🔧 ARM Embedded Toolchain

```bash
brew tap ArmMbed/homebrew-formulae
brew install arm-none-eabi-gcc
```

#### 🖥️ QEMU

```bash
brew install qemu
```

---

You now have an integrated debug setup using **Cortex-Debug** with **QEMU** for RK0 on macOS 🍏
