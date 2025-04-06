# RK0 RTOS Debugging with VS Code on Windows

Note:
There are several ways to do this. I ensured that no changes to the Makefiles were needed by using MSYS2 Bash as the default terminal for VSCode instead of PowerShell. 
Since I had installed the ARM EMBEDDED package on Windows using Chocolate, I exported the path to the MSYS2 environment.
Alternatively, you could install the ARM EMBEDDED package using _pacman_ on MSYS2. 

To be allowed to step through debugging while seeing the output window - as an actual RS232 terminal - we run `make qemu-debug` and launch VSCode to attach to GDB server.

Below is a description:



## TOOLS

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

5. **Install Visual Studio Code and Extensions**
   - [[VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)
   - C/C++ Extension
   - Cortex-Debug Extension

## Configure VS Code Terminal

1. Open VS Code settings (Ctrl+,)
2. Search for "terminal.integrated.profiles.windows"
3. Add MSYS2 profile to settings.json:
   ```json
   "terminal.integrated.profiles.windows": {
       "MSYS2 Bash": {
           "path": "C:\\msys64\\usr\\bin\\bash.exe",
           "args": ["--login", "-i"],
           "env": {
               "MSYSTEM": "MINGW64",
               "CHERE_INVOKING": "1"
           }
       },
       // other profiles...
   }
   ```
4. Set MSYS2 as default terminal:
   ```json
   "terminal.integrated.defaultProfile.windows": "MSYS2 Bash"
   ```

## SET PATH FOR ARM EMBEDDED TOOLCHAIN ON MSYS2 ENVIRONMENT

1. Open MSYS2 terminal
2. Edit ~/.bashrc:
   ```bash
   nano ~/.bashrc
   ```
3. Add ARM Toolchain to PATH:
   ```bash
   export PATH=$PATH:/c/ProgramData/chocolatey/bin
   ```
4. Save and reload:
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
If you wish you can use the standard `cppdbg` making sure ARM Embedded tool chain is on your Windows PATH environment variable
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
 
![image](https://github.com/user-attachments/assets/4e61ee79-bdba-4f75-8abf-1680f4a96042)
