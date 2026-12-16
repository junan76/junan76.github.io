---
date: '2026-10-12T12:40:44+08:00'
draft: false
title: '调试linux内核模块'
summary: 'linux 系统启动之后, 大量的内核模块是动态加载的, 这种情况下怎么对模块进行调试呢?'
tags: ['linux', 'debug', 'kernel module']
---

内核模块对应的`.ko`文件, 本质上和普通的`.o`文件一样, 属于 ELF 中的`Relocatable file`. 对于文件内定义的符号, 地址可以根据其所在的 section 基址和在 section 内的偏移计算得到; 而对于引用的外部符号, 地址会在链接时计算.

内核在加载`.ko`文件时, 会为各个 section 分配内存, 解析外部符号并完成重定位. 由于模块的加载地址不确定, 因此无法在编译阶段确定模块中函数最终的运行时地址.

这给 gdb 设置断点带来了困难, 因为 gdb 需要知道目标函数实际的运行时地址. 我们需要某种方式通知 gdb, 模块加载的地址是什么, gdb 才能够重新计算出模块中每个符号实际的地址.

## 准备调试

以 32 位 ARM 架构为例, 假设我们要调试模块 libcomposite.ko, 开始调试之前需要准备:

1. vmlinux

```shell
$ make zImage -j$(nproc)
$ file vmlinux
vmlinux: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked, BuildID[sha1]=b6d22a51f7ef0d1b34eda3a57315f41c9268bf77, with debug_info, not stripped
```

2. vmlinux-gdb.py

内核生成的 gdb 脚本, 需要开启`CONFIG_GDB_SCRIPTS=y`, 并执行:

```shell
$ make scripts_gdb
$ file vmlinux-gdb.py 
vmlinux-gdb.py: symbolic link to XXX/linux-7.3.7/scripts/gdb/vmlinux-gdb.py
```

该脚本中包含很多实用的 gdb 命令, 比如`lx-symbols`, `lx-dmesg`等.

3. libcomposite.ko

这个模块的核心功能是: 把一个支持 USB Device Controller 的 linux 设备, 模拟成 U盘, 串口, 网卡等. Android 手机通过 USB 共享网络就是他的典型应用之一.

```shell
$ make drivers/usb/gadget/libcomposite.ko -j$(nproc)
$ file drivers/usb/gadget/libcomposite.ko
drivers/usb/gadget/libcomposite.ko: ELF 32-bit LSB relocatable, ARM, EABI5 version 1 (SYSV), BuildID[sha1]=47c91bc954dbb3cdb11b91895626c745acf985e6, with debug_info, not stripped
```

4. initramfs

同样使用 busybox 构建得到, 并且需要把 libcomposite.ko 安装到 initramfs 中.

```shell
$ file initramfs.cpio.gz 
initramfs.cpio.gz: gzip compressed data, from Unix, original size modulo 2^32 2528768
$ find _install/ -name *.ko
_install/lib/modules/7.3.7/updates/libcomposite.ko
```

## 开始调试

1. 启动内核, 等待 gdb client 连接

```shell
$ qemu-system-arm -M virt -kernel arch/arm/boot/zImage \
    -append "rdinit=/sbin/myinit" \
    -initrd ../busybox-1.36.1/initramfs.cpio.gz \
    -nographic -S -s
```

2. 启动 gdb client 连接 gdb server

```shell
$ arm-none-linux-gnueabihf-gdb-py vmlinux
GNU gdb (Arm GNU Toolchain 16.2.Rel1 (Build arm-16.56)) 18.1.90.20261201-git
...
Reading symbols from vmlinux...
(gdb) target remote :1234
Remote debugging using :1234
0x40000000 in ?? ()
(gdb) 
```

3. 加载 libcomposite.ko 模块

```shell
~ # modprobe libcomposite
~ # lsmod
libcomposite 53248 0 - Live 0xbf000000
```

4. 重新计算符号地址

busybox 实现的 lsmod 可以看到模块的加载地址, 他实际上是从`/proc/modules`文件获取的, 也可以从 sysfs 中读取模块每个 section 的加载地址:

```shell
~ # cat /sys/module/libcomposite/sections/.text 
0xbf000000
```

有了模块加载地址之后, 需要让 gdb 重新计算模块中的符号地址, 有两种方式:

- 使用 gdb 原生命令

`add-symbol-file`会从文件中加载额外的符号信息, 需要指定`.text`在内存中的地址, 如果还需要调试模块中的全局变量, 可以通过`-s`参数分别指定`.data`, .bss等 section 的加载地址.

```shell
(gdb) add-symbol-file drivers/usb/gadget/libcomposite.ko 0xbf000000
add symbol table from file "drivers/usb/gadget/libcomposite.ko" at
        .text_addr = 0xbf000000
(y or n) y
Reading symbols from drivers/usb/gadget/libcomposite.ko...
```

- 使用 linux 生成的 gdb 脚本

`lx-symbols`会重新加载 vmlinux 以及全部已经在内存中的模块的符号信息, 它的实现依赖 gdb 原生命令`add-symbol-file`.

```shell
(gdb) lx-symbols 
loading vmlinux
scanning for modules in XXX/linux-7.3.7
loading @0xbf000000: XXX/linux-7.3.7/drivers/usb/gadget/libcomposite.ko
```

5. 设置断点

```shell
(gdb) b gadgets_make 
Breakpoint 1 at 0xbf00658c: file ./include/linux/slab.h, line 991.
(gdb) info b
Num     Type           Disp Enb Address    What
1       breakpoint     keep y   0xbf00658c in gadgets_make at ./include/linux/slab.h:991
```

6. 触发断点

- 在 qemu 中挂载`configfs`, 并且创建一个`gadget`

```shell
~ # mount -t configfs none /sys/kernel/config/
~ # ls /sys/kernel/config/
iio         pci_ep      usb_gadget
~ # mkdir /sys/kernel/config/usb_gadget/g1 # 创建动作会触发断点
```

- 模块中的断点命中

```shell
(gdb) c
Continuing.

Breakpoint 1, gadgets_make (group=0xbf00903c, name=0xcca09ed0 "g1") at drivers/usb/gadget/configfs.c:1994
1994            gi = kzalloc_obj(*gi);
```

接下来就可以跟踪模块源码, 分析 USB Gadget 的创建过程了. Happy Hacking!

## 参考资料

[1]. https://docs.kernel.org/process/debugging/gdb-kernel-debugging.html