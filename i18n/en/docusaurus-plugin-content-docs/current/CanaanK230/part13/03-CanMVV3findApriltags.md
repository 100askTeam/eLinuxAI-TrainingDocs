---
sidebar_position: 3
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# AprilTag detection

## 1. Objective {#1实验目的}

Learn core processes such as camera initialization, AprilTag detection, screen drawing



## 2. How it works {#2实验原理}

**AprilTag** AprilTags are a type of image identification tag similar to a 2D code, often used for robot positioning and navigation. **Precise positioning and posture estimation** and support multiple **Tag family** Tag families, different families have different coding structures and robustness.



## 3. Code walkthrough {#3代码解析}

### AprilTag family supported configuration {#配置支持的-apriltag-家族}

```
tag_families = 0
tag_families |= image.TAG16H5
tag_families |= image.TAG25H7
tag_families |= image.TAG25H9
tag_families |= image.TAG36H10
tag_families |= image.TAG36H11  # Default recommended use
tag_families |= image.ARTOOLKIT
```

You can choose as needed **Notes/deletion of notes** All of these families are enabled by default. Recommended use `TAG36H11` The identification accuracy is high and the error rate is low.

### Camera and screen initialization {#摄像头与屏幕初始化}

```
sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
sensor.reset()
sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)
sensor.set_pixformat(Sensor.RGB565)
Display.init(Display.ST7701, to_ide = True)
MediaManager.init()
sensor.run()
```

Use `ST7701` LCD screen as output (also possible to change to HDMI or virtual IDE output).

### Image recognition and mapping {#图像识别与绘图}

```
img = sensor.snapshot()

for tag in img.find_apriltags(families=tag_families):
    img.draw_rectangle([v for v in tag.rect()], color=(255, 0, 0))    # Drawing a Rectangle Box
    img.draw_cross(tag.cx(), tag.cy(), color=(0, 255, 0))            # Painting the center cross
    print("Tag Family %s, ID %d, rotation %f" % (...))               # 打印识别信息
```

Each frame of image is labelled and a red box, center point, and printed label family and ID are drawn on the screen.

### Displaying images {#显示图像}

```
Display.show_image(img, x=round((800-sensor.width())/2), y=round((480-sensor.height())/2))
```

Displays the image in the center of the screen (when the screen is 800×480).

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
import time, math, os, gc, sys

from media.sensor import *
from media.display import *
from media.media import *

# Set the resolution of the image detection area
DETECT_WIDTH = 320
DETECT_HEIGHT = 240

# Note: Unlike find_qrcodes, the find_apriltags method does not require lens distortion correction of the image.

# apriltag Supports up to 6 tag families at once
# The returned label object contains the family information to which the label belongs and its ID in that family.

tag_families = 0
tag_families |= image.TAG16H5  # 4x4 square, long detection distance but high error rate
tag_families |= image.TAG25H7  # Can be enabled as needed
tag_families |= image.TAG25H9  # Can be enabled as needed
tag_families |= image.TAG36H10 # Can be enabled as needed
tag_families |= image.TAG36H11 # Enabled by default, low error rate
tag_families |= image.ARTOOLKIT # Can be enabled as needed

# Distinctive description of the label family:
# TAG16H5 is a 4x4 square tag, which can therefore be identified at a longer distance;
# TAG36H11 is a 6x6 tag, which, although close to the recognition distance, has a low error rate.
# Unless you have special requirements, we recommend using TAG36H11.

# Helper function to return its family name based on the label
def family_name(tag):
    if(tag.family() == image.TAG16H5):
        return "TAG16H5"
    if(tag.family() == image.TAG25H7):
        return "TAG25H7"
    if(tag.family() == image.TAG25H9):
        return "TAG25H9"
    if(tag.family() == image.TAG36H10):
        return "TAG36H10"
    if(tag.family() == image.TAG36H11):
        return "TAG36H11"
    if(tag.family() == image.ARTOOLKIT):
        return "ARTOOLKIT"

sensor = None

try:
    # Create and initialize camera objects
    sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    sensor.reset()  # Reset the camera

    # If image reversal is required, the following note may be deleted:
    # sensor.set_hmirror(False)  # Set horizontal image
    # sensor.set_vflip(False)    # Set vertical flip

    # Set output resolution and pixel format for channel 0
    sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.RGB565)  # Set RGB565 format output

    # Initializing Display Devices
    # If HDMI output is used, deselect the corresponding note according to actual requirements:
    # Display.init(Display.LT9611, width = 640, height = 480, to_ide = True)
    # Display.init(Display.LT9611, width = 1920, height = 1080, to_ide = True)

    # If using LCD output, default to ST7701 panel:
    Display.init(Display.ST7701, width=640, height=480, to_ide=True)

    # If displayed only on the IDE monitor, virtual displays can be used:
    # Display.init(Display.VIRT, width = DETECT_WIDTH, height = DETECT_HEIGHT, fps = 100)

    # Initialized Media Manager (Image Display Buffer)
    MediaManager.init()

    # Start camera image capture
    sensor.run()

    # Create an FPS timer
    fps = time.clock()

    while True:
        fps.tick()  # Starts a new frame timing

        os.exitpoint()  # Checking for the need for an opt-out procedure

        img = sensor.snapshot()  # Shoot a frame of image

        # Find all AprilTags of a given family in an image
        for tag in img.find_apriltags(families=tag_families):
            img.draw_rectangle([v for v in tag.rect()], color=(255, 0, 0))  # Drawing Label Borders
            img.draw_cross(tag.cx(), tag.cy(), color=(0, 255, 0))           # Draw a cross in the center

            # Print label information: label family, ID, rotation angle
            print_args = (family_name(tag), tag.id(), (180 * tag.rotation()) / math.pi)
            print("Tag Family %s, Tag ID %d, rotation %f (degrees)" % print_args)

        # Display the image in the center of the screen
        Display.show_image(
            img,
            x=round((480 - sensor.width()) / 2),
            y=round((360 - sensor.height()) / 2)
        )

        # Garbage collection, memory freeing
        gc.collect()

        # Print current frame rate
        print(fps.fps())

except KeyboardInterrupt as e:
    print("用户主动终止程序")
except BaseException as e:
    print(f"发生异常: '{e}'")
finally:
    # Stop the camera.
    if isinstance(sensor, Sensor):
        sensor.stop()
    # Turn off the display device
    Display.deinit()

    # Set exit points and delay for a while to ensure resources are released
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # Freeing up media resources
    MediaManager.deinit()
```



## 5. Expected results {#5实验结果}

The IQ click can be used to run the code, and it identifies the AprilTag tag.