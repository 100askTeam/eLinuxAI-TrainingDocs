---
sidebar_position: 1
---
# Run code at power-on

## 1. MicroPython launch mechanism {#1micropython-启动机制}

The MicroPython firmware will find and execute script files in the following order when the board is powered up:

1. **`boot.py`**(optional):
   - It is the system after powering up **First execution** The script.
   - It is usually used to perform some initialization settings, such as serial port rate, Wi-Fi configuration, system clock setting, etc.
   - If you're in `boot.py` Used in the **`while True:` Block code** It will lead to subsequent `main.py` **Not implemented**。
2. **`main.py`**(Recommended use):
   - is `boot.py` Scripts that run automatically after execution.
   - Used to write the actual business logic, such as image recognition, audio processing, sensor control and other functions.
   - **Most applications only need to save the master program as `main.py` That's it.**



## 2. Save the code as main.py {#2保存代码为mainpy}

> Please note: After using the IDE to save code, please close the IDE tool, if you open the IDE tool, the program will not start automatically!!!
>
> If you need to cancel the boot autostart, please delete the corresponding file in the sdcard directory. `main.py` Documents

### 2.1 Using IDE to save {#21-使用ide保存}

After code development in the CanMV K230 IDE, simply follow these steps:

1. Make sure the IDE has successfully connected to the development board.

2. Click on **Tools** → **Save open scipt to CanMV board(as main.py)** Save the current script as `main.py`。

![image-20250423153931183](../../../../../../docs/CanaanK230/part17/${images}/image-20250423153931183.png)

3. When the save script pops up, click `是` Wait for the save to complete.

![image-20250423154048197](../../../../../../docs/CanaanK230/part17/${images}/image-20250423154048197.png)

After saving, you can see main.py in the sdcard directory.

![image-20250423155124961](../../../../../../docs/CanaanK230/part17/${images}/image-20250423155124961.png)

4. Restart the development board (or power off and reboot), the development board will run automatically `main.py` In the code.



### 2.2 Manual saving {#22-手动保存}

when **CanMV K230 Development Board** When connected to a computer via USB, it is recognized as a **USB flash drive equipment** We can copy files directly to it as if it were a normal USB stick.

To make the development board **Run your program automatically after powering up** The following is the only operation that needs to be performed:

1. **Rename your Python script to `main.py`**。
    MicroPython will automatically find and execute the file when powered on.
2. **set `main.py` Copy to SD Card Root Directory of the Development Board**。
    Open the recognized USB flash drive (usually called `SDCARD` or similar), will be `main.py` Drag it into the directory.

![image-20250423155242790](../../../../../../docs/CanaanK230/part17/${images}/image-20250423155242790.png)