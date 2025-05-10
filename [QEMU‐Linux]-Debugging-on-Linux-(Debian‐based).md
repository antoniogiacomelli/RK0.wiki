# 🐧 Debugging on Linux (Debian-based)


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

