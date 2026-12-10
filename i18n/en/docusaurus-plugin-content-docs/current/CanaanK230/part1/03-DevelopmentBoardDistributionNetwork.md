---
sidebar_position: 6
---
# Connect the board to a network

## Hardware requirements: {#硬件要求}

- DshanPI-CanMV Development Board
- TF-WIFI wireless module
- Type-C data cable 

You will also need:

- USB Serial Port Module

> Before we begin, please note:
>
> - MicroPython system: can be programmed using IDE networking
> - Linux single system: need to log in serial terminal with UART0, execute command networking
> - Linux+Rt-smart dual system: need to log in serial terminal with UART0, execute command networking
>
> Please read the appropriate sections according to your actual running system!



## Software requirements: {#软件要求}

The TF card does not support hot insertion, and if you do not connect the TF-WIFI module, there is an error. Therefore, a distinction is made in the firmware, if you use WiFi, you need to update the EMMC system (the default flash system does not support the WIFI module), you can do it in the data disk. `03_开发板系统固件` In the directory, select the firmware flash file with wifi ending for the system. Flash method refers to the section "Update EMMC System".

![image-20250627184046937](../../../../../../docs/CanaanK230/part1/${images}/image-20250627184046937.png)

> Please note: you must reflash the firmware with wifi name to use the TF-WIFI module properly!!



Complete the system update and before powering up, pre-install the TF-WIFI wireless module in the TF card slot position of the development board as shown in the following diagram:

![image-20250627174742792](../../../../../../docs/CanaanK230/part1/${images}/image-20250627174742792.png)

Once the installation is complete, the data cables are connected and powered.

> Note: WiFi module can only connect to 2.4GHz WiFi!

## 1. MicroPython System Networking {#1micropython系统配网}

The following is a sample of the code: `TARGET_AP` and `CONNECT_KEY`。

> Suppose I want to connect to a wifi that is called Programmers, password is 12345678
>
> - set `TARGET_AP` Change the value of the `Programmers`，`CONNECT_KEY` Amend to read `12345678`
>
> Suppose I want to connect to a wifi name 100ASK, password 88888888
>
> - set `TARGET_AP` Change the value of the `100ASK`，`CONNECT_KEY` Amend to read `88888888`

```
import network
import time

TARGET_AP = "Programmers"       # WIFI名称
CONNECT_KEY = "12345678"      # WIFI密码

def wireless_link_setup():
    # Initializing Wireless Client Mode
    wlan = network.WLAN(network.STA_IF)

    # Activate wireless hardware
    if not wlan.active():
        wlan.active(True)
    print("无线硬件状态:", wlan.active())  # 输出激活状态

    # Display initial network connection status
    print("初始链路状态:", wlan.status())

    # Scan perimeter wireless signals
    available_networks = wlan.scan()
    print("扫描到可用网络:")
    for ap_info in available_networks:
        ap_name = ap_info.ssid         # Network Name
        signal_quality = ap_info.rssi  # Signal quality value
        print(f"网络标识: {ap_name}, 信号强度: {signal_quality}dBm")

    # Try to establish a network connection
    print(f"正在接入目标网络: {TARGET_AP}...")
    wlan.connect(TARGET_AP, CONNECT_KEY)

    # Connection retry mechanism (up to 5 attempts)
    retry_counter = 5
    while retry_counter > 0:
        if wlan.isconnected():  # Detecting connection status
            break
        retry_counter -= 1
        time.sleep(1)           # Please wait a moment.
        wlan.connect(TARGET_AP, CONNECT_KEY)
        print(f"剩余尝试次数: {retry_counter}")

    # Waiting for IP address allocation to be completed
    while wlan.ifconfig()[0] == '0.0.0.0':
        time.sleep(0.5)

    # Connection result feedback
    if wlan.isconnected():
        print("\n网络连接建立成功！")
        net_params = wlan.ifconfig()
        print(f"设备IP地址: {net_params[0]}")
        print(f"子网掩码配置: {net_params[1]}")
        print(f"默认网关地址: {net_params[2]}")
        print(f"DNS服务器地址: {net_params[3]}")
    else:
        print("网络连接失败，请检查密码或信号覆盖情况")

# Execute network connection process
wireless_link_setup()

# Keep the program running
while True:
    time.sleep(0.5)  # Maintain basic runtimes

```

The IP address of the host is displayed on the serial terminal of the IDE.

![image-20250627175639630](../../../../../../docs/CanaanK230/part1/${images}/image-20250627175639630.png)

## 2. Linux single system networking {#2linux单系统配网}

□ Access the serial terminal UART0, wait for the system to boot, and enter the password: root

After entering the serial terminal, enable WIFI, enter in the Linux terminal

```
ifconfig wlan0 up
```

You can enter the following information: `ifconfig` Check the WiFi that is started.

![image-20250627180348226](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180348226.png)

After enable completed, you can fill in WiFi information, you need to enter according to your actual WiFi device information in the Linux terminal:

```
wpa_passphrase <wifi名称> <密码> > /etc/wpa_supplicant.conf
```

Assuming my WIFI is named Programmers and my password is 12345678, the actual execution command is:

```
wpa_passphrase Programmers 12345678 > /etc/wpa_supplicant.conf
```



After completing the form, connect to WiFi and enter in the terminal:

```
wpa_supplicant -B -iwlan0 -c /etc/wpa_supplicant.conf
```

![image-20250627180523202](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180523202.png)

After successful connection, the following command can be executed to obtain the IP address.

```
udhcpc -i wlan0
```

![image-20250627180559911](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180559911.png)

## 3.Linux+Rt-smart dual system networking {#3linuxrt-smart双系统配网}

Access the serial terminal UART0, wait for the system to boot, and enter the password: root

After entering the serial terminal, enable WIFI, enter in the Linux terminal

```
ifconfig wlan0 up
```

You can enter the following information: `ifconfig` Check the WiFi that is started.

![image-20250627180348226](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180348226.png)

After enable completed, you can fill in WiFi information, you need to enter according to your actual WiFi device information in the Linux terminal:

```
wpa_passphrase <wifi名称> <密码> > /etc/wpa_supplicant.conf
```

Assuming my WIFI is named Programmers and my password is 12345678, the actual execution command is:

```
wpa_passphrase Programmers 12345678 > /etc/wpa_supplicant.conf
```



After completing the form, connect to WiFi and enter in the terminal:

```
wpa_supplicant -B -iwlan0 -c /etc/wpa_supplicant.conf
```

![image-20250627180523202](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180523202.png)

After successful connection, the following command can be executed to obtain the IP address.

```
udhcpc -i wlan0
```

![image-20250627180559911](../../../../../../docs/CanaanK230/part1/${images}/image-20250627180559911.png)



## 4. Implement Linux system boot auto-start distribution network {#4实现linux系统开机自启配网}

If you don't want to re-network every time you start up, then modify the Linux boot script and add the command we used before to re-network, as follows:

1. Use vi to modify /etc/init.dThe /etc/rcs.conf file

```
[root@canaan ~ ]# vi /etc/init.d/rcS
```

2. Add the command to enable WiFi and networking at the end of the file, as shown below:

```
ifconfig wlan0 up &

wpa_passphrase Programmers 12345678 > /etc/wpa_supplicant.conf

wpa_supplicant -B -iwlan0 -c /etc/wpa_supplicant.conf &

udhcpc -i wlan0 &
```

> Note: The WiFi name and password in the second line need to be changed to your own WiFi information!!

3. When you are done, press esc and enter `:wq` Save and exit.

4. Sync and restart the development board.

```
[root@canaan ~ ]#sync
[root@canaan ~ ]#reboot
```

5. After startup, the development board will automatically enable WiFi and realize network allocation.





