---
sidebar_position: 17
---

# K230 little-core Linux driver API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

UART：
Universal asynchronous transceiver, the bus is bidirectional communication, allowing full bidirectional transmission and reception. In embedded design, UART is used to communicate with PCs, including with monitoring debuggers and other devices such as EEPROM.

I2C：
A simple, two-wire, two-way, synchronous serial bus developed by Philips (moved to NXP in 2006) in the early 1980s, which uses a clock line and a data line to transmit information between two devices connected to the bus, providing a simple and efficient method for data exchange between devices. Each device connected to the bus has a unique address, and any device can be both host and sender, but only one host is allowed at a time.

GPIO：
The output and input can be controlled by software, commonly referred to as common pins, which can control the pins high and low level, read or write.

Hard-lock：
Canaan's hardware mutex protects shared resources across processes on the same core or across different cores.

WDT：
WDT is an abbreviation for watchdog, which is essentially a hardware timer, where software programs need to feed the dog every few seconds, and if the WDT time-out, it can generate an interrupt signal or reset signal to the CPU, thereby preventing the program from running abnormally and not being recovered by a combination of software and hardware.

OTP：
OTPs are used primarily to store security-sensitive confidential information, such as firmware information for bootroms, decryption keys, signature information, and user-defined security information.

TS：
K230 TS (Temperature Sensor), a self-developed temperature sensor, using TSMC 12nm process, TS's application scenario is frequency reduction.

TRNG：
TRNGs are primarily used to generate true random numbers, thus providing a random entropy source for additive decryption operations.

ADC：
ADC index modulus converters are devices that convert a continuously changing analog signal into a discrete digital signal.

PWM：
PWM pulse width modulation is a method of digitally encoding analog signal levels by modulating the proportion of positive pulse cycles to encode the level of a specific analog signal.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 UART module {#121-uart模块}

K230 has 5 uart, and uart module supports infrared mode, support RS485 mode, support DMA, some ports support flow control, data bit support5/6/7/8Bit, stop bit1/2The port rate can be supported up to 1.5MHz.

#### 1.2.2 i2c modules {#122-i2c模块}

K230 has 5 i2c channels, i2c module supports main mode, supports DMA, supports7/10Bit addressing, interrupt support, i2c module transfer rate support100k/400k/1M/3.4M.

#### 1.2.3 gpio module {#123-gpio模块}

k230 has 2 gpio routes, each gpio route contains 32 gpio ports, total of 64 gpio ports, each gpio port supports input output function, support rising along interrupt, descending along interrupt, high-low level interrupt, and bilateral along interrupt. k230 each gpio port interrupt is independently not affected by each other.

#### 1.2.4 Hard-lock module {#124-hard-lock模块}

The k230 has 128 hardware exclusion locks, similar to Linux' spin locks, which can be used to exclude the same resources.

#### 1.2.5 wdt module {#125-wdt模块}

wdt, watchdog module, k230 has two wdt, big little core uses one, wdt supports interrupt and reset two modes, by default uses reset mode, that is, when the wdt timeout overflow, directly restore soc.

#### 1.2.6 OTP module {#126-otp模块}

OTP is integrated into the security module PUF, providing secure storage for the entire SoC, protecting critical data such as root keys and boot code from attackers. The little core-side OTP driver provides read-only functionality, with a readable area of 24Kbits of space including production information. The Linux-side OTP driver is mounted on the nvmem framework, the specific framework structure is shown in the following figure:

![otp](../../../../../../../docs/CanaanK230/part2/part3/images/otp_linux.png)

#### 1.2.7 TS module {#127-ts模块}

The big core side TS drive mainly provides read function, before reading TS, first need to configure TS register to enable signal, output mode, and then read the chip temperature. In addition, TS register reads once every 2.6s chip temperature. The structure of the RT-smart side TS drive is shown in the following diagram:

![ts](../../../../../../../docs/CanaanK230/part2/part3/images/ts_linux.png)

#### 1.2.8 TRNG module {#128-trng模块}

TRNG is integrated into the security module PUF, providing true random numbering functionality for the entire SoC, protecting critical data such as root keys and boot code from attackers. The little core side TRNG driver provides read functionality, and the TRNG driver is mounted on the HW random framework, the specific framework structure is shown in the following figure:

![trng](../../../../../../../docs/CanaanK230/part2/part3/images/trng_linux.png)

#### 1.2.9 ADC module {#129-adc模块}

The K230 is equipped with a single-way ADC converter, 6 channels, 12bit resolution, and up to 1M single-channel continuous modulo conversions per second.

#### 1.2.10 PWM modules {#1210-pwm模块}

The K230 has two integrated PWMs, each with three channels, i.e. channel 0 ~2 Belongs to PWM0, channel 3~ 5 Belongs to PWM1 (software represented as channels 0-5), each of which can output independent waveforms.

## 2 API references {#2-api参考}

### 2.1 UART API reference {#21-uart-api参考}

Linux installs the termios API for user use, which describes a generic terminal interface that provides configuration and read-write control of asynchronous communication ports.

```text
termios API举例：
int tcgetattr(int fd,struct termios *termios_p);
int tcsetattr(int fd,int potional_actions,struct termios *termios_p);
int tcsendbreak(int fd,int duration);
int tcdrain(int fd);
int tcflush(int fd, int queue_selector);
int tcflow(int fd, int action);
void cfmakeraw(struct termios *termios_p);
speed_t cfgetispeed(const struct termios *termios_p);
speed_t cfgetospeed(const struct termios *termios_p);
int cfsetispeed(struct termios *termios_p, speed_t speed);
int cfsetospeed(struct termios *termios_p, speed_t speed);
int cfsetspeed(struct termios *termios_p, speed_t speed);
```

Please refer to the details `Documentation/driver-api/serial/tty.rst`。

### 2.2 I2C API reference {#22-i2c-api参考}

Linux has system calls for users to use i2c.

[open](#211-open)

[ioctl](#212-ioctl)

[read](#213-read)

[write](#214-write)

### 2.3 GPIO API reference {#23-gpio-api参考}

#### 2.3.1 sysfs control gpio {#231-sysfs控制gpio}

The GPIO driver is loaded after `/sys/class/gpio/` The device node that creates the gpio port, each node representing a gpio port, is operated by sysfs to achieve the function of operating gpio input output and interrupt.

Method 1:

```text
echo N > /sys/class/gpio/export        //Export the gpio port numbered N to sysfs

echo in > /sys/class/gpio/gpioN/direction    //Set the gpio port to input mode

cat /sys/class/gpio/gpioN/value      //Read the level status of the gpio port

echo out > /sys/class/gpio/gpioN/direction    //Set the gpio port to output mode

echo 1 > /sys/class/gpio/gpioN/value     //Output the port to high level, note the active_low polarity

echo 0 > /sys/class/gpio/gpioN/value     //Output low level on this port, note active_low polarity

设置中断属性：
echo rising > /sys/class/gpio/gpioN/edge    上升沿中断，中断只能在direction为in时才可以设置

echo falling > /sys/class/gpio/gpioN/edge   下降沿中断

echo both > /sys/class/gpio/gpioN/edge      双边沿中断
```

Method 2:

```text
设置好中断模式后通过poll函数监听中断:

struct pollfd fds[1];
fd = open("/sys/class/gpio/gpioN/value", O_RDONLY)

fds[0].fd = gpio_fd;
fds[0].events = POLLPRI;

while(1)
{
    poll(fds, 1, -1);

    if (fds[0].revents & POLLPRI)
    {
        /* Reception interrupted */
    }
}

```

#### 2.3.2 ioctl control gpio {#232-ioctl控制gpio}

User program direct operation `/dev/gpiochipN`：

```text
struct gpiohandle_request req;
struct gpiohandle_data data;
struct gpioevent_request event_req;
struct gpioevent_data event_data;
struct pollfd poll_fd;
fd = open("/dev/gpiochipN", O_RDONLY);

.....

req.lineoffsets[0] = 0;
req.flags = GPIOHANDLE_REQUEST_OUTPUT;
req.lines = 1;

event_req.lineoffset = 0;
event_req.handleflags = GPIOHANDLE_REQUEST_INPUT;
event_req.eventflags = GPIOEVENT_REQUEST_RISING_EDGE;

ioctl(fd, GPIO_GET_LINEHANDLE_IOCTL, &req);
ioctl(fd, GPIO_GET_LINEEVENT_IOCTL, &event_req);

close(fd);

poll_fd.fd = event_req.fd;
poll_fd.events = POLLIN;

while(1)
{
    data.values[0] = !data.values[0];
    .....
    ioctl(req.fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
    .....

     ret = poll(&poll_fd, 1, 3000);
     if(ret == 0)
     ....
     else {
        read(event_req.fd, &event_data, sizeof(event_data));
     }
}

close(req.fd);

```

### 2.4 Hardlock API reference {#24-hardlock-api参考}

Hardlock does not provide a user API, and its use is limited to use between kernel drives.

### 2.5 Wadtchdog API Reference {#25-wadtchdog-api参考}

#### 2.5.1 Using watchdog via ioctl {#251-通过ioctl使用watchdog}

[open](#211-open)

[ioctl](#212-ioctl)

```text
示例：
fd = open("/dev/watchdog", O_WRONLY)

.....

ioctl(fd, WDIOC_SETTIMEOUT, &flags); /* Set timeout */

ioctl(fd, WDIOC_GETTIMEOUT, &flags); /* Get timeout settings */

ioctl(fd, WDIOC_SETPRETIMEOUT, &flags); /* Set the timeout */

ioctl(fd, WDIOC_GETPRETIMEOUT, &flags); /* Get Pre-Timeout */

ioctl(fd, WDIOC_GETTIMELEFT, &flags); /* Get the remaining timeout */

ioctl(fd, WDIOC_KEEPALIVE, &dummy); /* Dog! */

.....
```

#### 2.5.2 Watchdog through the file system {#252-通过文件系统使用watchdog}

```text
echo V > /dev/watchdog     watchdog开始计时，内核自动喂狗线程启动

echo A > /dev/watchdog     内核喂狗线程停止喂狗，但计时仍然继续，在默认超时时间后系统复位
```

> Note: When writing characters to the watchdog node on the command line, watchdog is enabled and uses the default timeout count, and the kernel autofeed dog thread is awakened.

### 2.6 OTP API Reference {#26-otp-api-参考}

Users can pass `sysfs` To access the OTP hardware, the OTP space can also be read by running a user state program.

#### 2.6.1 sysfs file system {#261-sysfs-文件系统}

Linux kernel use `sysfs` The file system, which exports device and driver information to user space, facilitates user read-in of device information, and supports modification and adjustment. `Sysfs` The virtual file system is usually mounted on `/sys` Once the OTP is registered in Linux, it is `NVMEM` After the framework, by `sysfs` Virtual file system, which can easily be accessed to see the OTP information.

OTP sysfs is located in `/sys/bus/nvmem/devices/kendryte_otp0/`, the document is structured as follows:

```shell
.
|-- nvmem
|-- of_node -> ../../../../../../firmware/devicetree/base/soc/security/otp@91214000
|-- subsystem -> ../../../../../../bus/nvmem
|-- type
|-- uevent

```

After booting Linux, run the following command:

```shell
[root@canaan ~ ]# hexdump -C -v /sys/bus/nvmem/devices/kendryte_otp0/nvmem
00000000  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000010  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000020  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000030  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000040  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000050  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000060  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000070  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000080  00 02 00 00 50 02 00 00  00 01 00 00 00 00 00 00  |....P...........|
00000090  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000000a0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
......

```

Alternatively, use `dd` Order:

```shell
[root@canaan ~ ]# dd if=/sys/bus/nvmem/devices/kendryte_otp0/nvmem of=/tmp/file
6+0 records in
6+0 records out
[root@canaan ~ ]# hexdump -C -v /tmp/file
00000000  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000010  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000020  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000030  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000040  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000050  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000060  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000070  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000080  00 02 00 00 50 02 00 00  00 01 00 00 00 00 00 00  |....P...........|
00000090  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
......

```

#### 2.6.2 User state access to OTP {#262-用户态访问-otp}

Write a user-state application, which gets into the kernel state through standard system calls to functions such as open(), close(), read(), etc., and eventually calls an interface registered in the OTP driver to test OTP functionality.

The user-state application has been developed and the generated executable is in the process of being implemented. `/usr/bin/otp_test_demo`.

The operational steps are as follows:

1. Access the application demo directory;
1. Run otp demo in the demo directory, reading the length as a parameter;
1. Run the otp demo.
1. Change the read length (length range: 1~768), and rerun the otp demo.

After booting little core Linux, run the following command:

```shell
[root@canaan ~ ]#cd /usr/bin/
[root@canaan /usr/bin ]# ./otp_test_demo 768
Addr                    Value
00000000                0xffffffff
00000004                0xffffffff
00000008                0xffffffff
0000000c                0xffffffff
00000010                0xffffffff
00000014                0xffffffff
00000018                0xffffffff
0000001c                0xffffffff
00000020                0xffffffff
00000024                0xffffffff
00000028                0xffffffff
0000002c                0xffffffff
00000030                0xffffffff
00000034                0xffffffff
00000038                0xffffffff
0000003c                0xffffffff
00000040                0xffffffff
......

```

#### 2.6.3 OTP space defaults {#263-otp-空间默认值}

The default value information for the OTP space is shown below, please check against the default value to verify that the OTP space is correctly read.

```text
00000000  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000080  00 02 00 00 50 02 00 00  00 01 00 00 00 00 00 00  |....P...........|
00000090  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000100  8d 3d da 24 1c f6 fa f6  88 4b c3 91 fb 2d 7b 09  |.=.$.....K...-{.|
00000110  a6 64 03 7d ce 98 e0 d2  92 5a a0 cf 3c 58 50 d0  |.d.}.....Z..<XP.|
00000120  3b 77 37 e6 0d 36 eb 9a  21 42 a1 2a 53 d8 aa 87  |;w7..6..!B.*S...|
00000130  ab 53 5c e7 ab 3e 7a c6  f4 29 16 71 45 f1 30 0d  |.S\..>z..).qE.0.|
00000140  91 3f a6 3d 48 30 dd 6d  18 c2 1c 13 97 fe 1f 9b  |.?.=H0.m........|
00000150  fd 08 1c 16 1b a7 9a 20  1d 80 70 8a 20 08 61 a3  |....... ..p. .a.|
00000160  24 2b cf ec 97 9e 3f 25  89 b9 f2 a8 7a 63 5c c7  |$+....?%....zc\.|
00000170  44 86 70 30 45 e4 4f 35  4d 2e 3e 8c e5 3a 49 29  |D.p0E.O5M.>..:I)|
00000180  b6 06 6e 15 6b 62 d3 94  5f 8a ea e3 ea a3 a1 fc  |..n.kb.._.......|
00000190  0f 19 f5 50 05 4d 63 47  77 14 c1 c0 bf 06 3b 55  |...P.McGw.....;U|
000001a0  47 be 7c c6 93 e2 e1 31  05 27 f5 a2 77 16 1f 75  |G.|....1.'..w..u|
000001b0  5a 95 0a 15 24 16 a8 1a  fc d8 67 f4 dd 15 e4 8c  |Z...$.....g.....|
000001c0  25 44 b9 48 59 b1 17 bb  8e 05 15 db ff fa 77 47  |%D.HY.........wG|
000001d0  52 ce f7 86 bf 20 b5 46  ac 83 e9 ac 08 a7 e3 67  |R.... .F.......g|
000001e0  02 24 50 de 49 9d 24 57  9f 78 bb 74 21 8f 74 f0  |.$P.I.$W.x.t!.t.|
000001f0  47 25 9b cb 99 e7 6a 0f  51 52 be 4b ea 6a a3 ee  |G%....j.QR.K.j..|
00000200  7b 8d f8 ad c8 c6 5e c4  13 66 4b 50 3b 02 98 c8  |{.....^..fKP;...|
00000210  20 11 c5 ca 54 ee 32 ea  89 e4 38 58 cd 5a cb 34  | ...T.2...8X.Z.4|
00000220  2f d2 d9 b3 d9 97 50 a8  10 74 73 17 b0 76 19 ec  |/.....P..ts..v..|
00000230  8e 1e 07 58 ba f5 5b b9  a3 6e 0b f8 ae 8c ba 35  |...X..[..n.....5|
00000240  53 6b 5d 52 9d e9 76 46  ae f7 1f 8d 45 b4 93 b6  |Sk]R..vF....E...|
00000250  28 93 b4 07 6f 8e be 37  41 57 86 19 c1 d0 fb 9b  |(...o..7AW......|
00000260  8e 09 7a 77 a4 23 83 db  39 64 6c 5f 73 0d 82 2e  |..zw.#..9dl_s...|
00000270  ca 5b 2e c4 5f b0 6b 23  3d fd 96 88 e8 b9 e9 02  |.[.._.k#=.......|
00000280  a8 e1 22 b1 c4 af 61 4c  bc ab 93 a1 d1 80 aa 6f  |.."...aL.......o|
00000290  01 dc cd c1 a0 71 36 58  86 ed 7e d9 c1 15 95 50  |.....q6X..~....P|
000002a0  f2 4e 9a 0e c9 d8 58 d6  14 93 c9 de 86 0e 87 52  |.N....X........R|
000002b0  85 e6 ff d6 28 e8 dd 29  5a ab b4 b3 ce de 35 e9  |....(..)Z.....5.|
000002c0  48 f2 1f a8 22 8f e3 17  d7 86 d8 e8 de 24 4d 2a  |H..."........$M*|
000002d0  70 89 37 47 9c 53 9b 33  0b 74 95 30 d6 4e e0 36  |p.7G.S.3.t.0.N.6|
000002e0  bc 10 ff da ab bd 74 e7  df 04 08 11 e7 43 94 09  |......t......C..|
000002f0  4d 74 df 13 84 a0 86 54  4c d0 cb c2 63 fb 42 7d  |Mt.....TL...c.B}|
00000300  5b e6 9d 3b dc 86 59 d7  cb df 29 65 53 51 54 8b  |[..;..Y...)eSQT.|
00000310  b1 50 96 a2 85 e0 b6 b4  d2 ce 6d 63 48 09 b3 62  |.P........mcH..b|
00000320  9d f5 d4 16 4c 81 5f b4  e1 f7 91 7b 5f 7f c9 29  |....L._....{_..)|
00000330  43 22 56 e8 f5 ae 68 b3  a0 a8 f9 7d 7b d9 b1 2e  |C"V...h....}{...|
00000340  98 25 07 7b 38 33 9c 99  f6 85 c7 49 cb dc 6f 1d  |.%.{83.....I..o.|
00000350  1c 45 d1 ff 57 a4 b9 d7  2a 6c 3f 9e dd 9a ee 5b  |.E..W...*l?....[|
00000360  f3 0b 21 af 2e d8 e5 ce  4f b7 4d 07 ea ba 5a e9  |..!.....O.M...Z.|
00000370  df 85 d8 6d 88 78 84 9a  dd 1a 4a 4a 86 2e e4 62  |...m.x....JJ...b|
00000380  c2 94 4c e7 77 0b 2c 7a  38 03 2c 2a a1 f7 5b dd  |..L.w.,z8.,*..[.|
00000390  14 a7 d8 4a 66 38 d0 9f  e8 28 a8 7c 33 36 39 72  |...Jf8...(.|369r|
000003a0  1b 7b 84 68 a6 a8 dd 7e  a9 5b f0 8e 2b 50 6e 40  |.{.h...~.[..+Pn@|
000003b0  d2 a5 62 43 5e f1 f4 bf  90 11 0f e2 16 b5 80 4e  |..bC^..........N|
000003c0  10 68 a7 a2 aa 2d dd ba  c1 d7 d6 0c b7 17 a5 a3  |.h...-..........|
000003d0  c2 e2 77 e8 7c 9a ff 23  8c 30 ae b3 5a 79 1c fd  |..w.|..#.0..Zy..|
000003e0  77 4a f6 41 78 53 36 52  d4 45 a6 f9 c2 8e 8d fc  |wJ.AxS6R.E......|
000003f0  03 2e f4 00 58 e8 15 85  bf d9 3f b8 62 58 e2 97  |....X.....?.bX..|
00000400  d2 ea 7f b2 a2 ef 40 f2  fc 68 07 64 51 f7 c9 6e  |......@..h.dQ..n|
00000410  68 eb 68 ec 15 a8 a7 7e  1d 86 8b 12 f1 33 a0 18  |h.h....~.....3..|
00000420  21 06 f4 0a 58 4b ec 17  7d 87 2c ec ea ce 3e ce  |!...XK..}.,...>.|
00000430  02 2f 02 a5 76 61 57 dd  85 6e f5 14 d4 6b fb f9  |./..vaW..n...k..|
00000440  64 d3 60 2c 1f 45 00 9c  50 d4 2a aa 1d f0 96 82  |d.`,.E..P.*.....|
00000450  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000bf0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|

```

### 2.7 TS API Reference {#27-ts-api-参考}

Users can pass `sysfs` To access TS hardware, it is also possible to read the chip temperature by running a user state program.

#### 2.7.1 sysfs file system {#271-sysfs-文件系统}

Linux kernel use `sysfs` The file system, which exports device and driver information to user space, facilitates user read-in of device information, and supports modification and adjustment. `sysfs` The virtual file system is usually mounted on `/sys` Once the TS is registered in the Thermal framework in Linux, it is used by the `sysfs` Virtual file system, which can easily be accessed to see TS information.

TS sysfs `/sys/class/thermal/thermal_zone0/`, the document is structured as follows:

```shell
.
|-- available_policies
|-- integral_cutoff
|-- k_d
|-- k_i
|-- k_po
|-- k_pu
|-- mode
|-- offset
|-- passive
|-- policy
|-- slope
|-- subsystem -> ../../../../class/thermal
|-- sustainable_power
|-- temp
|-- type
|-- uevent

```

After booting Linux, run the following command:

```shell
[root@canaan ~ ]#cat /sys/class/thermal/thermal_zone0/temp
7182
......

```

`7182` This value is represented by the read of the value of the tsensor register, without any mathematical operation. The corresponding mathematical expression is as follows:

```text

code = ts_val & 0xfff;
temp = (1e-10 * pow(code, 4) * 1.01472 - 1e-6 * pow(code, 3) * 1.10063 + 4.36150 * 1e-3 * pow(code, 2) - 7.10128 * code + 3565.87);

```

- ts_val: Actually reads the value of the TS register;
- code: the result obtained by retaining the value of the TS register 12 bits lower;
- temp: the temperature value calculated.

#### 2.7.2 User state access to TS {#272-用户态访问-ts}

Write a user-state application, which gets into kernel state through standard system calls to functions such as open(), close(), read(), and eventually calls an interface registered in the TS drive to test TS functionality.

The user-state application has been developed and the generated executable is in the process of being implemented. `/usr/bin/ts_test_demo`.

The operational steps are as follows:

1. Access the application demo directory;
1. Run ts demo in the demo directory with the number of loops as a parameter;
1. Run ts demo.
1. Change the number of cycles and rerun ts demo.

After booting little core Linux, run the following command:

```shell
[root@canaan ~ ]#cd /usr/bin/
[root@canaan /usr/bin ]#./ts_test_demo 5
ts_val: 0x1c08, TS = 42.176993 C
ts_val: 0x1c07, TS = 41.875168 C
ts_val: 0x1c06, TS = 41.573277 C
ts_val: 0x1c07, TS = 41.875168 C
ts_val: 0x1c0a, TS = 42.780447 C
[root@canaan ~ ]#

```

### 2.8 TRNG API Reference {#28-trng-api-参考}

Users can pass `sysfs` To access the TRNG hardware, real random numbers can also be read by running user state programs.

#### 2.8.1 sysfs file system {#281-sysfs-文件系统}

Linux kernel use `sysfs` The file system, which exports device and driver information to user space, facilitates user read-in of device information, and supports modification and adjustment. `sysfs` The virtual file system is usually mounted on `/sys` Once registered in the Linux HW random framework, TRNG is used to create randomized HW randomization. `sysfs` Virtual file system, which can easily access TRNG information.

TRNG sysfs is located in `/sys/class/misc/hw_random/`, the document is structured as follows:

```shell
.
|-- dev
|-- rng_available
|-- rng_current
|-- rng_selected
|-- subsystem -> ../../../../class/misc
|-- uevent

```

After booting Linux, run the following command:

```shell
[root@canaan ~ ]# cat /sys/class/misc/hw_random/rng_current
91213000.trng
[root@canaan ~ ]# cat /sys/class/misc/hw_random/rng_available
91213000.trng

```

#### 2.8.2 User state access to TRNG {#282-用户态访问-trng}

Write a user-state application, which gets into the kernel state through standard system calls to functions such as open(), close(), read(), etc., and eventually calls the interface registered in the TRNG driver to test the TRNG functionality by checking for inconsistencies in the data each time it is read.

The user-state application has been developed and the generated executable is in the process of being implemented. */usr/bin/trng_test_demo* in this directory.

The operational steps are as follows:

1. Access the application demo directory;
1. Run trng demo in the demo directory;
1. Run trng demo.
1. Repeat trng demo to see if the random numbers are consistent each time.

After booting little core Linux, run the following command:

```text
[root@canaan ~ ]#cd /usr/bin/
[root@canaan /usr/bin ]#./trng_test_demo
2C 10 B3 29 C3 98 10 41 3C 2A 90 75 EB C4 61 A5
[root@canaan /usr/bin ]#./trng_test_demo
6E AB 46 DD C1 7D FC 97 65 02 0C 58 1E A1 80 B9
[root@canaan ~ ]#

```

The default random number is 16 bytes per print, but the random number varies per print.

### 2.9 ADC API Reference {#29-adc-api参考}

Users can pass `sysfs` Access to the ADC channels is also possible by running user mode programs to read the voltage conversion data of each channel.

#### 2.9.1 Sysfs Access ADC {#291-sysfs访问-adc}

The ADC is mounted under the IIO subsystem, through the `sysfs` The visits could be based on the following examples;

```shell
1、cd /sys/devices/platform/soc/9140d000.adc/iio:device0
2、cat in_voltage0_raw   读取通道0
3、cat in_voltage1_raw   读取通道1
4、cat in_voltage2_raw   读取通道2
5、cat in_voltage3_raw   读取通道3
6、cat in_voltage4_raw   读取通道4
7、cat in_voltage5_raw   读取通道5
```

Note: On the Canaan K230_EVB development board, the other end of ADC channel 5 is already connected to the audio output interface, so it is not recommended to use this channel for other purposes.

#### 2.9.2 User state access to ADC {#292-用户态访问-adc}

Short.

### 2.10 PWM API Reference {#210-pwm-api参考}

Users can pass `sysfs` Access to the PWM channels is also possible by running user mode programs to control the output waveform cycle and gap ratio of each channel.

#### 2.10.1 Sysfs Access PWM {#2101-sysfs访问-pwm}

```shell
1、cd /sys/devices/platform/soc/9140a000.pwm/pwm/pwmchip0
2、echo 4 > export          导出通道4 即PWM4；
3、cd pwm4/                 出现pwm4的目录，进入；
4、echo 100000 > period     设置周期 100us，
5、echo 50000 > duty_cycle  设置正占空比周期 50us，
6、echo 1 >enable           当前通道使能；

```

#### 2.10.2 User state access PWM {#2102-用户态访问-pwm}

Short.

### 2.11 open

Description

Open the device node.

Syntax

`int open(const char *pathname, int flags)`

Parameters

| Parameter name | Description             | Input/output |
| ------- | ---------------- | --------- |
| patchname | Full path device name | Input  |
| flags     | Opening Method     | Input  |

Return value

| Return value | Description                 |
| ------ | -------------------- |
| Negative value    | Error |
| Positive value    | The file descriptor id of the opened file |

Requirements

- Header files: `sys/types.h`, `sys/stat.h`, `fcntl.h`

Notes

No

Example

`int fd = open("/dev/i2c-0", O_RDWR);`

### 2.12 ioctl

Description

Equipment control.

Syntax

`int ioctl(int fd, unsigned long request, ...);`

Parameters

| Parameter name | Description             | Input/output |
| ------- | ---------------- | --------- |
| fd      | File descriptors opened | Input  |
| request | 32-bit command code       | --  |

Please refer to the command code `include/uapi/asm-generic/ioctl.h`

Return value

| Return value | Description                 |
| ------ | -------------------- |
| Negative value    | Error |
| Non-negative value  | Success |

Requirements

- Header files: `sys/ioctl.h`

Notes

No

Example

`err = ioctl(file, I2C_SMBUS, &args);`

### 2.13 read

Description

Reads the contents of the open file descriptor.

Syntax

`ssize_t read(int fd, void *buf, size_t count);`

Parameters

| Parameter name | Description             | Input/output |
| ------- | ---------------- | --------- |
| fd      | File descriptors opened     | Input  |
| buf     | Space for storing output data   | Output  |

Return value

| Return value | Description                 |
| ------ | -------------------- |
| -1    | Error |
| Non-negative value  | Number of bytes read |

Requirements

- Header files: `unistd.h`

Notes

No

Example

`int n = read(fd, &buf, num);`

### 2.14 write

Description

Writes data to the open file descriptor.

Syntax

`ssize_t write(int fd, const void *buf, size_t count);`

Parameters

| Parameter name | Description             | Input/output |
| ------- | ---------------- | --------- |
| fd      | File descriptors opened     | Input  |
| buf     | Space for data storage       | Output  |
| count   | Length of the file       | Input  |

Return value

| Return value | Description                 |
| ------ | -------------------- |
| -1    | Error |
| 0     | Not written |
| Positive value  | Number of bytes written |

Requirements

- Header files: `unistd.h`

Notes

No

Example

`int n = write(fd, &buf, num);`
