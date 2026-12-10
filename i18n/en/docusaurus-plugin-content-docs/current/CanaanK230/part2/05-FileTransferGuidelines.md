---
sidebar_position: 5
---
# Transfer files to the board

Software requirements:

- Ubuntu20.04

Hardware requirements:

- DshanPI-CanMV Development Board
- Antenna x1
- Type-C Data Cable x2

We offer 3 methods for file transfer:

- ADB
- SCP
- TFTP

You can choose one of them for file transfer!!**ADB** File transfer!

## 1. Use ADB for file transfer {#1使用adb进行文件传输}

Before using ADB to transfer files, please make sure that the OTG port of the development board is connected to the computer with a Type-C data cable before powering it! After connecting, connect debug & 5V to charge. After powering, wait for little core Linux to start up, you can find the ADB device on the computer side, as shown below:

![image-20240815111353090](../../../../../../docs/CanaanK230/part2/${images}/image-20240815111353090.png)

> It is recommended to choose one of the methods for file transfer!

### 1.1 Windows File Transfer {#11-windows进行文件传输}

> Note: If you have started a virtual machine, newly connected devices may be blocked by VMware! Please select ADB device connected to Windows host

Open the command prompt on your Windows computer (you can do this by searching or pressing `win+r` Input `cmd` Open) , enter at terminal after opening `adb devices` As shown below:

![image-20240815111859881](../../../../../../docs/CanaanK230/part2/${images}/image-20240815111859881.png)

You can see there is `k230-adb-dev` We can use the adb to transfer files.

If you want to transfer the 1.txt file from Windows to the root directory of the development board, you can enter `adb push <文件路径> <开发板的路径>` For example:

```
C:\Users\100ASK-R>adb push 1.txt /
1.txt: 1 file pushed. 0.0 MB/s (14 bytes in 0.002s)
```

How do I get the corresponding file from the development board?

Suppose I need to pull 2.txt under the root directory of the development board when Windows current directory can be entered `adb pull <开发板文件路径> <windows保存路径>` For example:

```
C:\Users\100ASK-R>adb pull /2.txt ./
/2.txt: 1 file pulled. 0.0 MB/s (12 bytes in 0.001s)
```



If you want to use the adb to log in to the development board terminal, you can type `adb shell`：

```
C:\Users\100ASK-R>adb shell
/sys/kernel/config/usb_gadget/demo #
```

The default is to enter the adb working directory, which can be accessed by command `cd /` Switch to root directory or view files etc.

```
/sys/kernel/config/usb_gadget/demo # cd /
/ # ls
1.txt        dev          lib64        media        root         sys
2.txt        etc          lib64xthead  mnt          run          tmp
app          init         linuxrc      opt          sbin         usr
bin          lib          lost+found   proc         sharefs      var
```



### 1.2 Ubuntu file transfer {#12-ubuntu进行文件传输}

> Note: If you have started a virtual machine, newly connected devices may be blocked by VMware! Please select ADB device to connect to Ubuntu virtual machine

If you are using it for the first time or if you have not installed adb in Ubuntu, you will need to install adb first to use it properly, and run the following command in the terminal:

```
sudo apt install adb -y
```



Open the terminal and enter `adb device`, which the system may disable in safe mode, as shown below.

```
ubuntu@ubuntu2004:~$ adb devices
List of devices attached
k230-adb-dev	no permissions (user in plugdev group; are your udev rules wrong?); see [http://developer.android.com/tools/device.html]
```

**Solutions:**

1. View the adb directory

```
ubuntu@ubuntu2004:~$ which adb
/usr/bin/adb
```

2. Switch to the adb directory

```
ubuntu@ubuntu2004:~$ cd /usr/bin/
ubuntu@ubuntu2004:/usr/bin$
```

3.Change User and User Group Membership

```
ubuntu@ubuntu2004:/usr/bin$ sudo chown root:root ./adb
```

4. Change permissions

```
ubuntu@ubuntu2004:/usr/bin$ sudo chmod 4777 ./adb
```

5. Restart Ubuntu

```
ubuntu@ubuntu2004:/usr/bin$ reboot
```



After rebooting Ubuntu, please reboot the development board connected to ADB, at this time Ubuntu can normally use ADB functions, enter in the terminal `adb device`:

```
ubuntu@ubuntu2004:~$ adb devices
List of devices attached
* daemon not running; starting now at tcp:5037
* daemon started successfully
k230-adb-dev	device
```

Then we can use the ADB for file transfer.

If you want to transfer the 1.txt file from Ubuntu to the root directory of the development board, you can enter `adb push <文件路径> <开发板的路径>` For example:

```
ubuntu@ubuntu2004:~$ adb push 1.txt /
1.txt: 1 file pushed. 0.0 MB/s (15 bytes in 0.008s)
```

How do I get the corresponding file from the development board?

Suppose I need to pull 2.txt under the root directory of the development board when Ubuntu current directory can be entered `adb pull <开发板文件路径> <windows保存路径>` For example:

```
C:\Users\100ASK-R>adb pull /2.txt ./
/2.txt: 1 file pulled. 0.0 MB/s (12 bytes in 0.001s)
```



If you want to use the adb to log in to the development board terminal, you can type `adb shell`：

```
ubuntu@ubuntu2004:~$ adb shell
/sys/kernel/config/usb_gadget/demo # 
```

The default is to enter the adb working directory, which can be accessed by command `cd /` Switch to root directory or view files etc.

```
/sys/kernel/config/usb_gadget/demo # cd /
/ # ls
1.txt        dev          lib64        media        root         sys
2.txt        etc          lib64xthead  mnt          run          tmp
app          init         linuxrc      opt          sbin         usr
bin          lib          lost+found   proc         sharefs      var
/ # 
```

### 1.3 FAQ

> Note: Please do not manually switch the ADB connection host/virtual machine

1. If manually switching the ADB connection platform, the computer does not recognize the device.

Solutions:

1. Restart the development board.
2. Re-select Connection Platform

> It is recommended to save the connection rules and if you need to switch connection platforms, click on the link in VMware `虚拟机`->`可移动设备`->`100ASK K230 ADB`->`忘记连接规则`. Restart the board and select the platform you want to use.

## 2. Set the Ubuntu virtual machine to bridge mode {#2设置ubuntu虚拟机为桥接模式}

Before you start, make sure that your CanMV development board has successfully connected to the Internet. Using SCP and TFTP file transfers requires first modifying the network connection mode of the Ubuntu virtual machine!

![image-20240724155215714](../../../../../../docs/CanaanK230/part2/${images}/image-20240724155215714.png)

### 2.1. Using SCP for File Transfer {#21使用scp进行文件传输}

In Ubuntu, SCP (Secure Copy Protocol) is a command-line tool for securely copying files between local and remote computers. It encrypts data transfers based on the SSH (Secure Shell) protocol to ensure that data cannot be stolen or tampered with during the transfer process.

#### 2.1.1 Confirm the IP address of the development board {#211-确认开发板ip地址}

![image-20240812111524330](../../../../../../docs/CanaanK230/part2/${images}/image-20240812111524330.png)

Here I confirm that my board IP address is: 192.168.0.153, you need to check your board IP address on the board end.

#### 2.1.2 Development Board Transferring Files Through SCP {#212-开发板通过scp传输文件}

> Note: The following commands are required to be executed on the Ubuntu side!

Uploading files to the development board:

```
scp local_filename root@remote_ip:remote_folder
```

`remote_ip` Enter the IP address of the server. `remote_ip` Fill in the directory of the development board, for example the root directory /home

Download Ubuntu from the development board:

```
scp root@remote_ip:remote_file_path local_path
```

`remote_ip` Enter the IP address of the server. `remote_file_path` Fill in the path to the file you want to download, `local_path` Fill in the Linux local path



For example, I need to transfer 1.txt from Ubuntu's home directory to the sharefs directory of the development board:

```
ubuntu@ubuntu2004:~$ ls /home/ubuntu/
1.txt
buntu@ubuntu2004:~$ scp 1.txt root@192.168.0.153:/sharefs/
The authenticity of host '192.168.0.153 (192.168.0.153)' can't be established.
ECDSA key fingerprint is SHA256:iPcPuMuciiH7ckU+HvpWGIxmxGxLYE1wBgIrC+J2btI.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.153' (ECDSA) to the list of known hosts.
1.txt                                                                   100%   15     0.5KB/s   00:00
```

> Note: Enter yes when you first transmit, to agree to the connection!

How to download files from the development board to Ubuntu? For example, we now have a text file 2.txt in the development board file sharing directory, transfer command is:

```
ubuntu@ubuntu2004:~$ scp root@192.168.0.153:/sharefs/2.txt ./
2.txt                                                                   100%   14     2.4KB/s   00:00 
ubuntu@ubuntu2004:~$ cat 2.txt 
100ask canaan
```



#### 2.1.3 FAQ

1. Host key validation problem, error message:

```
Please contact your system administrator.
Add correct host key in /home/ubuntu/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/ubuntu/.ssh/known_hosts:1
  remove with:
  ssh-keygen -f "/home/ubuntu/.ssh/known_hosts" -R "192.168.0.153"
ECDSA host key for 192.168.0.153 has changed and you have requested strict checking.
Host key verification failed.
lost connectio
```

Solutions:

```
ssh-keygen -f "/home/ubuntu/.ssh/known_hosts" -R "192.168.0.153"
```



### 2.2 Using TFTP for file transfer {#22-使用tftp进行文件传输}

#### 2.2.1 Installation of TFTP under Ubuntu {#221-在ubuntu下安装tftp}

Run the following command to install the TFTP service in Ubuntu:

```
sudo apt-get install tftp-hpa tftpd-hpa
```

Then create the TFTP service working directory and open the TFTP service profile as follows:

```
mkdir -p /home/ubuntu/tftpboot
chmod 777 /home/ubuntu/tftpboot
sudo gedit /etc/default/tftpd-hpa
```

In the profile file/etc/default/tftpd-hpaIn the paragraph 1.1.1, delete the original text and amend it to read:

```
TFTP_USERNAME="tftp"
TFTP_ADDRESS=":69"
TFTP_DIRECTORY="/home/ubuntu/tftpboot"
TFTP_OPTIONS="-l -c -s"
```

Finally, restart the TFTP service

```
sudo service tftpd-hpa restart
```

Check if the tftp service is running, run the following command to see if it is running in the background.

```
ubuntu@ubuntu2004:~/Desktop$ ps -aux | grep “tftp”
ubuntu 4555 0.0 0.0 9040 652 pts/0 S+ 02:33 0:00 grep --color=auto “tftp”
```



#### 2.2.2 Transferring files from the board via tftp {#222-开发板通过tftp传输文件}

First, make sure that the tftp service directory in Ubuntu or Windows contains the files you want to download to the board, such as:

```
ubuntu@ubuntu2004:~$ ls /home/ubuntu/tftpboot/
1.txt
```

Confirm Ubuntu's network IP, e.g.

![image-20240724160401031](../../../../../../docs/CanaanK230/part2/${images}/image-20240724160401031.png)

For example, to download the 1.txt file from the Ubuntu server, run the following command on the development board (the IP of the Ubuntu bridge card is 192.168.0.162):

```
[root@canaan ~ ]$ tftp -g -r 1.txt 192.168.0.162
```



How to upload files from the development board to Ubuntu? For example, we now create a text file 2.txt in the developer board home directory, transfer commands as:

```
tftp -p -l 2.txt 192.168.0.162
```

> Note: Upload/Download commands in TFTP must be executed on the development board
