---
sidebar_position: 4

exclude_boards: [AIMaix,CanMV_V3]
---
# Flood fill

## 1. Objective {#1实验目的}

Learn the image of the flood filled area.

## 2. How it works {#2实验原理}

**Flood Fill** It is a region-growing algorithm in image processing that starts with a "seed pixel" and gradually expands to select adjacent pixels that are similar in color to it, thus forming a "color-consistent region." This is very similar to the effect you see when you click on an area with a "painter's bucket" in a drawing tool.

### 2.1 Fill targets {#21-填充目标}

From a seed point `(x, y)` Start:

- Determine whether the color of the dot and the color of the surrounding pixels are within the allowed range of “similarity”;
- If the similarity condition is met, the pixel is filled with the target color;
- and continues to check the neighbours of the pixel (up, down, left, right or 8 directions);
- Fill the entire area recursively or iteratively.

![image-20250422152718255](../../../../../../docs/CanaanK230/part10/${images}/image-20250422152718255.png)

### 2.2 Core principles {#22-核心原理}

**1. Initial conditions**

- Given an image `img`
- Given a starting seed point `(x, y)`
- Threshold for color similarity (e.g. `seed_threshold` and `floating_threshold`）

**2. Color similarity judgment**

Judging a pixel `P` Whether it should be filled is subject to the following two conditions:

- and **Seed point** Color differences &#60; `seed_threshold`
- and **Adjacent pixels in filled area** Color differences &#60; `floating_threshold`

Color differences are usually calculated using the Euclidian distance formula:

```
diff = sqrt((R1-R2)^2 + (G1-G2)^2 + (B1-B2)^2) / 255.0
```

**3. Regional expansion modalities**

Use **Recursive** or **Queue (wide priority)** Extending to the top and bottom (or 8 neighbourhoods):

```
   ↑
← (x, y) →
   ↓
```

As long as new pixels satisfy color similarity, the expansion continues outward.



## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```
import time, os, gc, sys
from media.sensor import *
from media.display import *
from media.media import *
```

Import system related modules:

- `time`: Used for timing (e.g. frame rate statistics).
- `os`: Contains an interface to control the IDE exit point.
- `gc`: Garbage collection module, manually freeing memory.
- `sys`: Interacts with the system, but is not used in this code yet.

Import three core modules of the CanMV platform:

- `sensor`: Image acquisition sensor interface.
- `display`: Image display interface.
- `media` Media Manager: Media manager, handles buffer allocation and release.

### Initializing sensor objects {#初始化传感器对象}

```
DETECT_WIDTH = 800
DETECT_HEIGHT = 480
sensor = None
```

Define image resolution constants (image capture and display images use the same size).

The sensor object is initialized `None` The Commission has also established a network of regional offices in order to follow up on the unified management of its resource release.

### Creating a sensor object {#创建传感器对象}

```
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
```

Create a sensor object, specify the width and height of the image. `/dev/video0` The device also tries to match the input source.

```
    sensor.reset()
```

Hardware-level sensor reset (soft reset) to ensure entry into known state.

```
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
```

Sets the size of the sensor image output (here corresponding to the display resolution).

```
    sensor.set_pixformat(Sensor.RGB565)
```

Set the image format to RGB565 (16 bits per pixel, more memory-saving than RGB888).

### Initializing Display Objects {#初始化显示屏对象}

```
    Display.init(Display.ST7701, to_ide=True)
```

Initialized MIPI display (ST7701 driver). `to_ide=True` Indicates that the image will also be synced to the IDE (for easy debugging).

### Initialized Media Management {#初始化媒体管理}

```
    MediaManager.init()
```

Manage image buffers with shared memory with internal memory.

### Start the camera {#启动摄像头}

```
    sensor.run()
```

Start the camera to capture images.

```
    fps = time.clock()
```

Create FPS (frame rate) statistics objects for calculating image processing speed.

### Capture a frame of image {#捕获一帧图像}

```
        img = sensor.snapshot()
```

Capture a frame of image from the camera (returns an image object).

```
        x = img.width() // 2
        y = img.height() // 2
```

Calculate the center point of an image `(x, y)` The 1990s were a period of great economic growth, but the 2000s saw a decline in the number of people living in the city.

### Flood fill {#进行泛洪填充}

```
        img.flood_fill(
            x, y,
            seed_threshold=0.05,
            floating_thresholds=0.05,
            color=(255, 0, 0),
            invert=False,
            clear_background=False
        )
```

Flood fill of the image centre area:

- `seed_threshold=0.05`: Threshold for determining whether seed points are similar to pixels (the smaller the stricter).
- `floating_thresholds=0.05`: Determines whether adjacent pixels belong to the same fill area.
- `color=(255, 0, 0)`: Fill color (red).
- `invert=False`: Normal fill; if True, fill areas of different colors.
- `clear_background=False`: Remain background pixels unchanged.

### Display to screen {#显示到屏幕}

```
        Display.show_image(img)
```

Displays the current frame image on the screen.

### Garbage recycling {#垃圾回收}

```
        gc.collect()
```

Implement garbage collection to avoid memory leaks or fragmentation in embedded devices.

### Exception capture {#异常捕获}

```
except KeyboardInterrupt as e:
    print("用户中断程序")
```

Capture when you press Ctrl+C to exit the program.

```
except BaseException as e:
    print(f"运行异常：{e}")
```

Capture all other exceptions and print error messages.

### Stop collection {#停止采集}

```
    if isinstance(sensor, Sensor):
        sensor.stop()
```

If the sensor object is present, the collection stops.

```
    Display.deinit()
```

### Release resources {#资源释放}

Shut down display devices and release resources.

```
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
```

Notifies the IDE that the program is complete and that the system can enter sleep.

```
    MediaManager.deinit()
```

Shut down the media buffer system and free up image memory.

## 4. Example code {#4示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import time, os, gc, sys

from media.sensor import *
from media.display import *
from media.media import *

# Set the resolution for camera and image processing
DETECT_WIDTH = 800
DETECT_HEIGHT = 480

sensor = None

try:
    # Create a Sensor object using the default configuration with a resolution of 800x480
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)

    # Reset sensor hardware (re-initialization)
    sensor.reset()

    # Turn on horizontal or vertical flip if needed (default annotation off)
    # sensor.set_hmirror(False)
    # sensor.set_vflip(False)

    # Set the resolution of the output image on channel 0
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)

    # Set image format to RGB565 (more memory and bandwidth saving than RGB888)
    sensor.set_pixformat(Sensor.RGB565)

    # Use LCD screen as image output (ST7701 is common MIPI screen controller)
    Display.init(Display.ST7701, to_ide=True)

    # Other display options (e.g. HDMI or virtual display) can also be selected, as noted in the example:
    # Using HDMI display, resolution 640x480 VGA:
    # Display.init(Display.LT9611, width=640, height=480, to_ide=True)
    # Using HDMI display, resolution 1920x1080 1080P:
    # Display.init(Display.LT9611, width=1920, height=1080, to_ide=True)
    # Using IDE Virtual Displays:
    # Display.init(Display.VIRT, width=DETECT_WIDTH, height=DETECT_HEIGHT, fps=100)

    # Initialized Media Buffer Manager (internally used for image transfer and pool management)
    MediaManager.init()

    # Start camera image capture
    sensor.run()

    # Create FPS Statistics Object
    fps = time.clock()

    while True:
        fps.tick()

        # Checking if the IDE is sending exit commands
        os.exitpoint()

        # Capture the current frame image
        img = sensor.snapshot()

        # Setting seed point coordinates for flooding fill (center image)
        x = img.width() // 2
        y = img.height() // 2

        # Fill the near-colored area around the seed point:
        # - seed_threshold: Controls the tolerance of the seed dot color to surrounding pixels (between 0 and 1, smaller the stricter)
        # - floating_thresholds: Controls the tolerance between pixels in a connected area
        # - color: Fill color (red)
        # - invert: whether to reverse the color condition (False means normal fill)
        # - clear_background: Whether to clear the background area to black (False indicates reserved)
        img.flood_fill(
            x, y,
            seed_threshold=0.05,
            floating_thresholds=0.05,
            color=(255, 0, 0),
            invert=False,
            clear_background=False
        )

        # Displaying the filled image
        Display.show_image(img)

        # Actively release junk recovery resources (prevent memory fragmentation or overflow)
        gc.collect()

        # Print current frame rate (FPS)
        print(fps.fps())

except KeyboardInterrupt as e:
    print("用户中断程序")

except BaseException as e:
    print(f"运行异常：{e}")

finally:
    # Stop sensor
    if isinstance(sensor, Sensor):
        sensor.stop()

    # Freeing up display device resources
    Display.deinit()

    # Notification that the system can enter hibernation (for embedded system IDE shutdown)
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # Free up media resources and memory
    MediaManager.deinit()
```



## 5. Expected results {#5实验结果}

After the IQ click runs, a red flood fill can be seen on the display screen.

![image-20250422153616020](../../../../../../docs/CanaanK230/part10/${images}/image-20250422153616020.png)