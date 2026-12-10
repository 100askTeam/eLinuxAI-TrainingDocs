---
sidebar_position: 1
exclude_boards: [AIMaix,CanMV_V3]
---
# Wired networking

Hardware requirements:

- USB to Ethernet module (RTL8152B)
- DshanPI-CanMV Development Board

![image-20250423152540042](../../../../../../docs/CanaanK230/part16/${images}/image-20250423152540042.png)

> Please note that the USB to Ethernet module must be connected before power is provided!

## 1. Objective {#1实验目的}

Learn how to access the network via wired Ethernet.



## 2. Network module {#2网络模块}

**`LAN` Class**

Reference documents: [Micropython LAN](https://docs.micropython.org/en/latest/library/network.LAN.html)

This is the configuration interface for a wired network. The example code is as follows:

```
import network
nic = network.LAN()
print(nic.ifconfig())

# After the configuration is complete, you can use socket as usual.
...
```

**Constructive function**

- **class** `network.LAN()` [¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN)

  Creates a wired Ethernet object.

**Methods**

- **LAN.active([state])** [¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.active)

  Enables or disables the network interface. Passing Boolean Parameters `True` It means activated, `False` If no parameter is passed, the current state is returned.

- **LAN.isconnected()** [¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.isconnected)

  Return `True` Indicates that the network is connected, returns `False` Indicates that the connection is not established.

- **LAN.ifconfig([(ip, subnet, gateway, dns)])** [¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.ifconfig)

  Gets or sets IP-level network interface parameters, including IP address, subnet mask, gateway, and DNS server. If called without parameters, returns a quad containing the above information; if parameters are required, passes a quad containing IP address, subnet mask, gateway, and DNS. For example:

  ```
  nic.ifconfig(('192.168.0.4', '255.255.255.0', '192.168.0.1', '8.8.8.8'))
  ```

- **LAN.config(\*config_parameters\*)** [¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.config)

  Get or set network interface parameters. Currently only MAC address setting or retrieval is supported. For example:

  ```
  import network
  lan = network.LAN()
  # Set MAC Address
  lan.config(mac="42:EA:D0:C2:0D:83")
  # MAC Address
  print(lan.config("mac"))
  ```



## 3. Example code {#3示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import network

def main():
    #Access to LAN interface
    a=network.LAN()
    #Set the port to DHCP mode
    a.ifconfig("dhcp")
    #View port IP, mask, gateway, DNS configuration
    print(a.ifconfig())

main()

```

## 4. Expected results {#4实验结果}

Clicking on the running code will automatically access IP and print the following information:

```
('192.168.0.101', '255.255.255.0', '192.168.0.1', '192.168.0.1')
```

