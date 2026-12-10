---
sidebar_position: 5
---

# Use ShareFS between K230 cores

## 1. Overview {#1概述}

ShareFs provides the big core with access to the little core file system by accessing the little core's respective /sharefs directory. In practice, big core executables are usually stored in the /sharefs directory, and big core executes these programs via sharefs functions to facilitate the development and debugging of applications on big core.

## 2. Environmental preparedness {#2环境准备}

### 2.1 Hardware environment {#21-硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-UNSIP-LP3-EVB-V1.1

### 2.2 Software environment {#22-软件环境}

k230_SDK

## 3. Use {#3使用}

### 3.1 Running sharefs {#31-sharefs运行}

The sharefs base layer depends on drivers for inter-kernel communication and the IPCMSG library above, and the SDK image flash enables sharefs by default, and mounts the last partition of the SD card to the /sharefs directory.

```
/dev/mmcblk1p4 on /sharefs type vfat (rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,utf8,errors=remount-ro)
```

If space is not sufficient, you can first remove the mount, then remove the last partition of the sd card, re-establish a larger partition, and finally restart the development board, and SDK will automatically execute the mount.

### 3.2 File creation and write view {#32-文件创建写入查看}

On the msh command line of big core rt-smart, a file can be created in /sharefs by echo.

```
msh /sharefs>echo "hello wrold" hello.txt
```

You can see this file in /sharefs in the shell of little core linux.

```
[root@canaan ~ ]#cd /sharefs/
[root@canaan /sharefs ]#cat hello.txt
hello wrold[root@canaan /sharefs ]#
```

### 3.3 Folder creation {#33-文件夹创建}

Create a directory using mkdir on the msh command line of big core rt-smart

```
msh /sharefs>mkdir test
```

In the little core Linux shell, use ls to see the newly added directories

```
[root@canaan /sharefs ]#ls
System Volume Information  hello.txt    test
```

### 3.4 File reading {#34-文件读取}

In the little core linux shell, create a file by echo

```
[root@canaan /sharefs ]#echo "hello world this is linux" >> linux.txt
```

On the msh command line of big core rt-smart, use cat to view the contents of the file

```
msh /sharefs>cat linux.txt
hello world this is linux
```

### 3.5 File upload {#35-文件加载}

The compiled rt-smart user state elf executable is copied to the /sharefs directory of little core and executed via the msh command line of big core rt-smart

```
msh /sharefs>./hello.elf
Hello world
```

### 3.6 File deletion {#36-文件删除}

On the msh command line of big core rt-smart, use rm to delete files

```
msh /sharefs>ls
Directory /sharefs:
.                   <DIR>
..                  <DIR>
System Volume Information<DIR>
hello.txt           11
linux.txt           26
msh /sharefs>rm hello.txt
msh /sharefs>rm linux.txt
msh /sharefs>ls
Directory /sharefs:
.                   <DIR>
..                  <DIR>
System Volume Information<DIR>
msh /sharefs>
```

In the little core Linux shell, use ls to view the deletion results

```
[root@canaan /sharefs ]#ls
System Volume Information
```

### 3.7 Other {#37-其他}

sharefs supports most posix file interface operations on rt-smart, including

- open
- close
- ioctl
- read
- write
- flush
- lseek
- stat
- statfs
- opendir
- rewinddir
- mkdir
- rmdir
- rename

Interested readers can prepare their own files IO read write related test code experience

### 3.8. Notes {#38-注意事项}

- sharefs are not suitable for high-frequency real-time read/write scenarios, such as encoding disks
- The file is created under sharefs, and read-write executable permissions exist on Linux.
- sharefs is not suitable for multiprocessing, i.e. avoid running multiple processes on the big core to read and write files in the /sharefs directory