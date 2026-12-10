---
sidebar_position: 14
---

# AiW4211LV10 Wi-Fi driver development guide

## 1. Functional introduction {#1-功能介绍}

AiW4211LV10 is a low power IoT WiFi chip, our company designed an AiW4211LV10 development board using this chip platform, the development board can insert into the K230 EVB board TF card slot to access. K230 EVB loaded AiW4211LV10 driver, can generate wlan0 wireless network card, realize network data communication.

## 2. Modular dependencies {#2-模块依赖}

Hardware dependencies are AiW4211LV10 development board and K230 EVB development board, which provides power and interrupt detection connections for WiFi.

Software depends on the K230 SDIO master driver, depends on the completeness of GPIO driver, requires emmc boot boot implementation.

### 2.1 Operating system {#21-操作系统}

Current driver supports Linux 4.9, Linux 4.17 and Linux 5.10.4

### 2.2 Hardware environment {#22-硬件环境}

The K230 EVB development board is set to emmc start, and the free TF card slot is used for AiW4211LV10 development board access.

The K230 EVB development board flight line to AiW4211LV10 development board pin. Connection relationship as follows:

Table 2-1 Flight Line Relationships

|          | Link1         | Link2                  | Link3        | Link4        | Link5         |
| -------- | ------------- | ---------------------- | ------------ | ------------ | ------------- |
| K230 | J5 PIN16 (5V) | J8 PIN9 (GPIO34)       |              |              |               |
| WiFi | J6 PIN1 (5V)  | J2 PIN3 (SDIO_INT_OUT) | J2 PIN4 (TX) | J2 PIN5 (RX) | J2 PIN6 (GND) |
| TTL-USB  |               |                        | RX           | TX           | GND           |

Note: TTL-USB and WiFi connection cable is mainly for observing WiFi firmware output, can not be connected

## 3. Modularization {#3-模块配置}

### 3.1 Device tree modifications {#31-设备树修改}

#### 3.1.1 Configuring pin function {#311-配置引脚function}

Modifying the uboot device treearch/riscv/dts/k230_evb.dtsThe K230 EVB IO52 pin function is GPIO, and the direction is input:

```
&iomux {
pinctrl-names = "default";
pinctrl-0 = <&pins>;
pins: iomux_pins {
pinctrl-single,pins = <

......

(IO52) ( 0 <<SEL | 0<<SL | BANK_VOLTAGE_IO50_IO61<<MSC | 1<<IE | 0<<OE | 0<<PU | 1<<PD | 7<<DS | 0<<ST )
}
}
```

#### 3.1.2 Configuring GPIO controllers {#312-配置gpio控制器}

Linux device treearch/riscv/boot/dts/kendryte/gpio_provider.dtsiConfiguration of the K230 EVB GPIO52 controller:

```
/ {

......

gpio52: gpio52@9140c000 {
#address-cells = <1>;
#size-cells = <0>;
compatible = "canaan,k230-apb-gpio";
reg = <0x0 0x9140c000 0x0 0x1000>;
interrupt-controller;
interrupt-parent = <&intc>;
#interrupt-cells = <2>;
interrupts = <84 IRQ_TYPE_EDGE_RISING>;

port52: gpio-controller@0 {
gpio-controller;
#gpio-cells = <2>;
nr-gpios = <1>;
reg-bank = <0>;
id = <52>;
};
};
};
```

#### 3.1.3 Configuring SDHCI1 parameters {#313-配置sdhci1参数}

Linux device treearch/riscv/boot/dts/kendryte/k230_evb.dtsiThe following is the configuration of the sdio master control parameters:

```
sdcard: sdhci1@91581000 {
compatible = "snps,dwcmshc-sdhci";
reg = <0x0 0x91581000 0x0 0x1000>;
interrupt-parent = <&intc>;
interrupts = <144>;
interrupt-names = "sdhci1irq";
clocks = <&dummy_sd>,<&dummy_sd>;
clock-names = "core", "bus";
max-frequency = <50000000>;
bus-width = <4>;
//cd-gpios = <>;
no-1-8-v;
cap-sd-highspeed;
sdhci,auto-cmd12;
status = "okay";
};
```

### 3.2 Kernel configuration {#32-内核配置项}

The AiW4211LV10 driver is compiled into a kernel module through kernel configuration, and the necessary protocols and drivers are embedded in the kernel.

Enable kprobes:

```
> General architecture-dependent options

|| [*] Kprobes

将cfg80211编入内核，注意需要选中 cfg80211 wireless extensions compatibility：

> Networking support > Wireless

│ --- Wireless │ │

│ │ <*> cfg80211 - wireless configuration API │ │

│ │ [ ] nl80211 testmode command │ │

│ │ [ ] enable developer warnings │ │

│ │ [ ] cfg80211 certification onus │ │

│ │ [*] enable powersave by default │ │

│ │ [ ] cfg80211 DebugFS entries │ │

│ │ [*] support CRDA │ │

│ │ [*] cfg80211 wireless extensions compatibility │ │

│ │ [ ] lib80211 debugging messages │ │

│ │ < > Generic IEEE 802.11 Networking Stack (mac80211)
```

Compile the AiW4211LV10 driver into a kernel module, noting that IEEE 802.11 for Host AP (Prism2/2.5/3 and WEP/TKIP/CCMP)：

```
> Device Drivers > Network device support > Wireless LAN

│ --- Wireless LAN │ │

│ │ [ ] mac80211-based legacy WDS support │ │

│ │ [ ] ADMtek devices │ │

│ │ [*] Aich devices │ │

│ │ <M> Aich AiW4211LV10 (SDIO) support │

│ │ [ ] Atheros/Qualcomm devices │ │

│ │ [ ] Atmel devices │ │

│ │ [ ] Broadcom devices │ │

│ │ [ ] Cisco devices │ │

│ │ [ ] Intel devices │ │

│ │ [*] Intersil devices │ │

│ │ <*> IEEE 802.11 for Host AP (Prism2/2.5/3 and WEP/TKIP/CCMP)

│ │ [ ] Support downloading firmware images with Host AP driver │ │

│ │ [ ] Marvell devices │ │

│ │ [ ] MediaTek devices │ │

│ │ [ ] Microchip devices
```

### 3.3 SDIO master control adds scan interface {#33-sdio主控增加扫描接口}

The AiW4211LV10 driver requires to start SDIO scanning based on the WiFi slot connected, therefore, the plat_sdio_rescan interface function is included.drivers/mmc/host/sdhci-of-dwcmshc.cThe documents are as follows:

```
static unsigned int slot_index = 0;
static struct mmc_host \*__mmc__host[3] = {NULL};
int plat_sdio_rescan(int slot)
{
struct mmc_host \*mmc = \__mmc__host[slot];
if (mmc == NULL) {
pr_err("invalid mmc, please check the argument\\n");
return -EINVAL;
}

mmc_detect_change(mmc, 0);
return 0;
}

static int dwcmshc_probe(struct platform_device \*pdev)
{

......

priv->bus_clk = devm_clk_get(&pdev-\>dev, "bus");
if (!IS_ERR(priv->bus_clk))
clk_prepare_enable(priv->bus_clk);
__mmc__host[slot_index++] = host->mmc;
err = mmc_of_parse(host->mmc);
if (err)
goto err_clk;

......

}
```

## 4. Module compilation {#4-模块编译}

Make Linux runs on top of the SDK, compiled with the kernel, and ko is temporarily stored inoutput/k230_evb_defconfig/little/linux/drivers/net/wireless/aich/aiw4211lv10/directory.

## 5. Module launch {#5-模块启动}

### 5.1 WiFi firmware {#51-wifi固件}

The WiFi firmware AiW4211L_demo_allinone.bin is available as a binary file in the K230 SDK. Please contact us for source code.

Firmware storage path:k230_sdk/src/little/utils/firmware/AiW4211L_demo_allinone.bin

### 5.2 Drive loading {#52-驱动加载}

After the hardware environment configuration is completed and powered up, the driver can be loaded by executing the following command:

modprobe aiw4211lv10 or modprobe aiw4211lv10 mmc=1 gpio=52

Current drivers support the passthrough of the mmc master controller number and the gpio number for interrupt detection, allowing for more flexible hardware configuration, if not passed, using the default values 1 and 52 specified in the code respectively.

After the driver is loaded, you can see that the wireless adapter wlan0 has been generated by using the ifconfig -a command.

### 5.3 Network configuration {#53-网络配置}

Start the configuration tool on the server side and run it in the background: iotwifi_link &

The tool's role is similar to that of wpa_supplicant. iotwifi_link first sets up wlan0, then synchronizes the MAC address and IP address from the WiFi device side to the host side.

Run the configuration tool client side, control WiFi access AP and set other parameters: iotwifi_cli –config /etc/wifi.conf

Run the configuration tool client side, control WiFi into sleep mode: iotwifi_cli –dirsleep

/etc/wifi.confThe WiFi work parameter configuration file, written in json format, is basically a mapping of the wifi_config_t structure, specifically referred to in section 6.1.2.

## 6. API references {#6-api参考}

The AiW4211LV10 driver loaded generates a wireless card that is not different from a general WiFi card, so there is no special API for network communication functions.

In addition to basic network communication, the K230 and WiFi have two message communication interfaces that need to be highlighted.

### 6.1 Config interface {#61-config接口}

#### 6.1.1 API

int kd_wifi_config([wifi_config_t](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_驱动开发指南.html#wifi-config-t) *config)

Configuration WiFi working parameters:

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

| Members                                                         | Description                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| config_mask                                                  | Configure the target item mask, enable or shield the target item, e.g. full configuration: config_mask = CFG_MASK_SLEEP &#60;unk&#62; CFG_MASK_CONNECT &#60;unk&#62; CFG_MASK_KEEPALIVE; CFG_MASK_SLEEP: Configure Hibernation Parameters, CFG_MASK_CONNECT: Configure AP Connection Parameters, CFG_MASK_KEEPALIVE: Configure tcp keepalive Parameters |
| [sleep](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_驱动开发指南.html#wifi-sleep-t) | Hibernation parameters                                                     |
| [conn](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_驱动开发指南.html#wifi-connect-t) | AP connection parameters                                                   |
| [keepalive](https://www.kendryte.com/k230/zh/dev/01_software/board/osdrv/K230_SDK_IoT_WiFi_AiW4211LV10_驱动开发指南.html#wifi-keepalive-t) | tcp keepalive parameter                                            |

#### 6.1.2.2 wifi_sleep_t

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

| Members       | Description                                                         |
| ---------- | ------------------------------------------------------------ |
| level      | Sleep level WIFI_SLEEP_LIGHT: shallow sleep WIFI_SLEEP_DEEP: deep sleep, main sleep mode WIFI_SLEEP_ULTRA: ultra deep sleep, only3/5/7/14No. gpio can be awakened, not currently used |
| period     | Wake cycle, effective value 33~4000ms. WiFi cyclical wake from sleep, detect AP if there is a cache of data sent to itself |
| wake_gpios | enable or disable the gpio for WiFi (WiFi side gpio)                |

#### 6.1.2.3 wifi_connect_t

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

Table 6-3 wifi_**connect**_t Structure Element

| ssid     | AP Name                                                       |
| -------- | ------------------------------------------------------------ |
| auth     | Authentication type EXT_WIFI_SECURITY_OPEN EXT_WIFI_SECURITY_WEP EXT_WIFI_SECURITY_WPA2PSK EXT_WIFI_SECURITY_WPAPSK_WPA2PSK_MIX EXT_WIFI_SECURITY_WPAPSK EXT_WIFI_SECURITY_WPA EXT_WIFI_SECURITY_WPA2 EXT_WIFI_SECURITY_SAE EXT_WIFI_SECURITY_WPA3_WPA2_PSK_MIX EXT_WIFI_SECURITY_UNKNOWN |
| Key      | AP password                                                       |
| bssid    | AP bssid, usually the AP mac address                                   |
| pairwise | Encryption type EXT_WIFI_PARIWISE_UNKNOWN EXT_WIFI_PAIRWISE_AES EXT_WIFI_PAIRWISE_TKIP EXT_WIFI_PAIRWISE_TKIP_AES_MIX |

#### 6.1.2.4 wifi_keepalive_t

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

int kd_wifi_sleep(void)

Control WiFi to go into sleep, the sleep-related parameters are set in the config API.

## 7. Basic performance testing {#7-基本性能测试}

### 7.1 Throughput testing {#71-吞吐量测试}

In the office environment, use iperf to test network throughput, PC through the network cable connected to AP, K230 EVB through AiW4211LV10 connected to the same AP, respectively at both ends of the iperf tool, cross-testing up and down throughput.

client：iperf -c xxx.xxx.xxx.xxx -i 2 -t 300

server：iperf -s -i 2

dual：iperf -c xxx.xxx.xxx.xxx -i 2 -t 300 -d

Table 7-1 TCP throughput rough measurements

| WiFi ROLE | Bandwidth(Mbits/sec) |
| --------- | -------------------- |
| client    | 12.2                 |
| server    | 20.3                 |

client：iperf -c xxx.xxx.xxx.xxx -i 2 -t 300 -u -b 25M

server：iperf -s -i 2 -u

Table 7-2 UDP throughput rough measurements

| WiFi ROLE | Bandwidth(Mbits/sec) | Jitter(ms) | Lost/Total Datagrams |
| --------- | -------------------- | ---------- | -------------------- |
| client    | 17.8                 | 1.341      | 1571/455457 (0.34%)  |
| server    | 21.0                 | 1.064      | 1/534990 (0.00019%)  |

## 7.2 File transfer testing {#72-文件传输测试}

The nginx server was installed on PC and K230 EVB terminals, and the 544MB file was extracted using wget, and the MD5 value of the extracted file was checked, and the test was completed without any exceptions 150 times.