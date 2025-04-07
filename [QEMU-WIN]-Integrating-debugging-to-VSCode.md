# Debugging with VS Code on Windows

_The building system as provided is text-based GDB. This is how you can attach it to an VSCode on Windows._

Note:
There are several ways to do this. I ensured that no changes to the provided Makefiles are needed, while having an integrated environment, so I set up MSYS2 Bash as the default terminal for VSCode instead of PowerShell. 


To be allowed to step through debugging while seeing the output window - as an actual RS232 terminal - we run `make qemu-debug` and launch VSCode to attach to GDB server.

Below is a description:



## TOOLS

- Chocolatey for Package manager
- ARM-Embedded toolchain
- MSYS2/MINGW64 for a UNIX environment

1. **Install Chocolatey** - Windows package manager
   ```
   Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
   ```

2. **Install ARM Embedded Toolchain**
   ```
   choco install gcc-arm-embedded
   ```

3. **Install MSYS2**
   ```
   choco install msys2
   ```

4. **Install QEMU**
   ```
   choco install qemu
   ```

5. On VSCode install extensions:
   - C/C++ Extension
   - Cortex-Debug Extension

## Configure VS Code Terminal as MSYS2 Bash

On VSCode settings, 

1. Search for "terminal.integrated.profiles.windows"
2. Add MSYS2 profile to settings.json:
   ```json
   "terminal.integrated.profiles.windows": {
       "MSYS2 Bash": {
           "path": "C:\\msys64\\usr\\bin\\bash.exe", // check your path
           "args": ["--login", "-i"],
           "env": {
               "MSYSTEM": "MINGW64",
               "CHERE_INVOKING": "1"
           }
       },
   
   ```
4. Set MSYS2 as default terminal:
   ```json
   "terminal.integrated.defaultProfile.windows": "MSYS2 Bash"
   ```

## SET PATH FOR ARM EMBEDDED TOOLCHAIN ON MSYS2 ENVIRONMENT

Since we had installed the ARM EMBEDDED package on Windows using **Chocolate*y***, we need to export its path to the MSYS2 environment.
Alternatively, you could install the ARM EMBEDDED package using _pacman_ on MSYS2. 

On MSYS2 bash edit (standard is `nano`) your `~/.bashrc` adding:

   ```bash
   export PATH=$PATH:/c/ProgramData/chocolatey/bin # check your path
   ```
 Save and reload:

 ```bash
   source ~/.bashrc
   ```

## Configure Debugging

1. Create .vscode/launch.json:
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
If you wish you can use the standard `cppdbg` making sure ARM Embedded toolchain is on your Windows PATH environment variable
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
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    

   ```

## RUNNING

1. **Start QEMU in Debug Mode**
   - In MSYS2 terminal:
   ```bash
   make qemu-debug
   ```

2. **Connect Debugger**
   - Now in VSCode press F5 and debug normally.
 
![image](https://github.com/user-attachments/assets/791f90e7-09e5-4269-81eb-f3b2fe26ea8c)


