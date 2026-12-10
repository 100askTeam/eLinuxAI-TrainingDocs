---
sidebar_position: 16
---

# K230 big-core low-speed peripheral driver API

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

ADC：

An analog-to-digital converter (ADC) is a device that converts a continuously changing analog signal into a discrete digital signal. Real-world analog signals, such as temperature, pressure, sound, or image, need to be converted into digital forms that are easier to store, process, and transmit.

WDT：
WDT is an acronym for watchdog, and is essentially a timer, where software programs need to feed the dog every few seconds, and if WDT timeouts occur, an interrupt or reset signal can be generated to the CPU, preventing the program from running abnormally without resetting through a soft-hardware combination.

OTP：
OTP is used to store security-sensitive confidential information, such as firmware information for bootroms, decryption keys, signing information, and user-defined security information. OTP is integrated into the security module PUF, providing secure storage for the entire SoC, protecting critical data such as root keys and boot codes from attackers. The big core-side OTP drive provides read and write functionality, with the read area being 24Kbits of space including production information; the write area being the last 512 bytes of space in OTP.

TS：
K230 TS (Temperature Sensor), self-developed temperature sensor, using TSMC 12nm process. TS application scenario is frequency decrease. Big core side TS drive mainly provides reading function, before reading TS, first need to configure TS register to enable signal, output mode, and then read the chip temperature. In addition, TS register reads once every 2.6s chip temperature.

PWM: A method of digitally encoding the analog signal level by means of pulses of different frequencies using square wave spacing ratios to encode the level of a specific analog signal, giving the output a series of pulses of equal amplitude, which are used to replace the required waveform equipment.

RTC: Real-time clock provides accurate real-time time, and can be used to generate information such as year, month, day, hour, minute, second, week.

TIMER (HWTIMER): Counting of internal and external pulse signals by the internal counter module, which can work in timer and counter mode.

### 1.2 Functional description {#12-功能描述}

The UART drive structure is shown in the following diagram:

![Graphical User Interface Description generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/4c13711677925f891f88c5f3451b1630.png)

The I2C drive structure is shown in the following diagram:

![Graphical user interface, Teams description automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/d57457f620fd3083c6a6da9f4da78a1e.png)

The GPIO drive structure is shown in the following diagram:

![Graphical User Interface, Application Description Auto-generated](../../../../../../../docs/CanaanK230/part2/part3/images/56a2648fb35340c3f3ab275da91b1247.png)

Hard-lock drive structure as shown in the following figure:

![Image contains Application Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/8dab3c90fd04037c474ffe4dcb6ebcad.png)

The adc drive structure is shown in the following figure:

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/fd9ce5570d02a5a3248c036db4bf4ca2.png)

Abstract the adc hardware as a device, the device contains six channels. Support sample voltage range 0V&#92;~1.8V, floating range 5mv.

The WDT drive structure is shown in the following diagram:

![wdt_driver_model](../../../../../../../docs/CanaanK230/part2/part3/images/wdt_driver_model.png)

The OTP drive structure is shown in the following diagram:

![otp](../../../../../../../docs/CanaanK230/part2/part3/images/otp_rtt.png)

The TS drive structure is shown in the following diagram:

![tsensor](../../../../../../../docs/CanaanK230/part2/part3/images/ts_rtt.png)

The PWM drive structure is shown in the following diagram:

![pwm](../../../../../../../docs/CanaanK230/part2/part3/images/pwm-driver.png)

The RTC drive structure is shown in the following diagram:

![rtc](../../../../../../../docs/CanaanK230/part2/part3/images/rtc-driver.png)

The TIMER drive structure is shown in the following diagram:

![timer](../../../../../../../docs/CanaanK230/part2/part3/images/timer-driver.png)

### 1.3 Using the Drive API {#13-驱动api使用方法}

#### 1.3.1 UART

##### Kernel state programs using uart {#内核态程序使用uart}

1. Find the device handle through the device node.

`uart_dev = rt_device_find(“uart”)`

1. Open serial device in interrupted receiving and rolling sending mode

`rt_device_open(uart_dev, RT_DEVICE_FLAG_INT_RX)`

1. Set the Receive Callback Function

`rt_device_set_rx_indicate(uart_dev,call_back)`

1. Send string

`rt_device_write(uart_dev, 0, str, (sizeof(str) - 1))`

#### 1.3.2 I2C

##### Kernel state programs using i2c {#内核态程序使用i2c}

1. Finding the bus handle by bus name

`i2c_bus = rt_i2c_bus_device_find(I2C_NAME)`

1. Build message

```text
struct rt_i2c_msg msgs
msgs.addr = CHIP_ADDRESS;
msgs.flags = RT_I2C_WR;
msgs.buf = buf;
msgs.len = 2;
```

1. Transmission

`rt_i2c_transfer(bus, &msgs, 1)`

#### 1.3.3 GPIO

##### Use of gpio in kernel state programs {#内核态程序使用gpio}

1. Include header file

`#include "drv_gpio.h"`

1. Set key input output mode

`kd_pin_mode(LED_PIN_NUM1, GPIO_DM_OUTPUT)`
`kd_pin_mode(KEY1_PIN_NUM, GPIO_DM_INPUT)`

1. Set high and low power levels

`kd_pin_write(LED_PIN_NUM1, GPIO_PV_LOW)`
`kd_pin_write(LED_PIN_NUM1, GPIO_PV_HIGH)`

1. Reading the level

`kd_pin_read(KEY1_PIN_NUM)`

1. Set interrupt mode, bind interrupt function

`kd_pin_attach_irq(KEY1_PIN_NUM,GPIO_PE_FALLING, key_irq, RT_NULL)`

1. Interrupt enablement

`kd_pin_irq_enable(KEY1_PIN_NUM, KD_GPIO_IRQ_ENABLE)`

##### User state programs using gpio (read-only) {#用户态程序使用gpio仅读写}

1. Open the device

`gpio_fd = open("/dev/gpio", O_RDWR)`

1. Configuring input output mode

`ioctl(fd, GPIO_DM_OUTPUT, &mode33)`

1. Output high and low level

`ioctl(fd, GPIO_WRITE_HIGH, &mode33)`

1. Reading the level

`ioctl(fd, GPIO_READ_VALUE, &mode27)`

#### 1.3.4 Hard-lock

##### Kernel state using hard-lock {#内核态使用hard-lock}

1. Include header file

`#include "drv_hardlock.h"`

1. Application for a lock

`kd_request_lock(rt_uint32_t num)`

1. Release lock

`kd_hardlock_unlock(rt_uint32_t num)`

#### 1.3.5 ADC

##### 1.3.5.1 User state msh using adc {#1351-用户态-msh-使用-adc}

The user's steps to get the adc sample value via msh are as follows:

1. Before using the device, it is necessary to find out whether the device exists, using the command adc probe followed by the name of the registered ADC device.

`msh />adc probe adc`
`probe adc success`

1. The channel number of the device can be enabled by using the command adc enable followed by the channel number;

`msh />adc enable 0`
`adc channel 0 enables success`

1. Data for a channel of the ADC device can be read using the command adc read followed by the channel number;

`msh />adc read 0`
`adc channel 0 read value is 0x00000796`

1. The command adc enable is used to disable a channel on a device, followed by the channel number;

`msh />adc disable 0`
`adc channel 0 disable success`

##### 1.3.5.2 User state programs using adc {#1352-用户态程序使用-adc}

The steps to obtain the adc sampling value in the user state program are as follows:

1. rt_device_find Finds the adc device. As shown below:

`rt_device_t adc_dev;`
`adc_dev = rt_device_find("adc");`

1. Open the adc device using the device handle. As shown below:

`ret = rt_device_open(adc_dev, RT_DEVICE_OFLAG_RDWR);`

1. Enable a channel of an adc device through the device handle. As shown below:

```text
uint32_t *p;
uint32_t channel = 0;
p = (uint32_t *)(intptr_t)channel;
ret = rt_device_control(adc_dev, 0, (void *)p);
```

1. Read data from adc via the device handle. As shown below:

```text
uint32_t channel = 0;
uint32_t reg_value;
rt_device_read(adc_dev, channel, (void *)&reg_value, sizeof(unsigned int));
```

1. Disable a channel of an adc device by means of a device handle when a channel of the adc is no longer used;

```text
uint32_t *p;
uint32_t channel = 0;
p = (uint32_t *)(intptr_t)channel;
ret = rt_device_control(adc_dev, 0, (void *)p);
```

##### 1.3.5.3 Kernel state programs using adc {#1353-内核态程序使用-adc}

1. Find adc equipment

The application obtains the device handle from the adc device name and can then operate the adc device, finding the device function as shown below:

`rt_device_t rt_device_find(const char* name);`

1. Enable adc channel

`rt_err_t rt_adc_enable(rt_adc_device_t dev, rt_uint32_t channel);`

1. Read adc channel sampling value

`rt_uint32_t rt_adc_read(rt_adc_device_t dev, rt_uint32_t channel);`

1. Close the adc channel

`rt_err_t rt_adc_disable(rt_adc_device_t dev, rt_uint32_t channel);`

#### 1.3.6 WDT

##### 1.3.6.1 User state programs using WDT {#1361-用户态程序使用wdt}

1. Opening the device node

`open(WDT_DEVICE_NAME, O_RDWR);`

1. Set timeout time

`ioctl(wdt_fd, CTRL_WDT_SET_TIMEOUT, &timeout);`

1. Start the watchdog timer

`ioctl(wdt_fd, CTRL_WDT_START, NULL);`

1. Dog!

`ioctl(wdt_fd, CTRL_WDT_KEEPALIVE, NULL)`

##### 1.3.6.2 Using WDT for kernel programs {#1362-内核态程序使用wdt}

1. Get the device handle

`wdt_dev = rt_device_find(WDT_DEVICE_NAME);`

1. Initialization equipment

`rt_device_init(wdt_dev);`

1. Set timeout time

`rt_device_control(wdt_dev, KD_DEVICE_CTRL_WDT_SET_TIMEOUT, &timeout);`

1. Start the watchdog timer

`rt_device_control(wdt_dev, KD_DEVICE_CTRL_WDT_START, RT_NULL);`

1. Dog!

`rt_device_control(wdt_dev, KD_DEVICE_CTRL_WDT_KEEPALIVE, RT_NULL);`

#### 1.3.7 OTP

The big core side OTP driver can support the kernel state other driver calls, user state application calls, etc. scenarios, below, will be described separately the use of OTP drive in these two applications scenarios, the use and care.

##### 1.3.7.1 User state programs using OTP {#1371-用户态程序使用-otp}

In rt-smart, the application passes through I/O Device management interface to access hardware equipment, which can be accessed by the application when the corresponding device is driven. The Rt-smart user layer is operated `/dev/otp` To access the OTP hardware, when the user-level application uses OTP, it can access the otp device by open, read, write, etc. The user-level application uses OTP for the following:

1. Add Header File `rtdevice.h`；
1. The application obtains the device handle based on the device name;
1. After obtaining the device handle, the application can open the device;
1. Initialization parameters, including displacement, buffer area, size;
1. Read/write data from OTP devices through device handles and parameter values;
1. Use the device handle to turn off the device.

The snippet code is as follows:

```c
#include <rtdevice.h>
#include <rtthread.h>

// Find equipment, get handles
otp_dev = rt_device_find(“otp”);

//  Open the device
ret = rt_device_open(otp_dev, RT_DEVICE_OFLAG_RDWR);

// Initializing read parameters and reading from OTP space values, which represent the offset of the OTP to be read, the byte length to be read, the buffer area
uint32_t pos = 0x0;
uint32_t  size = 0xC00;
uint32_t buffer[768] = {0};
ret = rt_device_read(otp_dev, pos, (void *)buffer, size);


// Initializing write parameters and writing to OTP space, the parameters representing the offset of the OTP written, the byte length written, and the value to be written
pos = 0x0;
size = 0x4;
buffer[0] = 0xff11ff11;
ret = rt_device_write(otp_dev, pos, (void *)buffer, size);

// Shut down the device
rt_device_close(otp_dev);

```

##### 1.3.7.2 Kernel state programs using OTP {#1372-内核态程序使用-otp}

In rt-smart, when a kernel-level driver wants to read and write OTP space, it simply calls the interface provided by the OTP driver. The specific steps are as follows:

1. Add Header File `drv_otp.h`；
1. (a) Obtaining device handles based on device name;
1. Initialization parameters, including displacement, buffer area, size;
1. Read/write data from OTP devices through device handles and parameter values;
   - otp_device_read
   - otp_device_write

The snippet code is as follows:

```c
#include drv_otp.h

// Get Handle
otp_dev = rt_device_find(“otp”);

// Reads 0xC00 bytes of data from the address (otp_read_base + 0x0)
uint32_t pos = 0x0;
uint32_t  size = 0xC00;
uint32_t buffer[768] = {0};
ret = otp_device_read(otp_dev, pos, (void *)buf, size);

// 0xff11ff11 writes to the address (otp_write_base + 0x0)
pos = 0x0;
size = 0x4;
buffer[0] = 0xff11ff11;
ret = otp_device_write(otp_dev, pos, (void *)buffer, size);

```

##### 1.3.7.3. Notes {#1373-注意事项}

When using the read-write API, the following key points need to be taken into account:

- Hazardous operation: OTP space is a single programmable area, and the bit cannot be recovered once it has been written from 0 to 1;
- Read-write offset: The base address of the read operation and the write operation are different, and the readable space of the OTP area is 1024 bytes. `(otp_read_base + 0x0)~(otp_read_base + 0xc00)` The length of the space is equal to the length of the space. `(otp_write_base + 0x0)~(otp_write_base + 0x200)`;
- Read and write size: size is a multiple of 4.

#### 1.3.8 TS

Big core side TS driver can support by kernel state other driver calls, user state application calls, etc. scenarios, below, will be separately introduced to the use of TS drive in these two applications scenarios, attention.

##### 1.3.8.1 User state programs using TS {#1381-用户态程序使用-ts}

In rt-smart, the application passes through I/O Device management interface to access hardware equipment, which can be accessed by the application when the corresponding device is driven. The Rt-smart user layer is operated `/dev/ts` The user-state application can use TS by: `open`、`read`、`close` The user-state application uses TS as follows:

1. Add Header File `rtdevice.h`；
1. The application obtains the device handle based on the device name;
1. After obtaining the device handle, the application can open the device;
1. Initialization parameters, including displacement, buffer area, size;
1. Read data from TS devices via device handles and parameter values;
1. Use the device handle to turn off the device.

The snippet code is as follows:

```c
#include <rtdevice.h>
#include <rtthread.h>

// Find equipment, get handles
ts_dev = rt_device_find(“ts”);

//  Open the device
ret = rt_device_open(ts_dev, RT_DEVICE_OFLAG_RDWR);

// Initializing read parameters and reading values from TS device, representing the offset of the TS to be read, byte length to be read, buffer area
uint32_t pos = 0x0;
uint32_t  size = 0x0;
uint32_t buffer[1] = {0};
ret = rt_device_read (ts_dev, pos, (void *)buffer, size);

ts_val = *(uint32_t *)buffer;
code = (double)(ts_val & 0xfff);

usleep(2600000);

if(ts_val >> 12)
{
    temp = (1e-10 * pow(code, 4) * 1.01472 - 1e-6 * pow(code, 3) * 1.10063 + 4.36150 * 1e-3 * pow(code, 2) - 7.10128 * code + 3565.87);

    printf("ts_val: 0x%x, TS = %lf C\n", ts_val, temp);
}

// Shut down the device
rt_device_close(ts_dev);

```

##### 1.3.8.2 Kernel state programs using TS {#1382-内核态程序使用-ts}

In rt-smart, when the kernel state other drivers want to read the chip heat, they simply call the interface provided by the TS driver. The specific steps are shown below:

1. Add Header File `drv_ts.h`；
1. (a) Obtaining device handles based on device name;
1. Initialization parameters, including displacement, buffer area, size;
1. Read temperature data from TS devices via device handles and parameter values;
   - ts_device_read

The snippet code is as follows:

```c
#include drv_ts.h

// Find equipment, get handles
ts_dev = rt_device_find(“ts”);

// Initializing read parameters and reading values from TS device, representing the offset of the TS to be read, byte length to be read, buffer area
uint32_t pos = 0x0;
uint32_t  size = 0x0;
uint32_t buffer[1] = {0};
ret = ts_device_read (ts_dev, pos, (void *)buffer, size);

```

##### 1.3.8.3. Notes {#1383-注意事项}

When calling the API to read TS temperatures, the following key points need to be noted:

- The TS driver reads the tsensor register and returns the value of the register, but the value of the register is not the real temperature value, and the conversion is done using a mathematical formula. The detailed formula information is as follows:

```c
// The code is the result of reading the value from the TS register, retaining 12 bits, and temp is the chip temperature.
code = ts_val & 0xfff;
temp = (1e-10 * pow(code, 4) * 1.01472 - 1e-6 * pow(code, 3) * 1.10063 + 4.36150 * 1e-3 * pow(code, 2) - 7.10128 * code + 3565.87);

```

#### 1.3.9 PWM

Currently, PWM drivers only provide call methods from the kernel state, which are used as follows:

##### 1.3.9.1 Kernel state programs using PWM {#1391-内核态程序使用pwm}

```c
pwm_demo:
    pwm_dev = (struct rt_device_pwm *)rt_device_find(PWM_DEV_NAME);
    /* Set PWM cycle and pulse width */
    period = 100000;         /* PWM cycle, in nanosecondsns */
    pulse = 50000;          /* PWM positive pulse width value, in nanosecondsns */
    rt_pwm_set(pwm_dev, PWM_DEV_CHANNEL_2, period, pulse);
    period = 100000;
    pulse = 25000;
    rt_pwm_set(pwm_dev, PWM_DEV_CHANNEL_3, period, pulse);
    period = 100000;
    pulse = 75000;
    rt_pwm_set(pwm_dev, PWM_DEV_CHANNEL_4, period, pulse);
    /* Enable devices, different channels of the same route pwm only need any channel to enable once */
    rt_pwm_enable(pwm_dev, PWM_DEV_CHANNEL_2);
    rt_pwm_enable(pwm_dev, PWM_DEV_CHANNEL_4);
    sleep(10);
    /* disable synchronous */
    rt_pwm_disable(pwm_dev, PWM_DEV_CHANNEL_2);
    rt_pwm_disable(pwm_dev, PWM_DEV_CHANNEL_4);
```

##### 1.3.9.2 FinSH commands using PWM {#1392-finsh命令使用pwm}

```shell
设置 PWM 设备的某个通道的周期和占空比
msh />pwm_set pwm1 1 500000 5000

使能 PWM 设备的某个通道
msh />pwm_enable pwm1 1

关闭 PWM 设备的某个通道
msh />pwm_disable pwm1 1
```

##### 1.3.9.3. Notes {#1393-注意事项}

The K230 has six PWM channels, channel 0 ~ 2 (pwm 0 ~ 2) is a single-channel PWM, channel 3 ~ 5 (pwm 3 ~ 5) is a single-channel PWM, and when using multi-channel PWM at the same time, the same one-channel PWM can be enabled by selecting one of the channels.
such as [1.3.9.1](#1391-内核态程序使用pwm) In the example in the first paragraph, channel3 and channel4 only enable channel4, and channel3 is also enabled.

#### 1.3.10 RTC

##### 1.3.10.1 Kernel state using RTC {#13101-内核态使用rtc}

RTC driver provides a call method for the kernel state, which is used as follows:

```c
time_t now;
rt_device_t device = RT_NULL;

device = rt_device_find(RTC_NAME);
rt_device_open(device, 0);
set_date(2024, 1, 1); //Set date
set_time(12, 30, 0); //Setting time

while(1)
{
    now = time(RT_NULL); //Get current time
    rt_kprintf("%s\n", ctime(&now)); //打印
    rt_thread_mdelay(1000);
}
```

If you want to use the interrupt function of the K230 RTC, please refer to the following example:

```c
void user_alarm_callback(void)
{
    rt_kprintf("[ user alarm callback function. ]\n");
}

void alarm_rtc()
{
    time_t now;
    uint32_t i;
    struct tm p_tm;
    rt_device_t dev = RT_NULL;
    struct rt_alarm * alarm = RT_NULL;
    struct kd_alarm_setup setup;

    dev = rt_device_find(RTC_NAME);
    rt_device_open(dev, 0);
    set_date(2024, 1, 1);
    set_time(1, 1, 0);

    now = time(RT_NULL);
    gmtime_r(&now,&p_tm);
    setup.flag = RTC_INT_TICK_SECOND; //The second tick interrupt, triggered every second, refer to macro definition
    setup.tm.tm_year = p_tm.tm_year;
    setup.tm.tm_mon = p_tm.tm_mon;
    setup.tm.tm_mday = p_tm.tm_mday;
    setup.tm.tm_wday = p_tm.tm_wday;
    setup.tm.tm_hour = p_tm.tm_hour;
    setup.tm.tm_min = p_tm.tm_min;
    setup.tm.tm_sec = p_tm.tm_sec;

    rt_device_control(dev, RT_DEVICE_CTRL_RTC_SET_CALLBACK, &user_alarm_callback); //set rtc interrupt callback

    rt_device_control(dev, RT_DEVICE_CTRL_RTC_SET_ALARM, &setup);   //set alarm time

    for (i=0; i<5; i++)
    {
        now = time(RT_NULL);
        rt_kprintf("%s\n", ctime(&now));
        rt_thread_mdelay(1000);
    }
    rt_device_control(dev, RT_DEVICE_CTRL_RTC_STOP_ALARM, RT_NULL); //close interrupt
    rt_device_close(dev);
}
```

##### 1.3.10.2. Notes {#13102-注意事项}

When using the RTC module of the K230, the PMU must be activated when the chip is charged (please refer to the PMU documentation), otherwise the RTC will not work.

For example, in the K230-USIP-EVB-LP3-V1.1, the pins io13 io14 of the J1 region must be connected after charging.

The RTC of the K230 supports two interrupt modes:

```text
1、alarm中断(定时中断)，在定时时间到时只产生一次中断。最大精度：秒

2、tick中断(周期中断)，如每秒钟，每分钟，每小时，每天等都会产生中断。最大精度：1/64秒
```

#### 1.3.11 TIMER

##### 1.3.11.1 Kernel state using TIMER {#13111-内核态使用timer}

The TIMER driver provides a call method for the kernel state, which can be used as follows:

```c
static rt_err_t tmr_timeout_cb(rt_device_t dev, rt_size_t size)
{
    rt_kprintf("hwtimer timeout callback fucntion @tick\n");
    return RT_EOK;
}

/* The following example code omits error checks for function calls for reference only.*/
void test_hwtimer(void)
{
    rt_hwtimerval_t timerval;
    rt_hwtimer_mode_t mode;
    rt_size_t tsize;
    rt_uint32_t freq = 25000000;  /* Counting frequency Optional 12.5M 25M 50M 100M*/

    tmr_dev_0 = rt_device_find("hwtimer0");
    tmr_dev_1 = rt_device_find("hwtimer1");

    rt_device_open(tmr_dev_0, RT_DEVICE_OFLAG_RDWR);
    rt_device_open(tmr_dev_1, RT_DEVICE_OFLAG_RDWR);

    /* Set the count frequency represented by freq to the timer */
    rt_device_control(tmr_dev_0, HWTIMER_CTRL_FREQ_SET, &freq)
    /* freq If not set, drive uses the default count frequency */


    /* Binding interrupt callback function */
    rt_device_set_rx_indicate(tmr_dev_0, tmr_timeout_cb);
    rt_device_set_rx_indicate(tmr_dev_1, tmr_timeout_cb);

    timerval.sec = 10;
    timerval.usec = 0;
    tsize = sizeof(timerval);
    mode = HWTIMER_MODE_ONESHOT;

    rt_device_control(tmr_dev_0, HWTIMER_CTRL_MODE_SET, &mode);

    /* Set countdown time to timer */
    rt_device_write(tmr_dev_0, 0, &timerval, tsize);

    timerval.sec = 5;
    timerval.usec = 0;
    tsize = sizeof(timerval);
    mode = HWTIMER_MODE_ONESHOT;

    rt_device_control(tmr_dev_1, HWTIMER_CTRL_MODE_SET, &mode);
    rt_device_write(tmr_dev_1, 0, &timerval, tsize);

    while(1)
    {
        /* Get current count value */
        rt_device_read(tmr_dev_0, 0, &timerval, sizeof(timerval));
        rt_kprintf("Read timer0: Sec = %d, Usec = %d\n", timerval.sec, timerval.usec);

        rt_device_read(tmr_dev_1, 0, &timerval, sizeof(timerval));
        rt_kprintf("Read timer1: Sec = %d, Usec = %d\n", timerval.sec, timerval.usec);

        rt_thread_mdelay(1000);
    }

}
```

##### 1.3.11.2. Notes {#13112-注意事项}

When setting the frequency of the freq count, only 12.5M 25M 50M 100M can be selected, other values cannot be set, the greater the frequency, the higher the counting accuracy.

## 2. API references {#2-api-参考}

### 2.1 Kernel state API {#21-内核态-api}

#### 2.1.1 UART

The UART module provides the following APIs:

- [rt_serial_init](#2111-rt_serial_init)
- [rt_serial_open](#2112-rt_serial_open)
- [rt_serial_close](#2113-rt_serial_close)
- [rt_serial_read](#2114-rt_serial_read)
- [rt_serial_write](#2115-rt_serial_write)
- [rt_serial_control](#2116-rt_serial_control)

##### 2.1.1.1 rt_serial_init

Description

Initializes a serial device.

Syntax

`rt_serial_init(struct rt_device *dev)`

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| dev      | Equipment handle | Input      |

Return value

| Return value | Description |
|--------|------|
| RT_EOK | Success |
| Other   | Failure |

##### 2.1.1.2 rt_serial_open

Description

Open a serial device.

Syntax

`rt_serial_open(struct rt_device *dev, rt_uint16_t oflag)`

Parameters

| Parameter name | Description                                                                                    | Input/output |
|----------|-----------------------------------------------------------------------------------------|-----------|
| dev      | Equipment handle                                                                                | Input      |
| oflag    | `RT_DEVICE_FLAG_INT_RX RT_DEVICE_FLAG_DMA_RX` `RT_DEVICE_FLAG_INT_TX` `RT_DEVICE_FLAG_DMA_TX` | Input      |

Return value

| Return value  | Description |
|---------|------|
| RT_EOK  | Success |
| -RT_EIO | Failure |

##### 2.1.1.3 rt_serial_close

Description

Shut down a serial device.

Syntax

`rt_serial_close(struct rt_device *dev)`

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| dev      | Equipment handle | Input      |

Return value

| Return value | Description |
|--------|------|
| RT_EOK | Success |
| Other   | Failure |

##### 2.1.1.4 rt_serial_read

Description

Read serial data.

Syntax

`rt_serial_read(struct rt_device *dev, rt_off_t pos, void *buffer, rt_size_t size)`

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| dev      | Equipment handle           | Input      |
| pos      | Offset, set to zero      | Input      |
| buffer   | Pointers for loading data | Input      |
| size     | Size to read       | Input      |

Return value

| Return value    | Description           |
|-----------|----------------|
| rt_size_t | Number of bytes read |

##### 2.1.1.5 rt_serial_write

Description

Send serial data.

Syntax

`rt_serial_write(struct rt_device *dev, rt_off_t pos, void *buffer, rt_size_t size)`

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| dev      | Equipment handle           | Input      |
| pos      | Offset, set to zero      | Input      |
| buffer   | Pointers to write to data | Input      |
| size     | Size to write       | Input      |

Return value

| Return value    | Description         |
|-----------|--------------|
| rt_size_t | Number of bytes written |

##### 2.1.1.6 rt_serial_control

Description

Through the control interface, the application can configure the serial device, such as changing the parameters of port rate, data bit, calibration bit, receiving buffer size, stop bit, etc.

Syntax

`rt_serial_control(struct rt_device *dev, int cmd, void *args)`

Parameters

| Parameter name | Description                                           | Input/output |
|----------|------------------------------------------------|-----------|
| dev      | Equipment handle                                       | Input      |
| cmd      | Command control word, preferable value: `RT_DEVICE_CTRL_CONFIG`      | Input      |
| args     | Parameters of control, preferable type: `struct serial_configure` | Input      |

Return value

| Return value     | Description               |
|------------|--------------------|
| RT_EOK     | Function execution successful       |
| -RT_ENOSYS | Execution failed, dev empty |
| Other       | Failure to implement           |

Chip-specific differences

None.

Requirements

Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

#### 2.1.2 I2C

The I2C module provides the following APIs:

- [rt_i2c_bus_device_find](#2121-rt_i2c_bus_device_find)
- [rt_i2c_master_send](#2122-rt_i2c_master_send)
- [rt_i2c_master_recv](#2123-rt_i2c_master_recv)
- [rt_i2c_transfer](#2124-rt_i2c_transfer)

##### 2.1.2.1 rt_i2c_bus_device_find

Description

Find the i2c bus.

Syntax

`rt_i2c_bus_device_find(const char *bus_name)`

Parameters

| Parameter name | Description        | Input/output |
|----------|-------------|-----------|
| bus_name | I2C bus name | Input      |

Return value

| Return value  | Description                       |
|---------|----------------------------|
| rt_i2c_bus_device* | The function is successfully executed and returns to the bus handle |
| RT_NULL | Bus does not exist                 |

##### 2.1.2.2 rt_i2c_master_send

Description

Send data from the device to I2C.

Syntax

```text
rt_i2c_master_send(struct rt_i2c_bus_device *bus,
rt_uint16_t addr,
rt_uint16_t flags,
const rt_uint8_t *buf,
rt_uint32_t count);
```

Parameters

| Parameter name | Description                                                                  | Input/output |
|----------|-----------------------------------------------------------------------|-----------|
| bus      | I2c bus handle                                                           | Input      |
| addr     | I2C from device address                                                        | Input      |
| flags    | Marker position, which may be `RT_I2C_WR RT_I2C_RD` and other marking bits, may be &#96;|&#96; Operations | Input      |
| buf      | Data buffer for data to be sent                                                  | Input      |
| count    | Size of data to be sent (bytes)                                          | Input      |

Return value

| Return value | Description                                 |
|--------|--------------------------------------|
| Positive value | Successful, returns number of bytes sent |
| Negative value | Failure                                 |

##### 2.1.2.3 rt_i2c_master_recv

Description

Send data from the device to I2C.

Syntax

```text
rt_i2c_master_recv(struct rt_i2c_bus_device *bus,
rt_uint16_t addr,
rt_uint16_t flags,
rt_uint8_t *buf,
rt_uint32_t count)
```

Parameters

| Parameter name | Description                                                                  | Input/output |
|----------|-----------------------------------------------------------------------|-----------|
| bus      | I2c bus handle                                                           | Input      |
| addr     | I2C from device address                                                        | Input      |
| flags    | Marker position, which may be `RT_I2C_WR` `RT_I2C_RD` and other marking bits, may be &#96;|&#96; Operations | Input      |
| buf      | Receiving data data buffer                                                    | Input      |
| count    | Size of received data (bytes)                                            | Input      |

Return value

| Return value | Description                 |
|--------|---------------------|
| Positive value | Successful, returns the number of bytes received |
| Negative value | Failure                   |

##### 2.1.2.4 rt_i2c_transfer

Description

Send data from the device to I2C.

Syntax

```text
rt_i2c_transfer(struct rt_i2c_bus_device *bus,
struct rt_i2c_msg msgs[],
rt_uint32_t num)
```

Parameters

| Parameter name | Description                 | Input/output |
|----------|----------------------|-----------|
| bus      | I2c bus handle          | Input      |
| msg      | Message array pointer to be transmitted | Input      |
| num      | Number of elements in the message array   | Input      |

Return value

| Return value | Description                                 |
|--------|--------------------------------------|
| 0    | Failed, bus does not support operation |
| Positive value | Success, returns the number of messages transmitted |
| -RT_EIO | Transmission failed |

Chip-specific differences

None.

Requirements

Header files: `drivers/i2c.h`

Notes

No

Example

No

Related topics

No

#### 2.1.3 GPIO

The GPIO module provides the following APIs:

- [kd_pin_mode](#2131-kd_pin_mode)
- [kd_pin_write](#2132-kd_pin_write)
- [kd_pin_read](#2133-kd_pin_read)
- [kd_pin_attach_irq](#2134-kd_pin_attach_irq)
- [kd_pin_detach_irq](#2135-kd_pin_detach_irq)
- [kd_pin_irq_enable](#2136-kd_pin_irq_enable)
- [gpio_device_ioctl](#2137-gpio_device_ioctl)

##### 2.1.3.1 kd_pin_mode

Description

Sets the input output mode of the gpio pipe.

Syntax

`kd_pin_mode(rt_base_t pin, rt_base_t mode)`

Parameters

| Parameter name | Description                                                                                | Input/output |
|----------|-------------------------------------------------------------------------------------|-----------|
| pin      | gpio number                                                                            | Input      |
| mode     | Model. `GPIO_DM_INPUT`、`GPIO_DM_INPUT_PULL_DOWN`、`GPIO_DM_INPUT_PULL_UP`、`GPIO_DM_OUTPUT` | Input      |

Return value

| Return value | Description |
|--------|------|
| RT_EOK | Success |
| Other   | Failure |

##### 2.1.3.2 kd_pin_write

Description

Set the gpio pipe foot level.

Syntax

`kd_pin_write(rt_base_t pin, rt_base_t value)`

Parameters

| Parameter name | Description                                | Input/output |
|----------|-------------------------------------|-----------|
| pin      | gpio number                            | Input      |
| value    | Level state. `GPIO_PV_LOW`、`GPIO_PV_HIGH` | Input      |

Return value

| Return value   | Description |
|----------|------|
| No return value |      |

##### 2.1.3.3 kd_pin_read

Description

Set the gpio pipe foot level.

Syntax

`kd_pin_read(rt_base_t pin)`

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| pin      | gpio number | Input      |

Return value

| Return value | Description                   |
|--------|------------------------|
| 0      | Tube foot current status low level     |
| 1      | Pipe foot current level state high level |

##### 2.1.3.4 kd_pin_attach_irq

Description

Binding pipe foot interrupt function and setting interrupt mode.

Syntax

`kd_pin_attach_irq(rt_int32_t pin,rt_uint32_t mode, void (*hdr)(void *args), void *args)`

Parameters

| Parameter name | Description                                                                                    | Input/output |
|----------|-----------------------------------------------------------------------------------------|-----------|
| pin      | gpio number                                                                                | Input      |
| mode     | Interrupt mode. `GPIO_PE_RISING`、 `GPIO_PE_FALLING`、 `GPIO_PE_BOTH`、 `GPIO_PE_HIGH`、 `GPIO_PE_LOW` | Input          |
| hdr      | Interrupt callback function, user-defined                                                                | Input          |
| args     | The parameters for the interrupt callback function, which can be RT_NULL                                                       | Input          |

Return value

| Return value | Description     |
|--------|----------|
| RT_EOK | Binding successful |
| Error code | Binding failed |

##### 2.1.3.5 kd_pin_detach_irq

Description

Unbind the pipe interrupt function and disable the interrupt enablement of the gpio pipe.

Syntax

`kd_pin_detach_irq(rt_int32_t pin)`

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| pin      | gpio number | Input      |

Return value

| Return value   | Description     |
|----------|----------|
| Pipe foot number | Unlocked successfully. |
| Error code   | Unleashing failure |

##### 2.1.3.6 kd_pin_irq_enable

Description

The interrupt of the gpio pipe is enabled.

Syntax

`kd_pin_irq_enable(rt_base_t pin, rt_uint32_t enabled)`

Parameters

| Parameter name | Description                 | Input/output |
|----------|----------------------|-----------|
| pin      | gpio number             | Input      |
| enabled  | Whether it is enabling. `True/false` | Input    |

Return value

| Return value | Description     |
|--------|----------|
| RT_EOK | Making Success |
| Error code | Enable failure |

##### 2.1.3.7 gpio_device_ioctl

Description

gpio function control.

Syntax

`gpio_device_ioctl(rt_device_t dev, int cmd, void *args)`

Parameters

| Parameter name | Description      | Input/output |
|---------|-----------|----------|
| dev      | gpio handle | Input    |
| cmd      | Control commands. `KD_GPIO_DM_OUTPUT`、 `KD_GPIO_DM_INPUT`、 `KD_GPIO_DM_INPUT_PULL_UP`、 `KD_GPIO_DM_INPUT_PULL_DOWN`、 `KD_GPIO_WRITE_LOW`、 `KD_GPIO_WRITE_HIGH`、 `KD_GPIO_READ_VALUE` | Input |
| args     | Data structure pointers for data transmitted from users, which should include pipe foot numbers in the data structure | Input |

Return value

| Return value | Description |
|--------|------|
| RT_EOK | Success |
| Error code | Failure |

Chip-specific differences

None.

Requirements

Header files: `drv_gpio.h`

Notes

No

Example

No

Related topics

No

#### 2.1.4 Hard-lock

The Hard-lock module provides the following APIs:

- [kd_request_lock](#2141-kd_request_lock)
- [kd_hardlock_lock](#2142-kd_hardlock_lock)
- [kd_hardlock_unlock](#2143-kd_hardlock_unlock)

##### 2.1.4.1 kd_request_lock

Description

Application for use of lock.

Syntax

`kd_request_lock(rt_uint32_t num)`

Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| num      | Lock number. 0&#92;~127 | Input      |

Return value

| Return value | Description     |
|--------|----------|
| 0      | Application successful |
| -1     | Application failed |

##### 2.1.4.2 kd_hardlock_lock

Description

Lock it.

Syntax

`kd_hardlock_lock (rt_uint32_t num)`

Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| num      | Lock number. 0&#92;~127 | Input      |

Return value

| Return value | Description                         |
|--------|------------------------------|
| 0      | Locked successfully.                     |
| -1     | The lock is locked, it can't be locked this time. |

##### 2.1.4.3 kd_hardlock_unlock

Description

Lock it.

Syntax

`kd_hardlock_unlock (rt_uint32_t num)`

Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| num      | Lock number. 0&#92;~127 | Input      |

Return value

| Return value   | Description |
|----------|------|
| No return value  |      |

Chip-specific differences

None.

Requirements

Header files: `drv_hardlock.h`

Notes

No

Example

No

Related topics

No

#### 2.1.5 ADC

The ADC module provides the following APIs:

- [rt_device_find](#2151-rt_device_find)
- [rt_adc_enable](#2152-rt_adc_enable)
- [rt_adc_read](#2153-rt_adc_read)
- [rt_adc_disable](#2154-rt_adc_disable)

##### 2.1.5.1 rt_device_find

Description

The application obtains the device handle based on the ADC device name and can then operate the ADC device.

Syntax

`rt_device_t rt_device_find(const char* name);`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| name     | adc device name  | Input      |

Return value

| Return value   | Description                               |
|----------|------------------------------------|
| Equipment handle | Finding the corresponding device will return the corresponding device handle |
| RT_NULL  | No device found                       |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.1.5.2 rt_adc_enable

Description

This function enables the adc device by enabling the device before reading the adc device data.

Syntax

`rt_err_t rt_adc_enable(rt_adc_device_t dev, rt_uint32_t channel);`

Parameters

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| dev      | adc device handle | Input      |
| channel  | ADC channel     | Input      |

Return value

| Return value     | Description                   |
|------------|------------------------|
| RT_EOK     | Success                   |
| -RT_ENOSYS | Failed, device operation method is empty |
| Other error codes | Failure                   |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.1.5.3 rt_adc_read

Description

Reading the adc channel sampling value can be done by this function.

Syntax

`rt_err_t rt_adc_read(rt_adc_device_t dev, rt_uint32_t channel);`

Parameters

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| dev      | adc device handle | Input      |
| channel  | ADC channel     | Input      |

Return value

| Return value     | Description       |
|------------|------------|
| Read values | Read values |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.1.5.4 rt_adc_disable

Description

The closure of the adc channel can be done by this function.

Syntax

`rt_err_t rt_adc_disable(rt_adc_device_t dev, rt_uint32_t channel);`

Parameters

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| dev      | adc device handle | Input      |
| channel  | ADC channel     | Input      |

Return value

| Return value     | Description                   |
|------------|------------------------|
| RT_EOK     | Success                   |
| -RT_ENOSYS | Failed, device operation method is empty |
| Other error codes | Failure                   |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

#### 2.1.6 WDT

The WDT module provides the following APIs:

- [rt_device_find](#2161-rt_device_find)
- [rt_device_init](#2162-rt_device_init)
- [rt_device_control](#2163-rt_device_control)

##### 2.1.6.1 rt_device_find

Description

The application obtains the device handle based on the WDT device name and can then operate the WDT device.

Syntax

`rt_device_t rt_device_find(const char* name);`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| name     | wdt Device Name  | Input      |

Return value

| Return value   | Description                               |
|----------|------------------------------------|
| Equipment handle | Finding the corresponding device will return the corresponding device handle |
| RT_NULL  | No device found                       |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.1.6.2 rt_device_init

Description

Initialized WDT equipment, mainly for `timeout table` The initialization of the

Syntax

`rt_err_t rt_device_init(rt_device_t dev)`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| dev     | wdt device handle  | Input      |

Return value

| Return value     | Description          |
|-----------|---------------|
| RT_EOK    | Initialization successful     |

Chip-specific differences

None.

Requirements

- Header files: `rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.1.6.3 rt_device_control

Description

Functional functions, which can call down different functions depending on the cmd input, similar to the user-level ioctl function.

Syntax

`rt_err_t rt_device_control(rt_device_t dev, int cmd, void *arg)`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| dev     | wdt device handle         | Input |
| cmd     | wdt control function macro definition | Input |
| arg     | Indicator of incoming data      | Input |

Return value

| Return value     | Description             |
|-----------|-----------------|
| RT_EOK    | Function call successful      |
| RT_EINVAL | The requested URL was not found on this server.      |
| RT_ENOSYS | Driver without control interface |

Chip-specific differences

None.

Requirements

- Header files: `rtthread.h`

Notes

No

Example

No

Related topics

No

#### 2.1.7 OTP

In big core rt-smart, the OTP module provides the following APIs:

- [otp_device_read](#2171-otp_device_read)
- [otp_device_write](#2172-otp_device_write)

##### 2.1.7.1 otp_device_read

Description

Read OTP space, readable range: offset 0x0~0xbfc, size 0xc00.

Syntax

otp_device_read(rt_device_t dev, rt_off_t pos, void \*buffer, rt_size_t size);

Parameters

| Parameter name        | Description                                          | Input/output |
|-----------------|----------------------------------------------|-----------|
| dev             | Equipment handle                                      | Input      |
| pos             | The offset of the address to read                             | Input      |
| buffer          | The memory buffer pointer, read data will be stored in the buffer   | Output      |
| size            | Size of read data (bytes)                         | Input      |

Return value

| Return value                 | Description                            |
|-----------------------|---------------------------------|
| Read the actual size of the data      | United in bytes byte                 |
| 0                     | Read failed, refer to error code definition          |

Chip-specific differences

No

Requirements

- Header files: drv_otp.h
- Library: 无

Notes

No

Example

No

Related topics

No

##### 2.1.7.2 otp_device_write

Description

Write OTP space, writeable range: offset 0x0~0x1fc, size 0x200.

Syntax

otp_device_write(rt_device_t dev, rt_off_t pos, const void \*buffer, rt_size_t size);

Parameters

| Parameter name        | Description                                          | Input/output |
|-----------------|----------------------------------------------|-----------|
| dev             | Equipment handle                                      | Input      |
| pos             | The offset to write to the data                             | Input      |
| buffer          | Memory buffer pointer, where data is to be written                | Output      |
| size            | Size of inhaled data (bytes)                         | Input      |

Return value

| Return value                 | Description                            |
|-----------------------|---------------------------------|
| Actual size of the written data      | United in bytes byte                 |
| 0                     | Write failed, refer to error code definition          |

Chip-specific differences

No

Requirements

- Header files: drv_otp.h
- Library: 无

Notes

No

Example

No

Related topics

No

#### 2.1.8 TS

In big core rt-smart, the TS module provides the following APIs:

- [ts_device_read](#2181-ts_device_read)

##### 2.1.8.1 ts_device_read

Description

Read the chip temperature.

Syntax

ts_device_read(rt_device_t dev, rt_off_t pos, void \*buffer, rt_size_t size);

Parameters

| Parameter name        | Description                                          | Input/output |
|-----------------|----------------------------------------------|-----------|
| dev             | Equipment handle                                      | Input      |
| pos             | To read the address offset, set to 0                     | Input      |
| buffer          | The memory buffer pointer, read data will be stored in the buffer    | Output      |
| size            | The size of the data to be read (in bytes), set to 0                 | Input      |

Return value

| Return value                 | Description                            |
|-----------------------|---------------------------------|
| Read the actual size of the data      | United in bytes byte                 |
| 0                     | Read failed, refer to error code definition          |

Chip-specific differences

No

Requirements

- Header files: drv_ts.h
- Library: 无

Notes

No

Example

No

Related topics

No

#### 2.1.9 PWM

The PWM module provides the following kernel state APIs:

- [rt_pwm_set](#2191-rt_pwm_set)
- [rt_pwm_enable](#2192-rt_pwm_enable)
- [rt_pwm_disable](#2193-rt_pwm_disable)

##### 2.1.9.1 rt_pwm_set

Description

Set the cycle and positive pulse width of the PWM device.

Syntax

`rt_pwm_set(struct rt_device_pwm *device, int channel, rt_uint32_t period, rt_uint32_t pulse)`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| device   | PWM device handle   | Input      |
| channel  | pwm channel number      | Input      |
| period   | pwm cycle (ns)    | Input      |
| pulse    | pwm Positive pulse width (ns) | Input    |

Return value

| Return value      | Description            |
|-------------|----------------|
| RT_EOK      | Success            |
| -RT_EIO     | device is empty     |
| -RT_ENOSYS  | The device operation method is empty |
| Other error codes   | Failure to implement        |

Chip-specific differences

None.

Requirements

- Header files: `drivers/rt_drv_pwm.h`

Notes

No

Example

No

Related topics

No

##### 2.1.9.2 rt_pwm_enable

Description

Enables PWM devices.

Syntax

`rt_err_t rt_pwm_enable(struct rt_device_pwm *device, int channel);`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| device   | PWM device handle   | Input      |
| channel  | pwm channel number      | Input      |

Return value

| Return value      | Description             |
|-------------|-----------------|
| RT_EOK      | Equipment for success     |
| -RT_ENOSYS  | The device operation method is empty |
| Other error codes   | Device enablement failure     |

Chip-specific differences

None.

Requirements

- Header files: `drivers/rt_drv_pwm.h`

Notes

No

Example

No

Related topics

No

##### 2.1.9.3 rt_pwm_disable

Description

Turn off the PWM device corresponding channel.

Syntax

`rt_err_t rt_pwm_disable(struct rt_device_pwm *device, int channel);`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| device   | PWM device handle   | Input      |
| channel  | pwm channel number      | Input      |

Return value

| Return value      | Description             |
|-------------|-----------------|
| RT_EOK      | Device shut down successfully     |
| -RT_EIO     | The device handle is empty     |
| Other error codes   | Shutdown failed     |

Chip-specific differences

None.

Requirements

- Header files: `drivers/rt_drv_pwm.h`

Notes

No

Example

No

Related topics

No

#### 2.1.10 RTC

The PWM module provides the following kernel state APIs:

- [set_date](#21101-set_date)
- [set_time](#21102-set_time)

##### 2.1.10.1 set_date

Description

Set date, year, month, day.

Syntax

`rt_err_t set_date(rt_uint32_t year, rt_uint32_t month, rt_uint32_t day)`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| year   | Year to be set     | Input      |
| month  | Month to be set     | Input      |
| day    | Day to be set       | Input      |

Return value

| Return value      | Description                   |
|-------------|-----------------------|
| RT_EOK      | Setup successful               |
| -RT_ERROR   | Failed, no rtc device found |
| Other error codes   | Failure                   |

Chip-specific differences

None.

Requirements

- Header files: `time.h`

Notes

No

Example

No

Related topics

No

##### 2.1.10.2 set_time

Description

Set date, year, month, day.

Syntax

`rt_err_t set_time(rt_uint32_t hour, rt_uint32_t minute, rt_uint32_t second)`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| hour     | To be set     | Input      |
| minute   | Sub to be set     | Input      |
| second   | Seconds to set     | Input      |

Return value

| Return value      | Description                   |
|-------------|-----------------------|
| RT_EOK      | Setup successful               |
| -RT_ERROR   | Failed, no rtc device found |
| Other error codes   | Failure                   |

Chip-specific differences

None.

Requirements

- Header files: `time.h`

Notes

No

Example

No

Related topics

No

#### 2.1.11 TIMER

The TIMER module provides the following kernel state APIs:

- `rt_device_open`
- `rt_device_control`
- [rt_device_set_rx_indicate](#21111-rt_device_set_rx_indicate)
- `rt_device_read`
- `rt_device_write`

##### 2.1.11.1 rt_device_set_rx_indicate

Description

Sets the callback function to be called when the device receives data.

Syntax

`rt_err_t rt_device_set_rx_indicate(rt_device_t dev, rt_err_t (*rx_ind)(rt_device_t dev, rt_size_t size))`

Parameters

| Parameter name  | Description          | Input/output |
|----------|---------------|-----------|
| dev      | Open device handle | Input      |
| *rx_ind  | Callback function pointer   | Input      |

Return value

| Return value      | Description                   |
|-------------|-----------------------|
| RT_EOK      | Setup successful               |
| Other error codes   | Failure                   |

Chip-specific differences

None.

Requirements

- Header files: `rtthread.h`

Notes

No

Example

No

Related topics

No

### 2.2 User state API {#22-用户态-api}

#### 2.2.1 ADC

The ADC module provides the following APIs in user mode:

- [rt_device_find](#2211-rt_device_find)
- [rt_device_open](#2212-rt_device_open)
- [rt_device_control](#2213-rt_device_control)
- [rt_device_read](#2214-rt_device_read)

##### 2.2.1.1 rt_device_find

Description

Find Device. This function locates a device by the specified name. The application obtains the device handle based on the device name, and can then operate the device.

Syntax

`rt_device_t rt_device_find(const char *name);`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| name     | The name of the device.  | Input      |

Return value

| Return value      | Description             |
|-------------|------------------|
| rt_device_t | Return to the device handle successfully |
| RT_NULL     | RT_NULL = 1 |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.1.2 rt_device_open

Description

Open device. The device handle allows the application to open and close a device, detecting whether the device is initialized when it is opened, and calling the initialization interface initialization device by default if it is not initialized.

Syntax

`rt_err_t rt_device_open(rt_device_t dev, rt_uint16_t oflag);`

Parameters

| Parameter name | Description                                           | Input/output |
|----------|------------------------------------------------|-----------|
| dev      | Equipment handle                                       | Input      |
| oflag    | On mode marking bits of the device, support `RT_DEVICE_FLAG_RDWR` | Input      |

Return value

| Return value    | Description            |
|-----------|-----------------|
| RT_EOK    | Returns successfully RT_EOK |
| Error code | Error code 404  |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.1.3 rt_device_control

Description

This function will perform various control functions on the device, enabling a certain channel of the adc device.

Syntax

`rt_err_t rt_device_control(rt_device_t dev, int cmd, void *arg);`

Parameters

| Parameter name | Description                                                                                           | Input/output |
|----------|------------------------------------------------------------------------------------------------|-----------|
| dev      | Equipment handle                                                                                       | Input      |
| cmd      | Command control word, this parameter is usually associated with the device driver. 0 represents enabling the adc corresponding channel, 1 represents disabling the adc corresponding channel | Input      |
| arg      | The parameters related to the control command. Here corresponds to adc Channel number                                                        | Input      |

Return value

| Return value    | Description            |
|-----------|-----------------|
| RT_EOK    | Returns successfully RT_EOK |
| Error code | Error code 404  |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

- The channel number should be passed using the sample code in Part 3 of Section 1.2.2.

Example

No

Related topics

No

##### 2.2.1.4 rt_device_read

Description

The function reads data from the device. When the parameter is the adc device handle, the function reads the sample value of the adc channel.

Syntax

`rt_size_t rt_device_read(rt_device_t dev, rt_off_t pos, void *buffer, rt_size_t size);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| dev      | Device handle. Use the get adc device handle here                        | Input      |
| pos      | The offset of the read. Here corresponds to the channel number                                 | Input      |
| buffer   | Data buffer used to store read data. A 32-bit unsigned number should be used here | Output      |
| size     | The size of the buffer. Here it should be 4 bytes                              | Input      |

Return value

| Return value    | Description                                                                                               |
|-----------|----------------------------------------------------------------------------------------------------|
| rt_size_t | Success returns the actual read size, in bytes if character device, in blocks if block device |
| buffer    | The user saves the data buffer for reading data. Here is the sample value of the adc channel                                            |
| 0         | Returns 0 on failure                                                                                       |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

#### 2.2.2 WDT

The WDT module can use the posix interface in user mode:

- [open](#2221-open)
- [ioctl](#2222-ioctl)

##### 2.2.2.1 open

Description

Open the device node from the user state.

Syntax

`int open(const char *file, int flags, ...);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| file      | Device node path                     | Input      |
| flags     | Model `O_RDONLY` `O_WRONLY` `O_RDWR` etc. | Input      |

Return value

| Return value    | Description                                                                                               |
|-----------|------------------------------|
| Greater than 0 | Returns the open device node descriptor if successful |
| Less than 0 | Failure                       |

Chip-specific differences

No

Requirements

- Header files: `fcntl.h`

Notes

No

Example

No

Related topics

No

##### 2.2.2.2 ioctl

Description

Call different functions of the drive by passing different parameters.

Syntax

`int ioctl(int fildes, int cmd, ...);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| fildes  | Device Descriptor | Input      |
| cmd     | Order      | Input      |

Return value

| Return value | Description |
|-----|-----|
| 0   | Success |
| Nonzero | Failure |

Chip-specific differences

No

Requirements

- Header files: `sys/ioctl.h`

Notes

No

Example

No

Related topics

No

#### 2.2.3 OTP

The OTP module provides the following APIs in user mode:

- [rt_device_find](#2231-rt_device_find)
- [rt_device_open](#2232-rt_device_open)
- [rt_device_read](#2233-rt_device_read)
- [rt_device_write](#2234-rt_device_write)
- [rt_device_close](#2235-rt_device_close)

##### 2.2.3.1 rt_device_find

Description

Find Device. This function locates a device by the specified name. The application obtains the device handle based on the device name, and can then operate the device.

Syntax

`rt_device_t rt_device_find(const char *name);`

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| name     | The name of the device.  | Input      |

Return value

| Return value      | Description             |
|-------------|------------------|
| rt_device_t | Return to the device handle successfully |
| RT_NULL     | RT_NULL = 1 |

Chip-specific differences

None.

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.3.2 rt_device_open

Description

Open device. The device handle allows the application to open and close a device, detecting whether the device is initialized when it is opened, and calling the initialization interface initialization device by default if it is not initialized.

Syntax

`rt_err_t rt_device_open(rt_device_t dev, rt_uint16_t oflag);`

Parameters

| Parameter name | Description                                           | Input/output |
|----------|------------------------------------------------|-----------|
| dev      | Equipment handle                                       | Input      |
| oflag    | On mode marking bits of the device, support `RT_DEVICE_FLAG_RDWR` | Input      |

Return value

| Return value    | Description            |
|-----------|-----------------|
| RT_EOK    | Returns successfully RT_EOK |
| Error code | Error code 404  |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.3.3 rt_device_read

Description

Read data from the OTP device, readable range: offset 0x0~0xbfc, size 0xc00.

Syntax

`rt_size_t rt_device_read(rt_device_t dev, rt_off_t pos, void *buffer, rt_size_t size);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| dev      | Device handle. Here use the get otp device handle                        | Input      |
| pos      | The offset to read. Here is the offset of the address to be read                                 | Input      |
| buffer   | Data buffer used to store read data. A 32-bit unsigned number should be used here | Output      |
| size     | The size of the buffer area. Here corresponds to the size of the read data (in bytes)                              | Input      |

Return value

| Return value    | Description                                                                                               |
|-----------|----------------------------------------------------------------------------------------------------|
| rt_size_t | Success returns the actual read size in bytes                                                                 |
| 0         | Returns 0 on failure                                                                                       |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.3.4 rt_device_write

Description

Write data to the OTP device, writeable range: offset 0x0~0x1fc, size 0x200.

Syntax

`rt_size_t otp_device_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| dev      | Device handle. Here use the get otp device handle                        | Input      |
| pos      | The offset. Here is the offset of the data to be written                                 | Input      |
| buffer   | The data buffer area used to store read data. Place the data to be written | Output      |
| size     | The size of the buffer. Here corresponds to the size of the data written (in bytes)                              | Input      |

Return value

| Return value    | Description                                                                                               |
|-----------|----------------------------------------------------------------------------------------------------|
| rt_size_t | Success returns the actual size of the written data, in bytes                                                                 |
| 0         | Returns 0 on failure                                                                                       |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

##### 2.2.3.5 rt_device_close

Description

Turn off the device.

Syntax

`rt_err_t rt_device_close(rt_device_t dev);`

Parameters

| Parameter name | Description                                                           | Input/output |
|----------|----------------------------------------------------------------|-----------|
| dev      | Device handle. Here use the get otp device handle                        | Input      |

Return value

| Return value    | Description                                                                                               |
|-----------|----------------------------------------------------------------------------------------------------|
| rt_err_t | Shut down device if successful                                                                 |
| Error code         | Error code: 1000                                                                       |

Chip-specific differences

No

Requirements

- Header files: `rtdevice.h`、`rtthread.h`

Notes

No

Example

No

Related topics

No

#### 2.2.4 TS

The TS module provides the following APIs in user mode, which are consistent with the APIs provided by OTP. [OTP](#223-otp) Introduction to the User State API in .

- rt_device_find
- rt_device_open
- rt_device_read
- rt_device_close

## 3. Data types {#3-数据类型}

Data type used by the UART module: undefined private data type

Data type used by I2C module: undefined private data type

Data types used by the ADC module: Undefined private data types

Data types used by GPIO modules:

- [struct rt_device_gpio](#31-struct-rt_device_gpio)

Data types used by the ADC module: Undefined private data types

Data types used by the hard-lock module:

- [struct device_hardlock](#32-device_hardlock)

Data types used by the WDT module: Undefined private data types

Data types used by the OTP module: Undefined private data types

Data types used by the TS module: Undefined private data types

Data type used by PWM module: undefined private data type

Data types used by the RTC module:

- [struct kd_alarm_setup](#33-struct-kd_alarm_setup)

### 3.1 struct rt_device_gpio

Description

The collection of gpio pipes passed by the user and used to load return values when reading the pipe.

Definition

```text
struct rt_device_gpio
{
    rt_uint16_t pin; //Pipe footmark number
    rt_uint16_t value; //Level values used to load and read back when reading pipe foot level
};
```

Notes

No

Related data types and interfaces

No

### 3.2 device_hardlock

Description

Abstract of hardlock devices in the drive.

Definition

```text
struct device_hardlock
{
    volatile void *hw_base; // Module kernel base address
    char used[HARDLOCK_MAX]; //Whether a lock is used for the marking, the corresponding number will be given at the time of application1
};
```

Notes

No

Related data types and interfaces

No

### 3.3 struct kd_alarm_setup

Description

When configuring RTC interrupts, the interrupt type and timing are registered downwards in the driver.

Definition

```text
struct kd_alarm_setup
{
    rt_uint32_t flag;  /* alarm flag */
    struct tm tm;     /* when will the alarm wake up user */
};
```

Notes

No

Related data types and interfaces

No

## 4. Error code {#4-错误码}

| Error code | Macro definition | Description       |
|----------|--------|------------|
| RT_EOK   | 0      | Success       |
| RT_ERROR | 1      | An error occurred. |

## 5. Calculation formula {#5-计算公式}

### 5.1 ADC calculation formula {#51-adc-计算公式}

The adc hardware reference voltage is 1.8V, the 12-bit digital signal output is 10-bit, and the noise-interference effective bit is 10-bit. After obtaining the adc sampling voltage value through the API, the calculation formula for converting it to the actual voltage value is as follows:

For example, when msh gets the sample value of adc at 0x713, i.e. 1811, the actual voltage value is:

V&#92;~1.8V, floating range 5mv.

### 5.2 WDT time-out formula {#52-wdt超时时间计算公式}

```text
value = clock * timeout;   timeout：用户设置的超时时间，单位是：秒
log2(value) = ret + 16;
ret = log2(value) - 16;
```

ret is the timeout value that will eventually be configured to the wdt module.

The user does not have to worry about how timeouts are calculated, as the calculation is already implemented in the driver, and when the user calls ioctl or rt_device_control to configure timeouts, the driver will find a value that is closest to the user's time setting and configure it into the wdt module.
