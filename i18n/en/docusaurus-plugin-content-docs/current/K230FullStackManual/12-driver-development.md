---
sidebar_position: 13
title: "Develop RT-Smart device drivers"
description: "K230 Embedded AI Full-Stack Development Handbook: Develop RT-Smart device drivers"
toc_max_heading_level: 3
---

# Develop RT-Smart device drivers

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

## Simple driver examples {#简单的驱动程序示例}

Before explaining the theory of the drive framework, this section introduces two drivers to give you a concept.

### Hello driver example {#hello驱动程序示例}

1.  **Add the driver drv&#92;_hello.c**

In the "k230&#92;_sdk/src/big/rt\_smart/kernel/rt-thread/components/drivers/miscCreate a new drv&#92;_hello.c file in the path:

```text
cd k230_sdk/src/big/rt_smart/kernel/rt-thread/components/drivers/misc
vim drv_hello.c
```

And add the following program to the drv&#92;_hello.c file:

```text
/*
 * Copyright (c) 2006-2018, RT-Thread Development Team
 *
 * SPDX-License-Identifier: Apache-2.0
 *
 * Change Logs:
* Date           Author       Notes
* 2018-12-05     zylx         first version
* 2018-12-12     greedyhao    Porting for stm32f7xx
* 2019-02-01     yuneizhilin   fix the stm32_adc_init function initialization issue
 * 2024-12-02     100askteam   add rt_size_t hello_read
*/
#include<board.h>
#include<rtthread.h>
#include<rtdevice.h>
#include<string.h>
//#define DRV_DEBUG
#define LOG_TAG             "drv.hello"
//#include <drv_log.h>
static struct rt_device hello_drv;
static rt_size_t hello_read(rt_device_t dev, rt_off_t pos, void *buffer, rt_size_t size)
{
// Simple return of a fixed string to the buffer
const char *response = "Hello from read!\n\r";
rt_size_t len = strlen(response);
 
// Make sure you don't exceed the buffer size
if (size < len)
{
    len = size;
}
 
// Copy string to buffer
memcpy(buffer, response, len);
 
return len;
}
static rt_size_t hello_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size)
{
const int *tmp = buffer;
if (tmp[0] == 1)
    rt_kprintf("Hello, sam\n\r");
else if (tmp[0] == 0)
    rt_kprintf("Bye, sam\n\r");
else
    rt_kprintf("Invalid\n\r");
return size;
}
#ifdef RT_USING_DEVICE_OPS
const static struct rt_device_ops hello_ops =
{
RT_NULL,
RT_NULL,
RT_NULL,
hello_read,
hello_write,
RT_NULL,
};
#endif
static int hello_drv_init(void)
{
int ret;
/* Assign a rt_device */
/* Setting */    
hello_drv.type = RT_Device_Class_Miscellaneous;
hello_drv.rx_indicate = RT_NULL;
hello_drv.tx_complete = RT_NULL;
#ifdef RT_USING_DEVICE_OPS
hello_drv.ops          = &hello_ops;
#else
hello_drv.init     = RT_NULL;
hello_drv.open     = RT_NULL;
hello_drv.close    = RT_NULL;
hello_drv.read     = hello_read;
hello_drv.write    = hello_write;
hello_drv.control  = RT_NULL;
#endif
/* Registration */
ret = rt_device_register(&hello_drv, "hello", RT_DEVICE_FLAG_RDWR);
rt_kprintf("rt_device_register hello, ret = %d\n", ret);
return ret;
}
INIT_BOARD_EXPORT(hello_drv_init);
```

After adding the driver, we will add the drv&#92;_hello.c driver in the misc directory under “SConscript”:

```text
src = src + ['drv_hello.c']
```

Then we can compile, package image, and flash them onto our board.

1.  **Compile packages, flash image**

Return to the path "k230&#92;_sdk" and execute the following command:

```text
make CONF=k230_canmv_dongshanpi_defconfig
```

The above command will compile the dshanpi-canmv development board configuration, and will compile the firmware that generates the corresponding configuration.

Enter'k230' &#60;unk&#62;_sdk/output/k230\_canmv\_dongshanpi\_defconfig/imagesWe will see a new window in the next step. **sysimage-sdcard.img** image of the Universe

![K230 Embedded AI Full Stack Development Guide - 122](../../../../../docs/K230FullStackManual/images/image-122.png)

Copy this image to windows and flash it to an SD card using the image flash software, see &#42;&#42; &quot; 3.2.4SDK flash section &quot; &#42;&#42; for the SD card image flash method;

After flashing, insert the SD card into the development board, turn the dial switch to off, off, SD card starts, and after starting we enter rt-smart big core, check if there is the hello driver we want, as shown in the following figure:

Use "ls /dev" to see:

![K230 Embedded AI Full Stack Development Guide - 123](../../../../../docs/K230FullStackManual/images/image-123.png)

We have successfully added the "hello" driver, and can now add the application.

1.  **Add the drv&#92;_hello&#92;_test.c application**

To k230&#92;_sdk/src/big/rt-smart/userappsCreate a folder named drv&#92;_hello&#92;_test under the directory:

```text
cd k230_sdk/src/big/rt-smart/userapps
mkdir drv_hello_test
cd drv_hello_test
```

And create the following three documents:

1.  **drv\_hello\_test.c：**

```text
#include <rtthread.h>
#include <rtdevice.h>
/* APP function definition */
int main(void)
{
rt_device_t dev;
char write_data = 1;  
char read_data[20] = {0};  
 rt_size_t length;
    
/* Find equipment */
dev = rt_device_find("hello");
if (dev == RT_NULL)
{
rt_kprintf("find device failed!\n");
return -1;
}
    
/* Open the device */
if (rt_device_open(dev, RT_DEVICE_FLAG_RDWR) != RT_EOK)
{
rt_kprintf("open device failed!\n");
return -1;
}
    
/* Write data to device */
if (rt_device_write(dev, 0, &write_data, sizeof(write_data)) != sizeof(write_data))
{	
rt_kprintf("write to device failed!\n");
rt_device_close(dev);
return -1;
}
    
/* Read data from devices */
length = rt_device_read(dev, 0, read_data, sizeof(read_data) - 1);
if (length == 0)
{
rt_kprintf("read from device failed!\n");
rt_device_close(dev);
return -1;
}
    
/* Output read data */
read_data[length] = '\0';
rt_kprintf("Read from device: %s\n", read_data);
    
/* Shut down the device */
rt_device_close(dev);
    
 	return 0;
}
MSH_CMD_EXPORT(main, sample for hello device);
```

1.  **SConscript:**

```text
# RT-Thread building script for component
from building import *
cwd = GetCurrentDir()
src = Glob('*.c')
CPPPATH = [cwd]
CPPDEFINES = [
'HAVE_CCONFIG_H',
]
group = DefineGroup('drv_hello_test', src, depend=[''], CPPPATH=CPPPATH, CPPDEFINES=CPPDEFINES)
Return('group')
```

1.  **SConstruct:**

```text
import os
import sys
# add building.py path
sys.path = sys.path + [os.path.join('..','..','tools')]
from building import *
BuildApplication('drv_hello_test', 'SConscript', usr_root = '../')
```

Then back to k230 &#92;_sdk/src/big/rt-smart/directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Enter the k230&#92;_sdk/src/big/rt-smart/userappsContents, compilation procedure:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=drv_hello_test
scons: Entering directory `/home/canaan/k230_sdk/src/big/rt-smart/userapps/drv_hello_test'
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build/drv_hello_test
CC build/drv_hello_test/drv_hello_test.o
LINK drv_hello_test.elf
/home/canaan/k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/../lib/gcc/riscv64-unknown-linux-musl/12.0.1/../../../../riscv64-unknown-linux-musl/bin/ld: warning: hello.elf has a LOAD segment with RWX permissions
scons: done building targets.
```

The compiled program is in the drv&#92;_hello&#92;_test folder:

![K230 Embedded AI Full Stack Development Guide - 124](../../../../../docs/K230FullStackManual/images/image-124.png)

We can see an executable named “drv&#92;_hello&#92;_test.elf”;

The drv&#92;_hello&#92;_test.elf file is then pushed to the sharefs directory of the little core linux using ADBpush, and then the program appears under the sharefs of the big core rt-smart:

```text
sudo abd push drv_hello_test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 125](../../../../../docs/K230FullStackManual/images/image-125.png)

Then we go to the mini-nuclear, to the nuclei, to the big core. rt-smart See if there are drv&#60;unk&#62;s under the Sharefs directory _hello &#92; _test.elf ：

little core:

![K230 Embedded AI Full Stack Development Guide - 126](../../../../../docs/K230FullStackManual/images/image-126.png)

big core:

![K230 Embedded AI Full Stack Development Guide - 127](../../../../../docs/K230FullStackManual/images/image-127.png)

We can then run drv&#92;_hello&#92;_test.elf directly in the big core:

![K230 Embedded AI Full Stack Development Guide - 128](../../../../../docs/K230FullStackManual/images/image-128.png)

Note: When using ADB, you must install ADB in advance, see &#42;&#42; "3.4 Development Board File Transfer" &#42;&#42; section for details!

### LED Driver Example {#led驱动程序示例}

1.  **Add the driver drv&#92;_hello.c**

In the "k230&#92;_sdk/src/big/rt\_smart/kernel/rt-thread/components/drivers/miscCreate a new drv&#92;_led.c file in the path:

```text
cd k230_sdk/src/big/rt_smart/kernel/rt-thread/components/drivers/misc
vi drv_led.c
```

And add the following program to the drv&#92;_led.c file:

```text
#include <board.h>
#include <rtthread.h>
#include <rtdevice.h>
#include "ioremap.h"
#include "drv_gpio.h"
#include "drv_hardlock.h"
static struct rt_device led_drv;
static int hardlock;
static volatile uint32_t *g_gpio0_base_reg;
static rt_size_t led_read(rt_device_t dev, rt_off_t pos, void *buffer, rt_size_t size);
static rt_size_t led_read(rt_device_t dev, rt_off_t pos, void *buffer, rt_size_t size)
{
int *p = buffer;
int val = *(g_gpio0_base_reg+0) & (1<<20);
if (val)
val = 1;
else
val = 0;
p[0] = val;
return 4;
}
static rt_size_t led_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size);
static rt_size_t led_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size)
{
// Control switch of LEDs according to written data
const char *cmd = (const char *)buffer;
if (strncmp(cmd, "on", 2) == 0)
{
	//while(0 != kd_hardlock_lock(hardlock));
	*(g_gpio0_base_reg+0) &= ~(1<<6);  
	//kd_hardlock_unlock(hardlock);
 }
else if (strncmp(cmd, "off", 3) == 0)
{
	//while(0 != kd_hardlock_lock(hardlock));
	*(g_gpio0_base_reg+0) |= (1<<6);
	//kd_hardlock_unlock(hardlock);
}
else
{
    rt_kprintf("Invalid command\n");
    return 0;
}
return size;
}
// LED drive operating structure
const static struct rt_device_ops led_ops =
{
RT_NULL,
RT_NULL,
RT_NULL,
RT_NULL,
led_write,
RT_NULL,
};
// LED driver initialization function
static int led_drv_init(void)
{
int ret;
	
g_gpio0_base_reg = rt_ioremap(0x9140B000, 0x1000);
if (!g_gpio0_base_reg)
{
     rt_kprintf("Failed to map GPIO registers\n");
     return -RT_ERROR;
}
/* Configured for GPIO, output */
//while(0 != kd_hardlock_lock(hardlock));
*(g_gpio0_base_reg+1) |= (1<<6);  
//kd_hardlock_unlock(hardlock);
	
/* Initialized LED device structure */
led_drv.type = RT_Device_Class_Miscellaneous;
led_drv.rx_indicate = RT_NULL;
led_drv.tx_complete = RT_NULL;
led_drv.ops = &led_ops;
/* Register LED devices */
ret = rt_device_register(&led_drv, "led", RT_DEVICE_FLAG_RDWR);
rt_kprintf("rt_device_register led, ret = %d\n", ret);
 return ret;
}
INIT_BOARD_EXPORT(led_drv_init);
```

After adding the driver, we will add the drv&#92;_hello.c driver in the misc directory under “SConscript”:

```text
src = src + ['drv_led.c']
```

Then we can package the image and flash it onto our board.

1.  **Compile packages, flash image**

Return to the path "k230&#92;_sdk" and execute the following command:

```text
make CONF=k230_canmv_dongshanpi_defconfig
```

The above command will compile the dshanpi-canmv development board configuration, and will compile the firmware that generates the corresponding configuration.

Enter'k230' &#60;unk&#62;_sdk/output/k230\_canmv\_dongshanpi\_defconfig/imagesWe will see a new window in the next step. **sysimage-sdcard.img** image of the Universe

![K230 Embedded AI Full Stack Development Guide - 129](../../../../../docs/K230FullStackManual/images/image-129.png)

Copy this image to windows and flash it to an SD card using the image flash software, see &#42;&#42; &quot; 3.2.4SDK flash section &quot; &#42;&#42; for the SD card image flash method;

After flashing, insert the SD card into the development board, turn the dial switch to off, off, SD card starts, and after starting we enter rt-smart big core, check if there is the hello driver we want, as shown in the following figure:

Use "ls /dev" to see:

![K230 Embedded AI Full Stack Development Guide - 130](../../../../../docs/K230FullStackManual/images/image-130.png)

We have successfully added the led driver, and now we can add the application.

1.  **Add the drv&#92;_hello&#92;_test.c application**

To k230&#92;_sdk/src/big/rt-smart/userappsCreate a folder named drv&#92;_hello&#92;_test under the directory:

```text
cd k230_sdk/src/big/rt-smart/userapps
mkdir drv_led_test
cd drv_led_test
```

And create the following three documents:

1.  **drv\_led\_test.c：**

```text
#include <rtthread.h>
#include <rtdevice.h>
#include <string.h>
// LED control function
static void led_control(const char *cmd)
{
struct rt_device *led_dev;
/* Find LED Equipment */
led_dev = rt_device_find("led");
if (led_dev == RT_NULL)
{
    rt_kprintf("find led device failed!\n");
    return;
}
/* Turn on LED devices */
if (rt_device_open(led_dev, RT_DEVICE_FLAG_RDWR) != RT_EOK)
{
    rt_kprintf("open led device failed!\n");
    return;
}
/* Write commands to LED devices */
if (strcmp(cmd, "on") == 0)
{
    rt_device_write(led_dev, 0, "on", 2);
}
else if (strcmp(cmd, "off") == 0)
{
    rt_device_write(led_dev, 0, "off", 3);
}
else
{
    rt_kprintf("Invalid command: %s", cmd);
}
/* Turn off LED devices */
rt_device_close(led_dev);
}
// Main function
int main(int argc, char **argv)
{
if (argc != 2)
{
    rt_kprintf("Usage: %s <on/off>\n", argv[0]);
    return -1;
}
led_control(argv[1]);
return 0;
}
```

1.  **SConscript:**

```text
# RT-Thread building script for component
from building import *
cwd = GetCurrentDir()
src = Glob('*.c')
CPPPATH = [cwd]
CPPDEFINES = [
'HAVE_CCONFIG_H',
]
group = DefineGroup('drv_hello_test', src, depend=[''], CPPPATH=CPPPATH, CPPDEFINES=CPPDEFINES)
Return('group')
```

1.  **SConstruct:**

```text
import os
import sys
# add building.py path
sys.path = sys.path + [os.path.join('..','..','tools')]
from building import *
BuildApplication('drv_led_test', 'SConscript', usr_root = '../')
```

Then back to k230 &#92;_sdk/src/big/rt-smart/directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Enter the k230&#92;_sdk/src/big/rt-smart/userappsContents, compilation procedure:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=drv_led_test
scons: Entering directory `/home/ubuntu/k230_sdk/src/big/rt-smart/userapps/drv_led_test'
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build/drv_led_test
CC build/drv_led_test/drv_led_test.o
LINK drv_led_test.elf
/home/ubuntu/k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/../lib/gcc/riscv64-unknown-linux-musl/12.0.1/../../../../riscv64-unknown-linux-musl/bin/ld: warning: drv_led_test.elf has a LOAD segment with RWX permissions
scons: done building targets.
```

The compiled program is in the drv&#92;_led&#92;_test folder:

![K230 Embedded AI Full Stack Development Guide - 131](../../../../../docs/K230FullStackManual/images/image-131.png)

We can see an executable named “drv&#92;_hello&#92;_test.elf”;

The drv&#92;_hello&#92;_test.elf file is then pushed to the sharefs directory of the little core linux using ADBpush, and then the program appears under the sharefs of the big core rt-smart:

```text
sudo abd push drv_hello_test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 132](../../../../../docs/K230FullStackManual/images/image-132.png)

We have to change the GPIO6 to JTAG functionality, so we will change the GPIO6 to the default configuration in the iomux of "k230&#92;_canmv&#92;_dongshanpi.dts". **GPIO functionality;**

```text
cd k230_sdk/src/little/uboot/arch/riscv/dts
vi k230_canmv_dongshanpi.dts
(IO6 ) ( 0<<SEL | 0<<SL | BANK_VOLTAGE_IO2_IO13 <<MSC | 1<<IE | 1<<OE | 0<<PU | 0<<PD | 4<<DS | 1<<ST )
```

![K230 Embedded AI Full Stack Development Guide - 133](../../../../../docs/K230FullStackManual/images/image-133.png)

Afterwards, the re-reference "2. compile packages, flash image", recompile, flash image.

The burn completes the start-up development board and goes to the small nucleus linux and the large rt-smart under the Sharefs directory to see if there is a drv&#92;_hello&#92;_test.elf, respectively:

little core:

![K230 Embedded AI Full Stack Development Guide - 134](../../../../../docs/K230FullStackManual/images/image-134.png)

big core:

![K230 Embedded AI Full Stack Development Guide - 135](../../../../../docs/K230FullStackManual/images/image-135.png)

We can then run drv&#92;_hello&#92;_test.elf directly in the big core. on/offControl the light of the led lamp:

![K230 Embedded AI Full Stack Development Guide - 136](../../../../../docs/K230FullStackManual/images/image-136.png)

Note: When using ADB, you must install ADB in advance, see &#42;&#42; "3.4 Development Board File Transfer" &#42;&#42; section for details!

## I/ODevice drive {#io设备驱动}

### I/OEquipment Models and Classification {#io设备模型与分类}

RT-Thread introduces the driver framework layer, which achieves the unification of all kinds of UART drivers, all kinds of I2C controller drivers, all kinds of SPI controller drivers, etc.I/OThe equipment model is shown in the following diagram:

![K230 Embedded AI Full Stack Development Guide - 137](../../../../../docs/K230FullStackManual/images/image-137.png)

For example, the hello driver in the above section, the call to "rt&#92;_device&#92;_register" in the frame layer of the driver hello&#92;_frame&#92;_drv.c is in "I/OThe device management layer "realized."I/ODevice Management plays the role of an uplift: the following specific driver calls "rt&#92;_device &#92;_register" to register the driver into a chain table. The upper application uses "rt&#92;_device&#92;_find" to find the driver in this chain table and then calls "rt&#92;_device&#92;_open/read/writeThe driver is used for functions such as ".

The device driver framework layer, similar to hello&#92;_frame&#92;_drv.c, provides xxx&#92;_register functions, such as "register&#92;_hello&#92;_dev", "rt&#92;_hw&#92;_serial&#92;_register", "rt&#92;_spi&#92;_bus&#92;_register", which set up the rt&#92;_device structure, provide it with pre-written interface functions, and then call the "rt&#92;_device&#92;_register" register driver.

Who calls the "xxx&#92;_register" function in the device driver framework layer? The device driver layer below, for example hello&#92;_sam.c. Code in the device driver layer implements specific device operations, and then calls the "xxx&#92;_register" function provided by the device driver framework layer to register the driver.

The core of the RT-Thread driver is the rt&#92;_devcie structure. Even using various "Device Driver Framework Layers", it eventually builds and registers a rt&#92;_device structure.

```text
struct rt_device
{
    struct rt_object          parent;                   /**< inherit from rt_object */
    enum rt_device_class_type type;                     /**< device type */
```

Its values are as follows, representing the various types of drivers:

```text
enum rt_device_class_type
{
    RT_Device_Class_Char = 0,                           /**< character device */
    RT_Device_Class_Block,                              /**< block device */
    RT_Device_Class_NetIf,                              /**< net interface */
    RT_Device_Class_MTD,                                /**< memory device */
    RT_Device_Class_CAN,                                /**< CAN device */
    RT_Device_Class_RTC,                                /**< RTC device */
    RT_Device_Class_Sound,                              /**< Sound device */
    RT_Device_Class_Graphic,                            /**< Graphic device */
    RT_Device_Class_I2CBUS,                             /**< I2C bus device */
    RT_Device_Class_USBDevice,                          /**< USB slave device */
    RT_Device_Class_USBHost,                            /**< USB host bus */
    RT_Device_Class_SPIBUS,                             /**< SPI bus device */
    RT_Device_Class_SPIDevice,                          /**< SPI device */
    RT_Device_Class_SDIO,                               /**< SDIO bus device */
    RT_Device_Class_PM,                                 /**< PM pseudo device */
    RT_Device_Class_Pipe,                               /**< Pipe device */
    RT_Device_Class_Portal,                             /**< Portal device */
    RT_Device_Class_Timer,                              /**< Timer device */
    RT_Device_Class_Miscellaneous,                      /**< Miscellaneous device */
    RT_Device_Class_Sensor,                             /**< Sensor device */
    RT_Device_Class_Touch,                              /**< Touch device */
    RT_Device_Class_PHY,                                /**< PHY device */
    RT_Device_Class_Unknown                             /**< unknown device */
};
```

### I/ODevice Management Interface {#io设备管理接口}

**1\.** [**Interface used by the driver**](https://www.rt-thread.org/document/site/#/rt-thread-version/rt-thread-standard/programming-manual/thread/thread?id=%e5%90%af%e5%8a%a8%e7%ba%bf%e7%a8%8b)

The driver uses "rt&#92;_device&#92;_create/rtThe rt_device_destroy command is used to destroy the rt_device structure._register/rt&#92;&#92;_device &#92;_unregister” for registration, inverse registrationrt&#92;_device. The interfaces for these functions are defined as:

```text
rt_device_t rt_device_create(int type, int attach_size);
void rt_device_destroy(rt_device_t dev);
rt_err_t rt_device_register(rt_device_t dev,
                        const char *name,
                        rt_uint16_t flags);
rt_err_t rt_device_unregister(rt_device_t dev);
```

The rt&#92;_device&#92;_create function is used to assign a rt&#92;_device structure, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| type | Device type, valued as the value of enum rt_device_class_type |
| attach_size | Additional space to be allocated = size of rt_device structure + attach_size |
| Return value | Description |
| rt_device_t | The thread was successfully created, returning a pointer to rt_device |
| RT_NULL | Failed to allocate rt_device |

The rt&#92;_device&#92;_destroy function is used to destroy the rt&#92;_device structure, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | The rt_devcie_t type, i.e. the rt_device pointer, indicates the rt_device to be destroyed |
| Return value | No |

The rt&#92;_device&#92;_register function is used to register a rt&#92;_device structure, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | The rt_devcie_t type, i.e. the rt_device pointer, indicates the rt_device to be registered |
| name | The name of the device, which will be used to find the device later |
| flags | Indicates the characteristics of the equipment, preferable values are given below |
| Return value | Description |
| RT_EOK | Success |
| Other values | Failure |

The flags can take the following values:

```text
/**
 * device flags defitions
 */
#define RT_DEVICE_FLAG_DEACTIVATE       0x000           /**< device is not not initialized */
#define RT_DEVICE_FLAG_RDONLY           0x001           /**< read only */
#define RT_DEVICE_FLAG_WRONLY           0x002           /**< write only */
#define RT_DEVICE_FLAG_RDWR             0x003           /**< read and write */
#define RT_DEVICE_FLAG_REMOVABLE        0x004           /**< removable device */
#define RT_DEVICE_FLAG_STANDALONE       0x008           /**< standalone device */
#define RT_DEVICE_FLAG_ACTIVATED        0x010           /**< device is activated */
#define RT_DEVICE_FLAG_SUSPENDED        0x020           /**< device is suspended */
#define RT_DEVICE_FLAG_STREAM           0x040           /**< stream mode */
#define RT_DEVICE_FLAG_INT_RX           0x100           /**< INT mode on Rx */
#define RT_DEVICE_FLAG_DMA_RX           0x200           /**< DMA mode on Rx */
#define RT_DEVICE_FLAG_INT_TX           0x400           /**< INT mode on Tx */
#define RT_DEVICE_FLAG_DMA_TX           0x800           /**< DMA mode on Tx */
```

The rt&#92;_device&#92;_unregister function is used to unregister a rt&#92;_device structure, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | The rt_devcie_t type, i.e. the rt_device pointer, indicates the rt_device to be registered |
| Return value | Description |
| RT_EOK | Success (certain success) |

**2\.** [**Interface used by the application**](https://www.rt-thread.org/document/site/#/rt-thread-version/rt-thread-standard/programming-manual/thread/thread?id=%e5%90%af%e5%8a%a8%e7%ba%bf%e7%a8%8b)

The application first uses "rt&#92;_device&#92;_find" to find the driver, then opens the device with "rt&#92;_device&#92;_open" (the first time the device is opened, the internal rt&#92;_device&#92;_init function is called to initialize the device, so the application does not need to call the rt&#92;_device&#92;_init function itself); then, it can call "rt&#92;_devcice&#92;"_control/rt\_device\_read/rtThe device is then called "&#92;_device&#92;_write" to control, read, and write to the device; finally, when the device is no longer in use, it can be closed by calling "rt&#92;_device&#92;_close".

The prototype of these functions is as follows:

```text
rt_device_t rt_device_find(const char *name);
rt_err_t rt_device_open(rt_device_t dev, rt_uint16_t oflag);
rt_err_t rt_device_close(rt_device_t dev);
rt_err_t rt_device_init(rt_device_t dev);
rt_err_t rt_device_control(rt_device_t dev, int cmd, void *arg);
rt_size_t rt_device_read(rt_device_t dev,
                     rt_off_t    pos,
                     void       *buffer,
                     rt_size_t   size);
rt_size_t rt_device_write(rt_device_t dev,
                      rt_off_t    pos,
                      const void *buffer,
                      rt_size_t   size);
```

The rt&#92;_device&#92;_find function is used to find the rt&#92;_device structure, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| name | Name of the device, find the device by name |
| Return value | Description |
| rt_device_t | Successful, returns pointer to rt_device |
| RT_NULL | Failure |

The rt&#92;_device&#92;_open function is used to open the device, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Device to open |
| oflag | Open the flag of the device |
| Return value | Description |
| RT_EOK | Success |
| Other negative values | Failure |

The rt&#92;_device&#92;_init function is used to initialize devices, it is called by rt&#92;_device&#92;_open, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Device to initialize |
| Return value | Description |
| RT_EOK | Success |
| Other negative values | Failure |

The rt&#92;_device&#92;_control function is used to control devices, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Devices to control |
| cmd | This is a macro, a number, used to indicate "control what", its value is determined by the driver. |
| arg | This is an input or output parameter, determined by cmd |
| Return value | Description |
| RT_EOK | Success |
| Other negative values | Failure |

The rt&#92;_device&#92;_read function is used to read devices, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Device to read |
| pos | Offset address |
| size | Number of bytes to read |
| Output parameters | Description |
| buffer | Buffer area, used to store read data |
| Return value | Description |
|  | Number of data read (bytes) |

The rt&#92;_device&#92;_write function is used to write to devices, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Device to read |
| pos | Offset address |
| buffer | Buffer area, used to store data to be written to the device |
| size | The number of bytes of data to write |
| Return value | Description |
|  | Number of data actually written to the device (unit: bytes) |

The rt&#92;_device&#92;_close function is used to close the device, its parameters and return values are shown in the following table:

| Input parameters | Description |
| --- | --- |
| dev | Device to shut down |
| Return value | Description |
| RT_EOK | Success |
| Other negative values | Failure |

### Drive writing processes and specifications {#驱动编写流程与规范}

There are two approaches to developing drivers:

rt&#92;_device : rt_device.cfg

② Use the device drive framework layer.

**1\.** [**Direct build, register rt&#92;_device**](https://www.rt-thread.org/document/site/#/rt-thread-version/rt-thread-standard/programming-manual/thread/thread?id=%e5%90%af%e5%8a%a8%e7%ba%bf%e7%a8%8b)

The process is as follows: allocate, set, register rt&#92;_device structure. When allocating rt&#92;_device structure, you can define a global variable or use the rt&#92;_device&#92;_create function to allocate. When setting up rt&#92;_device structure, set its name as neededinit/open/control/read/write/closeMembers, no need to set all. Finally, register using rt&#92;_device&#92;_register, the name provided must be unique.

**2&#92;. Use device drive framework layer**

You need to assign, set, register specific structures according to specific device-driven frames. For example, with UART driving, you need to assign a rt&#92;_serial &#92;_device structure, setting it with configuration information, operating functions (rt&#92;_uart &#92;_ops structure), and finally register with the t&#92;_hw &#92;_serial &#92;_register function.

The example code is as follows:

![K230 Embedded AI Full Stack Development Guide - 138](../../../../../docs/K230FullStackManual/images/image-138.png)

**3&#92;. Driver programming specifications**

The drivers are for application developers, avoiding exposure to complex hardware operation details and trying to make it easy for people without hardware knowledge to know how to use the drivers.

Drivers must shield the differences between different hardware, and when writing a new driver, consider scalability, and try to support the same type of hardware, different models.

## Driver layering {#驱动程序分层}

The purpose of using drivers is to provide a uniform interface to the upper-level applications, for example, all using "rt&#92;_deivce&#92;"_init/rt\_device\_open/rt\_device\_read/rt&#92; _device &#92; _write, and so on, to access hardware, as follows:

![K230 Embedded AI Full Stack Development Guide - 139](../../../../../docs/K230FullStackManual/images/image-139.png)

How do you implement the driver? Build a rt&#92;_device structure, fill in the init, open, close, etc. members, and register it. For example, the drv&#92;_hello.c driver, its code is as follows:

```text
25 static rt_size_t hello_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size)
26 {
27     if (buffer[0] == 1)
28         rt_kprintf("Hello, sam\n\r");
29     else if (buffer[0] == 0)
30         rt_kprintf("Bye, sam\n\r");
31     else
32         rt_kprintf("Invalid\n\r");
33     return size;
34 }
/* Omission */
48 static int hello_drv_init(void)
49 {
50     int ret;
51
52     /* Assign a rt_device */
53     /* Setting */
54     hello_drv.type = RT_Device_Class_Miscellaneous;
55     hello_drv.rx_indicate = RT_NULL;
56     hello_drv.tx_complete = RT_NULL;
57
58 #ifdef RT_USING_DEVICE_OPS
59     hello_drv.ops          = &hello_ops;
60 #else
61     hello_drv.init     = RT_NULL;
62     hello_drv.open     = RT_NULL;
63     hello_drv.close    = RT_NULL;
64     hello_drv.read     = RT_NULL;
65     hello_drv.write    = hello_write;
66     hello_drv.control  = RT_NULL;
67 #endif
68
69     /* Registration */
70     ret = rt_device_register(&hello_drv, "hello", RT_DEVICE_FLAG_RDWR);
71     rt_kprintf("rt_device_register hello, ret = %d\n", ret);
72
73
74     return ret;
75 }
76 INIT_BOARD_EXPORT(hello_drv_init);
77
```

Lines 25-34 implement a hello&#92;_write function.

Line 65 sets the rt&#92;_device structure, with its write member set to hello&#92;_write.

Line 70 registers the rt&#92;_device structure.

After that, the application can use the driver as follows:

```text
char buf[1];
rt_device_t hello_dev;
hello_dev = rt_device_find("hello");
rt_device_open(hello_dev, RT_DEVICE_OFLAG_RDWR);
buf[0] = 1;
rt_device_write(hello_dev, 0, buf, 1);
```

Running the above code, the serial port prints "Hello, sam".

However, this is not enough: in addition to harmonizing interface functions, the parameter types of these interface functions are also to be harmonized. For example, if you want to implement another driver, such as the "hello2" driver, you want the application to call rt&#92;_device&#92;_write and the buf value must be either 1 or 0. How do you specify that the driver only accepts 1 or 0, and if it finds other values it reports an error? Of course, you can write documentation to bind driver developers: you must implement the drive according to the documentation. But maybe the driver developers didn't see this document at all. RT-Thread is done by introducing a device driver framework layer, such as the hello driver framework layer hello&#92;_frame&#92;_drv.c.

In the hello&#92;_frame&#92;_drv.h file, define a new structure as follows:

```text
24 struct hello_dev {
25      struct rt_device parent;
26      char *name;
27 };
28
29 int register_hello_dev(struct hello_dev *dev);
```

Line 24 defines a hello&#92;_dev type, the first entry of which must be struct rt&#92;_device (line 25), and the other content (line 26) is custom content.

Then, in hello&#92;_drame&#92;_drv.c, implement a register&#92;_hello&#92;_dev function, coded as follows:

```text
23 static rt_size_t hello_write(rt_device_t dev, rt_off_t pos, const void *buffer, rt_size_t size)
24 {
25     struct hello_dev *hello_dev = (struct hello_dev *)dev;
26     if (buffer[0] == 1)
27         rt_kprintf("Hello, %s\n\r", hello_dev->name);
28     else if (buffer[0] == 0)
29         rt_kprintf("Bye, %s\n\r", hello_dev->name);
30     else
31         rt_kprintf("Invalid\n\r");
32     return size;
33 }
/* Omission */
47 int register_hello_dev(struct hello_dev *dev)
48 {
49     int ret;
50
51     /* Setting */
52
53     dev->parent.type = RT_Device_Class_Miscellaneous;
54     dev->parent.rx_indicate = RT_NULL;
55     dev->parent.tx_complete = RT_NULL;
56
57 #ifdef RT_USING_DEVICE_OPS
58     dev->parent.ops        = &hello_ops;
59 #else
60     dev->parent.init       = RT_NULL;
61     dev->parent.open       = RT_NULL;
62     dev->parent.close      = RT_NULL;
63     dev->parent.read       = RT_NULL;
64     dev->parent.write      = hello_write;
65     dev->parent.control  = RT_NULL;
66 #endif
67
68     /* Registration */
69     ret = rt_device_register(&dev->parent, dev->name, RT_DEVICE_FLAG_RDWR);
70     rt_kprintf("rt_device_register %s, ret = %d\n", dev->name, ret);
71
72     return ret;
73 }
```

In the register&#92;_hello&#92;_dev function on line 47, the rt&#92;_device structure (lines 53–66) is initialized, using pre-implemented fixed functions, such as hello&#92;_write on line 64. This brings driver parameters together: when the application finally calls the drive's hello&#92;_write, hello&#92;_write ensures that the data in the buf must be either 1 or 0 to be correct.

Finally, who's calling hello? _drame &#92; _drv.c The register in the _hello &#92; _dev Function? Could be hello. _sam.c Or hello. _bill.c For example:

```text
17 #include "hello_frame_drv.h"
18
19 static struct hello_dev sam = {
20     .name = "sam",
21 };
22
23 static int hello_sam_init(void)
24 {
25     return register_hello_dev(&sam);
26 }
27 INIT_BOARD_EXPORT(hello_sam_init);
```

With the hello driver framework layer hello&#92;_frame&#92;_drv.c, writing specific drivers is simple: you only need to define a hello&#92;_dev structure (line 19) and register it (line 25).

When the application uses the hello&#92;_sam.c driver, the code is as follows (interface functions, parameters remain unchanged):

```text
char buf[1];
rt_device_t hello_dev;
hello_dev = rt_device_find("sam");
rt_device_open(hello_dev, RT_DEVICE_OFLAG_RDWR);
buf[0] = 1;
rt_device_write(hello_dev, 0, buf, 1);
```

From this example, you can see the framework for the hello drive (the device management source code is in rt-thread&#92;&#92;src&#92;&#92;device.c, which implements functions such as rt&#92;_device&#92;_register, used to manage the drive):

![K230 Embedded AI Full Stack Development Guide - 140](../../../../../docs/K230FullStackManual/images/image-140.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
