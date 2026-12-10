---
sidebar_position: 15
---
# 2.2 network API

## Introduction {#前言}

### Overview {#概述}

This document is about the network module API.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description |
| ---- | ---- |
|      |      |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-11-09 |

## 1. Overview {#1-概述}

This module is used to configure the network parameters, after which you can use the socket module.

## 2. lan api

For details, see: `https://docs.micropython.org/en/latest/library/network.LAN.html`

This type is for wired network configuration interfaces. Examples of use:

```
import network
nic = network.LAN()
print(nic.ifconfig())

# now use socket as usual
...
```



### 2.1 Constructive functions {#21构造函数}

- *class*network.LAN()[¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN)

  Creates a wired Ethernet object.

### 2.2 Methodology {#22方法}

- LAN.active([state])[¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.active)

  If a Boolean parameter is passed, the network interface is activated ("up") or disabled ("down"). Otherwise, if no parameter is provided, the current state is queryed.

- LAN.isconnected()[¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.isconnected)

  Return `True` If connected to network, return otherwise `False`。

- LAN.ifconfig([(ip, *subnet*, *gateway*, *dns)***]**)[¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.ifconfig)

  Get/set IP-level network interface parameters: IP address, subnet mask, gateway, and DNS server. When called without parameters, this method returns a 4-bit set containing the above information. To set the above value, pass a 4-bit set with the required information. For example:

  ```
  nic.ifconfig(('192.168.0.4', '255.255.255.0', '192.168.0.1', '8.8.8.8'))
  ```

  

- LAN.config(*config_parameters*)[¶](https://docs.micropython.org/en/latest/library/network.LAN.html#network.LAN.config)

  Obtain or set the MAC address of the network interface, for example:

  ```
  import network
  lan=network.LAN()
  #MAC Address:
  print(lan.config(mac="42:EA:D0:C2:0D:83"))
  #MAC Address:
  print(lan.config("mac"))
  ```

  

## 2. wlan api

For details, see: `https://docs.micropython.org/en/latest/library/network.WLAN.html`

This type is for WiFi configuration interfaces. Use example:

```
import network
# enable station interface and connect to WiFi access point
nic = network.WLAN(network.STA_IF)
nic.active(True)
nic.connect('your-ssid', 'your-password')
# now use sockets as usual
```



### Structure {#构造}

- classnetwork.WLAN(*interface_id*)

Creates a WLAN network interface object. Supported interfaces are `network.STA_IF`(station also called client, connected to upstream WiFi access point) and `network.AP_IF`(Access Point, allowing other WiFi clients to connect). The availability of the following methods depends on the interface type. For example, only STA interfaces can pass through the [`WLAN.connect()`](http://micropython.86x.net/en/latet/library/network.WLAN.html#network.WLAN.connect) Connect to the access point.

### Methods {#方法}

- WLAN.active([is_active])

  If a Boolean parameter is passed, the network interface is activated ("up") or deactivated ("down"). Otherwise, if no parameter is provided, the current state is queryed. Most other methods require an active interface.

- WLAN.connect(ssid=None, password=None, bssid=None)

  Connects to the specified wireless network using the specified password. If bssid is given, the connection will be restricted to access points with that MAC address (in this case ssid must also be specified).

- WLAN.disconnect()

  Disconnect from the wireless network you are currently connected to.

- WLAN.scan()

  Scans for available wireless networks. Scanning can only be done on STA interfaces. Returns information about WiFi access points, similar to the following.

  ```
  #print(sta.scan())
  bssid / frequency / signal level / flags / ssid
  da:c5:47:12:80:ab       2462    -30     [WPA2-PSK-CCMP][ESS]    Redmi Note 11 Pro
  72:a8:d3:ab:c8:2c       2412    -42     [WPA2-PSK-CCMP][WPS][ESS]       wifi_test
  e4:4e:2d:42:ee:60       2412    -61     [WPA2-EAP-CCMP][ESS]    CAN
  e4:4e:2d:43:0a:a1       2437    -61     [WPA2-EAP-CCMP][ESS]    Canaan
  e4:4e:2d:43:0a:a4       2437    -61     [WPA2-PSK-CCMP][ESS]    
  ```

  

- WLAN.status([param])

  Returns the current state of the wireless connection. When called without parameters, the return value describes the state of the network link, similar to the following:

  ```
  #print(sta.status())
  bssid=c6:b5:b6:86:64:d7
  freq=2462
  ssid=wjx_pc
  id=2
  mode=station
  wifi_generation=4
  pairwise_cipher=CCMP
  group_cipher=CCMP
  key_mgmt=WPA2-PSK
  wpa_state=COMPLETED
  ip_address=192.168.137.221
  p2p_device_address=0a:fb:ea:2b:7b:1a
  address=08:fb:ea:2b:7b:1a
  uuid=f483700c-e90e-58a6-90f5-8d8312ec7412
  ```

  

- WLAN.isconnected()

  In the STA mode, `True` If connected to a WiFi access point with a valid IP address, return. In AP mode, you can use the IP address. `True` Returns when the site is connected. `False` Otherwise return.

- WLAN.ifconfig([(ip, subnet, gateway, dns)])

  Get/set IP-level network interface parameters: IP address, subnet mask, gateway, and DNS server. When called without parameters, this method returns a 4-bit set containing the above information. To set the above value, pass a 4-bit set with the required information. For example: `nic.ifconfig(('192.168.0.4', '255.255.255.0', '192.168.0.1', '8.8.8.8'))`

- WLAN.config(param)

- WLAN.config(param=value, …)

  Get or set general network interface parameters. These methods allow the use of additional parameters beyond the standard IP configuration (such as the address of the host). [`WLAN.ifconfig()`](http://micropython.86x.net/en/latet/library/network.WLAN.html#network.WLAN.ifconfig) These include network-specific and hardware-specific parameters. Parameters should be set using keyword parameter syntax, allowing multiple parameters to be set at once. When querying, the parameter name should be referenced in string form, allowing only one parameter to be quered at a time:

  ```
  # Set WiFi access point name (formally known as SSID) and WiFi channel
  ap.config(ssid='k230_ap_wjx', channel=11, key='12345678')
  # Query params one by one
  print(ap.config('ssid'))
  print(ap.config('channel'))
  ```

  

  The following are the parameters supported:

  | Parameters     | Description                      |
  | -------- | ------------------------- |
  | mac      | MAC address (bytes)   |
  | ssid     | WiFi access point name (string) |
  | channel  | WiFi channels (integer)          |
  | hidden   | Whether the SSID is hidden (Boolean)   |
  | password | Access password (string)        |
