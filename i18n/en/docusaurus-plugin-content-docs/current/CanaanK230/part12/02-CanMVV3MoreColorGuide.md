---
sidebar_position: 2
boards: [CanMV_V3]
---
# Multi-color detection

## 1. Objective {#1实验目的}

Learn to identify multiple colors. The code in this subsection is similar to the code in the previous subsection, only with a structure difference.

## 2. Example code {#2示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import time, os, sys, gc

from media.sensor import *  # Import sensor module, using camera-related interface
from media.display import *  # Import display module, using display-related interface
from media.media import *  # Import media module, using media resource related interface

# Color recognition threshold (L Min, L Max, A Min, A Max, B Min, B Max) – LAB color space
thresholds = [
    (30, 100, 15, 127, 15, 127),     # Red
    (30, 100, -64, -8, 50, 70),      # Green
    (0, 40, 0, 90, -128, -20)        # Blue
]

colors_rgb = [(255, 0, 0), (0, 255, 0), (0, 0, 255)]  # Red, Green, Blue drawing colors
color_names = ['RED', 'GREEN', 'BLUE']

sensor = None  # Camera object

try:
    # Initialization camera
    sensor = Sensor()
    sensor.reset()
    sensor.set_framesize(width=640, height=480)
    sensor.set_pixformat(Sensor.RGB565)

    # Initialization monitor
    Display.init(Display.ST7701, width=640, height=480, to_ide=True)

    # Media Resource Manager
    MediaManager.init()

    # Start the camera
    sensor.run()

    # Frame rate timer
    clock = time.clock()

    while True:
        clock.tick()
        os.exitpoint()  # Inspection withdrawal

        # Shooting images
        img = sensor.snapshot()

        # Identification across all color thresholds
        for i in range(len(thresholds)):
            blobs = img.find_blobs([thresholds[i]])

            if blobs:
                for b in blobs:
                    img.draw_rectangle(b[0:4], thickness=4, color=colors_rgb[i])
                    img.draw_cross(b[5], b[6], thickness=2)
                    img.draw_string_advanced(b[0], b[1] - 35, 30, color_names[i], color=colors_rgb[i])

        # Display FPS
        img.draw_string_advanced(0, 0, 30, 'FPS: ' + str("%.3f" % clock.fps()), color=(255, 255, 255))

        # Displaying images
        Display.show_image(img)

        # Garbage recycling
        gc.collect()

        # Print FPS
        print(clock.fps())

except KeyboardInterrupt:
    print("用户停止")
except BaseException as e:
    print(f"异常发生：'{e}'")
finally:
    if isinstance(sensor, Sensor):
        sensor.stop()

    Display.deinit()

    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    MediaManager.deinit()
```

## 3. Expected results {#3实验结果}

After the code is executed, the results of the test can be seen on the display screen.

![image-20250422173703124](../../../../../../docs/CanaanK230/part12/${images}/image-20250422173703124.png)