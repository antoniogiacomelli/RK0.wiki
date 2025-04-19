# 🐧 Debugging on Linux (Debian-based)


---

### Install Dependencies

```bash
sudo apt update
sudo apt install gcc-arm-none-eabi qemu-system-arm make
```

For Debian-based you install and use
```bash
sudo apt install gdb-multiarch # not gdb-arm-none-eabi
```
 

---

### Text Debug Flow

```bash
make qemu-debug   # starts QEMU and waits for GDB
```

Open another terminal:

```bash
gdb-multiarch  build/armv7m/rk0_demo.elf -ex 'target remote localhost:1234'

```

![image](https://github.com/user-attachments/assets/6f963a37-4103-4e05-9e13-8b1efced7133)




