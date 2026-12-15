---
date: '2026-12-10T12:40:44+08:00'
draft: false
title: '调试linux内核模块'
summary: 'linux 系统启动之后, 大量的内核模块是动态加载的, 这种情况下怎么对模块进行调试呢?'
tags: ['linux', 'debug', 'kernel module']
---

内核模块对应的`.ko`文件, 本质上和普通的`.o`文件一样, 属于 ELF 中的`Relocatable file`, 模块内的符号都是以 0 为基地址计算的.

> `.ko`是内核动态加载的, 而加载的地址是不确定的, 符号实际在内存中的地址和`.ko`文件中的记录是不一致的, 这给 gdb 设置断点带来了困难, 因为设置断点, 本质上是修改内存中对应地址的指令.

我们需要某种方式通知 gdb, 模块加载的地址是什么, gdb 才能够重新计算出模块中每个符号实际的地址.

## 准备调试

以 ARM 架构的内核为例, 假设我们要调试的模块是 libcomposite.ko, 开始调试之前需要准备好:

1. vmlinux

```shell
$ make zImage -j$(nproc)
$ file vmlinux
vmlinux: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked, BuildID[sha1]=b6d22a51f7ef0d1b34eda3a57315f41c9268bf77, with debug_info, not stripped
```

为了让内核生成 gdb 脚本, 需要开启`CONFIG_GDB_SCRIPTS=y`.

2. libcomposite.ko

```shell
$ make drivers/usb/gadget/libcomposite.ko -j$(nproc)
$ file drivers/usb/gadget/libcomposite.ko
drivers/usb/gadget/libcomposite.ko: ELF 32-bit LSB relocatable, ARM, EABI5 version 1 (SYSV), BuildID[sha1]=47c91bc954dbb3cdb11b91895626c745acf985e6, with debug_info, not stripped
```

3. initramfs

同样使用 busybox 构建得到, 并且需要把 libcomposite.ko 安装到 initramfs 中.

## 开始调试

1. 启动内核, 等待 gdb client 连接

2. 使用支持 python 特性的 gdb client 连接 gdb server

3. 加载 libcomposite.ko 模块

4. 重新计算符号地址

- 使用 gdb 原生命令

- 使用 linux 生成的 gdb 脚本

5. 设置断点

6. 触发断点