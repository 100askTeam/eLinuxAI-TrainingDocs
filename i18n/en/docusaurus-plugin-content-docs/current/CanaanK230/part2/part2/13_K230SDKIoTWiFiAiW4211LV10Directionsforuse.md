---
sidebar_position: 13
---

# AiW4211LV10 Wi-Fi user guide

## 1. Functional introduction {#1-功能介绍}

AiW4211LV10 is a low power IoT WiFi chip, our company designed the AiW4211LV10 development board using this chip platform, the development board can connect to K230 EVB board through TF card slot. K230 EVB loaded AiW4211LV10 driver, can generate wlan0 wireless network card, realize network data communication.

![WiFi subboard](../../../../../../../docs/CanaanK230/part2/part2/${images}/907ec0b9b9b7bafdd715a7e6a293fe33.jpeg)

Figure 1-1 AiW4211LV10 board

The main functions of WiFi are shown in Figure 1-1:

![WiFi function box diagram](https://www.kendryte.com/k230/zh/dev/_images/f09a29152cf3ccca9d2e2602a62f6d64.png)

Figure 1-1 WiFi function box diagram

WiFi main functions:

- Message communication: WiFi receives and analyzes the message command and command parameters sent by the host, triggers the corresponding event execution
- Network communication: network data transmission
- Parameter configuration: establish SoftAP, receive configuration parameters and trigger configuration events
- Configuration access: manages the configuration data formed by the profiles stored on flash
- AP Access: Access designated AP, monitor access status and process accordingly
- Maintain link: establish a link between maintenance and remote server
- Sleep: Set the software hardware environment, power off the Host (based on the platform characteristics, K230 power off itself), WiFi enters sleep mode
- IO wake: process button or PIR wake signal, restore software hardware environment, power host
- Network wake: Processing wake packets from the lifeline, restoring the software and hardware environment, powering the host

## 2. Modular dependencies {#2-模块依赖}

Hardware dependencies are AiW4211LV10 development board and K230 EVB development board. Software dependencies are K230 SDK.

### 2.1 Software environment {#21-软件环境}

K230 SDK V0.5.1 and later versions. AiW4211LV10 SDK.

### 2.2 Hardware environment {#22-硬件环境}

The K230 EVB development board is set up to emmc start, and the free TF card slot is used for AiW4211LV10 development board access. The hardware version of the development board and jump cables are shown in Table 2-1:

Table 2-1 Development Board Versions

| **Development board**  | **Hardware version** | **Setting**                                                     |
| ----------- | ------------ | ------------------------------------------------------------ |
| K230 EVB    | V1.1         | POWER BY BUTTON start mode, jumping line relationship: 1.JUMPER J1 1--2 2.JUMPER J1 13-14 |
| AiW4211LV10 | V1.1         |                                                              |

K230 EVB development board flight line to AiW4211LV10 development board pin, connections are shown in Table 2-2:

Table 2-2 Flight Line Relationships

|                   | **Link1**    | **Link2**              | **Link3**          | **Link4**        | **Link5**    | **Link6**    | **Link7**     |
| ----------------- | ------------ | ---------------------- | ------------------ | ---------------- | ------------ | ------------ | ------------- |
| **K230** **Needlepoint** | TP21 (5V)    | J8.PIN9 (GPIO34)       | J1.PIN9 (RTC_INT4) | J1.PIN14 (PW_EN) |              |              |               |
| **WiFi** **Needlepoint** | J6.PIN1 (5V) | J2.PIN3 (SDIO_INT_OUT) | J6.PIN3 (WH)       | J2.PIN2 (GPIO2)  | J2.PIN4 (TX) | J2.PIN5 (RX) | J2.PIN6 (GND) |
| **TTL-USB**       |              |                        |                    |                  | RX           | TX           | GND           |
| **Description**          | 5V power supply cable     | WiFi Data Breakout Line         | WiFi Wake Up K230 Break Line | WiFi monitoring K230 power level | Com Port    | Com Port    | GND port      |

Connection Note:

- TP21 is a 5V voltage test point, a plug pin needs to be soldered, if K230 EVB version is V1.0, it needs to be connected to J5 PIN16
- If you use the K230 EVB without WiFi wake-up, no Link3 is required.
- Link4 is established if WiFi is configured to sleep by monitoring the power status of the K230 core, otherwise it is not needed.
- TTL-USB and WiFi connection cable is mainly for the observation of WiFi firmware output, no need to connect
- Table 2-3: The AiW4211LV10 development board pin description

Table 2-3 WiFi Development Board Pin Description

| **WIFI subboard** **Interface** | **Signal definition** | **Description**          | **Electrical level**             | **Necessity** | **K230 USIP LP3 EVB** **Interface** |                             |
| --------------------- | ------------ | ----------------- | -------------------- | ---------- | ------------------------------ | --------------------------- |
| J4                    | Golden finger       | SDIO_CLK/CMD/DATA | SDIO signal and GND        | 3.3V       | Bi-Lin                           | TF card slot                      |
| J6                    | PIN1         | VDD_5V_WIFI       | Power supply input_5V          | POWER      | Bi-Lin                           | TP21 (V1.1) or J5.PIN16 (V1.0) |
|                       | PIN2         | GND               | GND                  | GND        | Reserve                           |                             |
|                       | PIN3         | WIFI_WAKE_HOST    | WIFI Wakes up K230         | 1.8V       | Function signal                       | J1.PIN9                     |
|                       | PIN4         | WIFI_UART0_TX     | Serial port TX, connectable to K230   | 1.8V       | Reserve                           | J8.PIN15, no connection required at present    |
|                       | PIN5         | WIFI_UART0_RX     | Serial port RX, connectable to K230   | 1.8V       | Reserve                           | J8.PIN13, no current connection requirements    |
|                       | PIN6         | HOST_WAKE_WIFI    | K230 Wake Up WiFi         | 1.8V       | Function signal                       | J8.PIN11, no connection required at the moment    |
| J2                    | PIN1         | WIFI_POWER_EN     | WIFI enabled, reserved       | 3.3V       | Reserve                           |                             |
|                       | PIN2         | GPIO2             | Monitoring K230 level         | 3.3V       | Function signal                       | J1.PIN14                    |
|                       | PIN3         | SDIO_INT_OUT      | SDIO interrupt             | 1.8V       | Function signal                       | J8.PIN9                     |
|                       | PIN4         | UART0_TXD         | Serial Port Debugging TXD          | 3.3V       | Serial port                       | PC                        |
|                       | PIN5         | UART0_RXD         | Serial Port Debugging RXD          | 3.3V       | Serial port                       | PC                        |
|                       | PIN6         | GND               | GND                  | GND        | Serial port                       | PC                        |
| J3                    | PIN1         | PIR_WAKE_HOST     | PIR Wake-up K230          | 1.8V       | Optional                           | J1.PIN to be determined                  |
|                       | PIN2         | GND               | PIR power supply, connected to PIR black line | GND        | \                              | \                           |
|                       | PIN3         | PIR_WAKE_WiFi     | PIR signal, connected to PIR brown line | 3.3V       | \                              | \                           |
|                       | PIN4         | VDD_3V3           | PIR powered, connected to PIR red line | POWER      | \                              | \                           |

## 3. Modularization {#3-模块配置}

### 3.1 SDK directory structure {#31-sdk目录结构}

The directory structure of the WiFi SDK is as follows:

README.txt // A short compilation and usage instructions document

support // Stores firmware burning tool BurnTool.exe, compile environment build instructions documentation and support packages

toolchain / / firmware cross-compilation toolchain

Makefile // Makefile compiler, which allows one-click compilation

SocChannel // WiFi driver and configuration tool source code

Ideas - AiW4211LV10//WiFi solidware source code

Compiler-driven toolchains are not included in the SDK because they are platform-specific. Please contact us if you need them.

### 3.2 Customization {#32-定制化修改}

In the WiFi SDK, for the purpose of firmware customization, code closely related to hardware design, public and user-customizable SoftAP parameters, and custom global variables used by multiple files are placed in canaan_private.h and canaan_private.c files.

Table 3-1 Customized focus description

| **Item**                      | **Description**                                                     |
| ----------------------------- | ------------------------------------------------------------ |
| CONFIG_WIFI_MONITOR_HOSTLEVEL | Enables the macro to sleep after WiFi is triggered by monitoring the power status pin of the K230, which will ignore the sleep command |
| HOST_LLEVEL_TIME              | CONFIG_WIFI_MONITOR_HOSTLEVEL, power-state pulls down and continues at HOST_LLEVEL_TIME time, which triggers hibernation, set to protect against tremors and filter the cold-activated instability. |
| LONG_PRESS_TIME               | The K4 key on the WiFi development board is long enough to last LONG_PRESS_TIME time WiFi to create a SoftAP mode to configure AP access. Reference 5.3.1. |
| TCP_SERVER_PORT               | After the SoftAP is set up, WiFi starts a TCP socket server to receive network configuration information, TCP_SERVER_PORT is the specified port to listen to |
| g_softap_ipaddr               | SoftAP gateway, mask and ip                                       |
| g_softapcfg                   | SoftAP hotspot name and password etc.                                     |
| gpios_config[] g_gpios_config | WiFi GPIO configuration sheet, related to hardware design, describing the number of each function GPIO, function name, direction, interrupt type and trigger mode and interrupt callback function |
| kd_gpios_hoststanby           | WiFi to Host power-off interface, can be implemented according to the platform characteristics, because K230 power-off, this interface does not operate any IO |
| kd_gpios_wakehost             | WiFi to Host power interface, can be implemented according to the platform characteristics, for K230 platform, WiFi sends an IO signal to K230 PMU |

## 4. Firmware compilation {#4-固件编译}

### 4.1 Compilation environment {#41-编译环境}

For firmware compilation environment build, please refer to the document "AiW4211V10 / AiW4211LV10 SDK development environment build user guide.pdf", which is stored in the support directory of WiFi SDK. Users can also contact Chengdu AiFang Technology Co., Ltd. (http://www.aichtech.com/ Requests for information.

### 4.2 Compilation method {#42-编译方法}

Go to the WiFi SDK source directory and execute make all and make install, compiling the WiFi firmware, drivers, configuration tools and communication interface shared library files stored in the top-level out directory:

out/

├── bin

│ ├── aiw4211l_demo_allinone.bin

│ ├── aiw4211lv10.ko

│ ├── wifi.conf

│ ├── iotwifi_link

│ ├── iotwifi_cli

│ └── k230_pwrdown

├── inc

│ ├── soc_msg.h

│ └── hal_iotwifi_cli.h

└── lib

└── libhal_iotwifi.so

Make firmware: compile the WiFi firmware aiw4211l_demo_allinone.bin make driver: compile the WiFi driver aiw4211lv10.ko make tools: compile the configuration tool and communication interface shared libraries, iotwifi_link, iotwifi_cli, libhal_iotwifi.so, k230_pwrdown

Note: The K230 SDK already integrates WiFi drivers, configuration tools and communication interface libraries, so these can be uncompiled

## 5. Module launch {#5-模块启动}

### 5.1 Firmware burning {#51-固件烧写}

Using the burning tool BurnTool.exe from the WiFi SDK support directory, burn the firmware aiw4211l_demo_allinone.bin to the AiW4211LV10 development board via serial port.

For burning instructions, please refer to the document AiW4211V10/AiW4211LV10 BurnTool Tool User Guide.pdf, which is stored in the support directory of the WiFi SDK.

Users can also contact Chengdu Aifeng Technology Co., Ltd. http://www.aichtech.com/ Requests for information.

Figure 5-1 shows a diagram of single plate rapid burning:

![Burn the 3](../../../../../../../docs/CanaanK230/part2/part2/${images}/9c1b166e281b6ae4532a24e3fb4ab544.png)

Figure 5-1: Fast burning of a single plate

Step 1: Select the COM port to burn Step 2: Configure the COM port parameters through the "Setting" menu item Step 3: Select WiFi firmware Step 4: Click "Connect" control to connect to WiFi development board, WiFi development board powered, toollog window can see ready to load..., means the connection has been established, you can start burning Step 5: Click "Send file" control to start burning

### 5.2 Drive loading {#52-驱动加载}

Refer to section 2.2 for configuration of hardware environment, long press K1 on K230 EVB board to power start, load driver:

modprobe aiw4211lv10 or modprobe aiw4211lv10 mmc=1 gpio=34

Start the configuration tool on the server side and run it in the background: iotwifi_link &

The current driver supports the transmission of the MMC master controller number and the gpio number for interrupt detection, which allows flexible hardware configuration, if not transmitting the rules respectively use the default values 1 and 34 specified in the code. iotwifi_link function role similar to wpa_supplicant, it first will wlan0 up, then from the WiFi device side sync MAC address and IP address to the Host end.

![Drive loading](../../../../../../../docs/CanaanK230/part2/part2/${images}/78ce42062b1b3c4eea2724d722f587f5.png)

Figure 5-2 Driver loading and iotwifi_link startup

### 5.3 Parameter configuration {#53-参数配置}

The AiW4211LV10's access AP, sleep level, sleep cycle, wake IO, target server of tcp keepalive, keepalive parameters, etc. directly affect WiFi operation, and need dynamic adjustment according to the real scenario parameters, can be transferred configuration by means of the methods provided in sections 5.3.1 and 5.3.2.

No re-allotment is required after each startup unless the user wants to change the configuration.

#### 5.3.1 Configuring AP Access via Network {#531-通过网络配置ap接入}

The AiW4211LV10 development board supports the configuration of the target AP name, password and encryption method through the network. The steps for configuring AP access are as follows:

Step 1: Prepare a router and record its hotspot name, password and encryption information Step 2: When the AiW4211LV10 development board is first started after burning the firmware or when the configuration has been completed, long press K4 key 3s on the board, WiFi will start SoftAP mode to generate a hotspot and create a TCP-based socket server Step 3: Connect the PC to the hotspot, then start NetAssist Step 4: Configure NetAssist as a tcp socket client connected to WiFi Step 5: After the server analyzes the configuration data, connect to the specified AP, exit SoftAP mode

If the user has the ability to develop a mobile app for network configuration, here for simplicity only PC+NetAssist solution is used. SoftAP parameters and configuration data formats are in Table 5-1, NetAssist configuration runs in Figure 5-1:

Table 5-1 SoftAP parameters and configuration data formats

| **Item**    | **Parameters**                                                     |
| ----------- | ------------------------------------------------------------ |
| AP name     | k230                                                         |
| AP password | 12345678                                                     |
| server ip   | 192.168.43.1                                                 |
| server port | 35556                                                        |
| config data | `cfg=<targer ap name>,<targer ap auth>,<targer ap password> 例如：cfg=xuyuxuan,2,Xuyuxuan123` |

![SoftAP Access](../../../../../../../docs/CanaanK230/part2/part2/${images}/da2c89ea92bffca6b1dd4d9b09efd855.png)

Figure 5-3 NetAssist Configuration Run

#### 5.3.2 Configuring AP Access via Message {#532-通过消息配置ap接入}

The AiW4211LV10 development board supports the configuration of target AP parameters via message channel (the same as 5.3.1 functionality), in addition to WiFi sleep parameters and tcp keepalive parameters can be configured via message channel. Message channel is a software channel established between K230 and AiW4211LV10 via SDIO bus.

##### 5.3.2.1 Configuration via configuration tool {#5321-通过配置工具配置}

The configuration steps are as follows:

Step 1: Prepare a router and start the hotspot step 2: Connect the PC to the hotspot and then start NetAssist, here for simplicity use PC+NetAssist as a remote maintenance server step 3: Configure NetAssist as a tcp socket server waiting for access to WiFi maintenance link step 4: Edit the profile file / / K230 based on the hotspot information and NetAssist started server informationetc/wifi.conf Step 5: Run the configuration tool on the client side, parse the configuration file, and send the configuration message: iotwifi_cli –config /etc/wifi.conf Step 6: After the AiW4211LV10 receives the configuration parameters, it first stores the sleep parameters, then connects to the designated AP, and finally creates a tcp socket client connected to the NetAssist-established tcp socket server

/etc/wifi.confThe WiFi work parameters configuration file, written in json format, basically for [wifi_config_t](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-config-t) The mapping of the structure, referring in particular to section 6.1.2. The documentation is as follows:

```
{
"sleep": {
"level": 2,
"period": 3000,
"wake_gpios": [5]
},
"conn": {
"ssid": "xuyuxuan",
"auth": 2,
"key": "Xuyuxuan123",
"bssid": "",
"pairwise": 0
},
"keepalive": {
"svrip": "192.168.50.197",
"svrport": 5001,
"time": 10,
"intvl": 2,
"probes": 5,
"hrintvl": 60,
"hrprobes": 5
}
}
```



Note: "wake_gpios": &#91;5&#93; is a group item, the current group has only one element 5, meaning WiFi can be awakened by its own gpio5, the IO corresponds to key K4, if new wake sources are added they can be added separated by commas.

![config](../../../../../../../docs/CanaanK230/part2/part2/${images}/befd53872f5678c01b6a9680165bf4f0.png)

Figure 5-4 (A) WiFi access router and assigned IP (B) TCP keepalive server

##### 5.3.2.2 Configuration by calling API {#5322-通过调用api配置}

In actual business applications, the API provided by the library libhal_iotwifi.so can be shared by calling the communication interface [kd_wifi_config](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-config-t) Parameter configuration, API instructions refer to chapter 6.1.1, configuration steps identical to 5.3.2.1.

The tool iotwifi_cli described in Section 5.3.2.1 also configures WiFi parameters by calling this interface.

### 5.4 System hibernation {#54-系统休眠}

#### 5.4.1 Configuring Hibernation with Tools {#541-通过工具配置休眠}

Run the configuration tool client-side send sleep command to trigger WiFi sleep: iotwifi_cli –dirsleep

![enter sleep](../../../../../../../docs/CanaanK230/part2/part2/${images}/a8681956288af97fa64d83522360b540.png)

Figure 5-5 WiFi Hibernation Log

#### 5.4.2 Hibernate by calling API {#542-通过调用api休眠}

In actual business applications, the API provided by the library libhal_iotwifi.so can be shared by calling the communication interface [kd_wifi_sleep](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#sleep) Trigger WiFi sleep, see section 6.2.

The tool iotwifi_cli also triggers WiFi sleep by calling this interface.

#### 5.4.3 Sleep by monitoring the level {#543-通过监控电平休眠}

The K230 EVB can be powered off when the power is discharged, and the power level of the K230 EVB development board J1 PIN14 (PW_EN) pin will be lowered after the power is discharged, and WiFi can also be triggered to sleep by monitoring the power level of the pin. This function is used if the K230 power management function is normal and the WiFi firmware is compiled with the macro CONFIG_WIFI_MONITOR_HOSTLEVEL (default not enabled), after which WiFi will ignore the sleep command sent by the K230 and sleep only based on the pin level.

The tool k230_pwrdown can implement a simple dual-core K230 EVB power-off, it does not do any file storage, state detection and business logic security processing, so it can only be used for scenario verification of the power level triggers WiFi sleep. This tool is not integrated into the K230 SDK, so you need to copy it to run on the K230 EVB:

./k230_pwrdown

### 5.5 System wake up {#55-系统唤醒}

#### 5.5.1 Key wake up {#551-按键唤醒}

If WiFi has entered sleep mode, a short press of the K4 key on the AiW4211LV10 development board will wake WiFi, WiFi will send a wake signal to the PMU of the K230 EVB, and if the K230 EVB is in the power-off state (non-cold start) configured in section 5.4.3, it will be charged.

![WiFi Wake Up](../../../../../../../docs/CanaanK230/part2/part2/${images}/e19ef72c437edd32f4e48ce8e8eb6552.png)

Figure 5-6 Key wake log

#### 5.5.2 Network awakening {#552-网络唤醒}

If WiFi has entered sleep mode, NetAssist sends wakeup to wake WiFi, WiFi sends wakeup signal to the PMU of the K230 EVB, which will be charged if the K230 EVB is in the power-off state (non-cold start) configured in section 5.4.3.

![Network Awakening](../../../../../../../docs/CanaanK230/part2/part2/${images}/c243ed2abdfa36f6d918274132ae3bff.png)

Figure 5-7 Network Wake Log

## 6. API references {#6-api参考}

AiW4211LV10 driver loaded generated wireless card as a general WiFi card, so network communication function no special API need to be described. In addition to basic network communication, K230 and WiFi also have two message communication interfaces, need to be highlighted.

### 6.1 Config interface {#61-config接口}

#### 6.1.1 API

int kd_wifi_config([wifi_config_t](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-config-t) &#42;config) Configuration of WiFi working parameters:

- Configure the name, password, authentication and encryption of the target AP
- Configure WiFi sleep level, wake cycle and wakeable gpio
- Configure tcp keepalive time parameters etc.

#### 6.1.2 Data structure {#612-数据结构}

##### 6.1.2.1 wifi_config_t

```
typedef struct {
unsigned int config_mask;
#define CFG_MASK_SLEEP (1 << 0)
#define CFG_MASK_CONNECT (1 << 1)
#define CFG_MASK_KEEPALIVE (1 << 2)
wifi_sleep_t sleep;
wifi_connect_t conn;
wifi_keepalive_t keepalive;
} wifi_config_t;
```

Table 6-1 Members of the wifi_config_t structure

| config_mask                                                  | Configure target item masks to enable or block target items, for example, if all of the configuration is: config_mask = CFG_MASK_SLEEP&#92;&#124;CFG_MASK_CONNECT&#92;&#124;CFG_MASK_KEEPALIVE CFG_MASK_SLEEP: Configure sleep parameters CFG_MASK_CONNECT: Configure AP connection parameters CFG_MASK_KEEPALIVE: Configure tcp keepalive parameters |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [sleep](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-sleep-t) | Hibernation parameters                                                     |
| [conn](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-connect-t) | AP connection parameters                                                   |
| [keepalive](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_使用指南.html#wifi-keepalive-t) | tcp keepalive parameter                                            |

##### 6.1.2.2 wifi_sleep_t

```
typedef struct
{
unsigned int level;
#define WIFI_SLEEP_LIGHT 1
#define WIFI_SLEEP_DEEP 2
#define WIFI_SLEEP_ULTRA 3
unsigned int period;
union
{
/*
* gpioX_wake: 0---disable, 1---enable
*/
struct {
unsigned int gpio0_wake:1;
unsigned int gpio1_wake:1;
unsigned int gpio2_wake:1;
unsigned int gpio3_wake:1;
unsigned int gpio4_wake:1;
unsigned int gpio5_wake:1;
unsigned int gpio6_wake:1;
unsigned int gpio7_wake:1;
unsigned int gpio8_wake:1;
unsigned int gpio9_wake:1;
unsigned int gpio10_wake:1;
unsigned int gpio11_wake:1;
unsigned int gpio12_wake:1;
unsigned int gpio13_wake:1;
unsigned int gpio14_wake:1;
};
unsigned int wake_gpios;
};
} wifi_sleep_t;
```



Table 6-2 Members of wifi_sleep_t structure

| level      | Sleep level WIFI_SLEEP_LIGHT: shallow sleep WIFI_SLEEP_DEEP: deep sleep, main sleep mode WIFI_SLEEP_ULTRA: ultra deep sleep, only3/5/7/14No. gpio can be awakened, not currently used |
| ---------- | ------------------------------------------------------------ |
| period     | Wake cycle, effective value 33~4000ms. WiFi cyclical wake from sleep, detect AP if there is a cache of data sent to itself |
| wake_gpios | enable or disable the gpio for WiFi (WiFi side gpio)                |

##### 6.1.2.3 wifi_connect_t

```
typedef struct
{
char ssid[EXT_WIFI_MAX_SSID_LEN + 1];
ext_wifi_auth_mode auth;
char key[EXT_WIFI_MAX_KEY_LEN + 1];
unsigned char bssid[EXT_WIFI_MAC_LEN];
ext_wifi_pairwise pairwise;
} wifi_connect_t;
```

Table 6-3 wifi_**connect**_t Structure Member

| ssid     | AP Name                                                       |
| -------- | ------------------------------------------------------------ |
| auth     | Authentication type EXT_WIFI_SECURITY_OPEN EXT_WIFI_SECURITY_WEP EXT_WIFI_SECURITY_WPA2PSK EXT_WIFI_SECURITY_WPAPSK_WPA2PSK_MIX EXT_WIFI_SECURITY_WPAPSK EXT_WIFI_SECURITY_WPA EXT_WIFI_SECURITY_WPA2 EXT_WIFI_SECURITY_SAE EXT_WIFI_SECURITY_WPA3_WPA2_PSK_MIX EXT_WIFI_SECURITY_UNKNOWN |
| Key      | AP password                                                       |
| bssid    | AP bssid, usually the AP mac address                                   |
| pairwise | Encryption type EXT_WIFI_PARIWISE_UNKNOWN EXT_WIFI_PAIRWISE_AES EXT_WIFI_PAIRWISE_TKIP EXT_WIFI_PAIRWISE_TKIP_AES_MIX |

##### 6.1.2.4 wifi_keepalive_t

```
typedef struct
{
unsigned char svrip[16];
unsigned short svrport;
unsigned short tcp_keepalive_time;
unsigned short tcp_keepalive_intvl;
unsigned short tcp_keepalive_probes;
unsigned short heartbeat_intvl;
unsigned short heartbeat_probes;
} wifi_keepalive_t;
```

Table 6-4 Members of the wifi_keepalive_t structure

| svrip                | Server IP Address                                               |
| -------------------- | ------------------------------------------------------------ |
| svrport              | Server Port Number                                               |
| tcp_keepalive_time   | TCP layer keepalive heartbeat packet routine sending cycle, seconds                         |
| tcp_keepalive_intvl  | TCP layer keepalive heartbeat packet no response new sending cycle, seconds               |
| tcp_keepalive_probes | TCP layer keepalive heartbeat packet no response count exceeds this threshold, the TCP connection is considered abnormal and the connection is disconnected |
| heartbeat_intvl      | Application layer heart rate packet sending cycle, seconds                                     |
| heartbeat_probes     | When the application layer heartbeat packet no response count exceeds this threshold, the socket connection is considered abnormal and the connection is disconnected. |

### 6.2 Sleep interface {#62-sleep接口}

int kd_wifi_sleep(void) Controls WiFi to go into sleep, the sleep parameters are set in the config API.

## 7.WiFi function limitations {#7wifi功能限制}

The AiW4211LV10 chip is a single-band wifi chip, does not support AP and STA coexisting at the same time, when AP starts fixed on a channel, then starts STA will scan STA on a different channel, then AP will be disconnected. When the sdio is used to pass the wrong configuration, the AiW4211LV10 displays sta connect ap failed serial port print please reset conf, and the iotwifi_cli can be used to pass the new correct configuration. When the client transmits the sta error configuration, wifi switches from ap to sta mode, AiW4211LV10 shows sta connect ap failed serial port prints please reset conf, since sta and ap can not coexist at the same time, wifi chip switches from sta to ap mode restart tcp server, sta need to reconnect ap, as a client reconnect.