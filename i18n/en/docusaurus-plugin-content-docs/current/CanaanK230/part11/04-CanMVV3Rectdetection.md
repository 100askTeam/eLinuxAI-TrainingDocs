---
sidebar_position: 4
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Rectangle detection

## 1. Objective {#1实验目的}

The K230 detects rectangles in the image.

## 2. How it works {#2实验原理}

### 2.1 Principle analysis {#21-原理解析}

Rectangle detection plays an important role in image processing tasks, often used for the pre-positioning step of a barcode or 2D code. By quickly detecting the rectangle area in the image first, the search range for subsequent decoding can be narrowed, thus significantly increasing overall processing speed.

In addition, rectangle detection is also one of the key pre-processing tools in OCR (optical character recognition) processes, which can be used to locate text blocks or paragraph areas in a document to assist subsequent text recognition.

In the CanMV firmware `find_rects()` The function is based on a robust implementation similar to the AprilTag quadrangle detection algorithm. It can handle not only regular rectangles, but also some degree of shift, rotation, and even emulation of distortion (such as image distortion or tilt), providing high accuracy and stability in real-world applications.

### 2.2 API

`find_rects` The function is used to detect rectangular areas in an image. This function can be used to find square or rectangular objects in an image.

- Syntax

```
rects = img.find_rects(threshold=2000, margin=10)
```

- Parameters

  - threshold: The minimum area of the rectangle. The default is `2000`。
  - margin: Tolerance for rectangular detection. The default value is `10`。

- Return value

  Returns a list of rectangles containing information. Each rectangle is a `Rect` Object, containing coordinates and size of the rectangle.

## 3. Code walkthrough {#3代码解析}

###  Capture a frame of image {#捕获一帧图像}

```
            img = sensor.snapshot()
```

### Finding a Rectangle {#查找矩形}

```
            for r in img.find_rects(threshold=10000):
```

Finding a Rectangle Area in an Image:

- `threshold=10000` Filtering out weak edges, small rectangles;
- A higher threshold means that only rectangles with high contrast and large area are retained.

### Drawing a Rectangle {#绘制矩形}

```
                img.draw_rectangle([v for v in r.rect()], color=(255, 0, 0))
```

Draw a red rectangle border (outside rectangle).

### Drawing a Circle {#绘制圆点}

```
                for p in r.corners():
                    img.draw_circle(p[0], p[1], 5, color=(0, 255, 0))
```

Draw green dots representing the four corners of the rectangle.

### Image display screen {#图像显示屏幕}

```
            Display.show_image(img, x=round((800-sensor.width())/2), y=round((480-sensor.height())/2))
```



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

from media.sensor import *  # Import Camera-Related Interfaces
from media.display import * # Import image display interface
from media.media import *   # Import Media Asset Management related interfaces

# Set the width (16-byte alignment) and height of the detection image
DETECT_WIDTH = ALIGN_UP(320, 16)
DETECT_HEIGHT = 240

sensor = None  # Define Global Camera Object Variables

# Camera initialization function
def camera_init():
    global sensor

    # Create camera objects and set image capture sizes
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)

    # Repositioning cameras (empty old configuration)
    sensor.reset()

    # Image mirroring or flip can be set, annotation off by default (on as needed)
    # sensor.set_hmirror(False)
    # sensor.set_vflip(False)

    # Set camera output image size and format (RGB565)
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.RGB565)

    # Initialize virtual display (visible from IDE window), set resolution and frame rate
    Display.init(Display.ST7701, width=480, height=640, fps=100, to_ide=True)

    # Initializing Media Manager, allocating sensor resources
    MediaManager.init()

    # Start the camera to capture images
    sensor.run()

# Camera Resource Release Function
def camera_deinit():
    global sensor

    # Stop the camera.
    sensor.stop()

    # Freeing up display device resources
    Display.deinit()

    # Allow the system to enter a hibernation point
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)

    # Waiting for hardware processing to complete
    time.sleep_ms(100)

    # Freeing up media resources
    MediaManager.deinit()

# Image acquisition and rectangular inspection
def capture_picture():
    fps = time.clock()  # Create a frame rate timer
    while True:
        fps.tick()  # Starts the timing of a new frame
        try:
            os.exitpoint()  # Check for interrupt or system exit requests

            global sensor
            img = sensor.snapshot()  # Shoot an image frame

            # threshold value used to filter small rectangles with blurry edges and low contrast;
            # The higher the threshold, the more edge contrast and area rectangles are retained
            for r in img.find_rects(threshold=10000):
                # Draw a red rectangle box (a connecting rectangle of four vertices)
                img.draw_rectangle([v for v in r.rect()], color=(255, 0, 0))

                # Draw a green circle to mark the position of the four corners
                for p in r.corners():
                    img.draw_circle(p[0], p[1], 5, color=(0, 255, 0))

                # Print rectangle parameter information (center, size, angle, etc.)
                print(r)

            # Displaying images on a display or in an IDE
            Display.show_image(img, x=round((480-sensor.width())/2),y=round((360-sensor.height())/2))

            img = None  # Freeing up image memory

            gc.collect()  # Manually trigger garbage collection to free memory
            print(fps.fps())  # Print current frame rate

        except KeyboardInterrupt as e:
            # User-Active Termination Procedure
            print("用户中止程序：", e)
            break

        except BaseException as e:
            # Capture other exceptions
            print(f"发生异常：{e}")
            break

# Main function
def main():
    os.exitpoint(os.EXITPOINT_ENABLE)  # Enable System Exit Detection Points
    camera_is_init = False

    try:
        print("开始初始化摄像头")
        camera_init()  # Initializing cameras and display devices
        camera_is_init = True
        print("开始图像采集")
        capture_picture()  # Enter the main image detection loop

    except Exception as e:
        # An exception occurs during initialization or operation
        print(f"异常：{e}")

    finally:
        # Freeing up resources before the program exits
        if camera_is_init:
            print("释放摄像头资源")
            camera_deinit()

# If the current file is running as a master program, execute main
if __name__ == "__main__":
    main()
```



## 5. Expected results {#5实验结果}

![7fb947ea19f55897af9301ab7ccf719](../../../../../../docs/CanaanK230/part11/${images}/7fb947ea19f55897af9301ab7ccf719.png)

□ Click to run and display the detected rectangle on the display screen

![image-20250422165029813](../../../../../../docs/CanaanK230/part11/${images}/image-20250422165029813.png)