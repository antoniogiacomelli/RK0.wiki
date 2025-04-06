On macOS, the issue I had was that the standard debugger type `cppdbg` would not attach to GDB. The `cortex-debug` extension solved the issue —I have not investigated it. 

Anyway, since you have a UNIX environment already, you just need to configure VSCodium - (VSCode must be the same)
And different from Windows you can launch from the IDE, instead of two-steps (launch from terminal, then attaching to gdb)

> tasks.json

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

> launch.json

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

- To install ARM Embedded Environment:

```shell
brew tap ArmMbed/homebrew-formulae
brew install arm-none-eabi-gcc
```

- qemu:

```shell
brew install qemu
```


> "It works on my computer."
