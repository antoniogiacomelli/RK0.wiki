# 🐧 Debugging on Linux (Debian-based)


If you're on Linux, you're probably not using VS Code anyway  — but here's how it would work.

---

### Install Dependencies

```bash
sudo apt update
sudo apt install gcc-arm-none-eabi gdb-arm-none-eabi qemu-system-arm make
```

---

### Text Debug Flow

```bash
make qemu-debug    # starts QEMU and waits for GDB
```
Open another terminal:

```bash
make gdb           # connects GDB to the QEMU server
```

---

For VSCode, `launch.json` and `tasks.json` on  macOS section might need minimal to no modification.  

---

