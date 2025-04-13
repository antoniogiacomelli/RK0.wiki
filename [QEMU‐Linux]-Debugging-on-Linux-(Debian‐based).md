🐧 Debugging on Linux (Debian-based) 

> This setup is untested but is expected to work similarly to macOS.  
> Feedback welcome.

If you're on Linux, you're probably not using VS Code anyway *(bad for you)* — but here's how it would work.

---

### 🛠 Install Dependencies

```bash
sudo apt update
sudo apt install gcc-arm-none-eabi gdb-multiarch qemu-system-arm make
```

---

### 🧪 Terminal Debug Flow (No IDE)

```bash
make qemu-debug
arm-none-eabi-gdb Build/rk0_app.elf
```

Inside GDB:

```gdb
target remote :1234
```

If using `gdb-multiarch`:

```gdb
set architecture arm
```

---

### 🧌 If You're Using VS Code (somehow)

Use the same `launch.json` and `tasks.json` as in the macOS section.  
It's the same process, just with a GUI.

---

_vim, vi e fui embora_