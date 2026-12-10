---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Edge detection

## 1. Objective {#1实验目的}

Canny Edge Detection of images on the K230.

## 2. How it works {#2实验原理}

### 2.1 Principle analysis {#21-原理解析}

□Canny edge detection is a classic image processing algorithm used to detect "edge" in an image, i.e. the area where pixel values change significantly. **John F. Canny** It was proposed in 1986 and is still one of the most widely used edge detection algorithms.

**Five steps to Canny Edge Detection**

1. Gaussian filter - smooth image denoise

- **Purpose**: Remove noise from the image to avoid detecting false edges.
- **Methods**: Using Gaussian checks to roll up (blur) the image, equivalent to "softening" the image.
- **Diagram**: Original image → Smooth blurred image.

> The smaller the noise, the more accurate the edge detection; otherwise, the noise will also be mistaken for an edge.

------

2. Calculating image gradients (Sobel operator) - extracting edge strength and direction

- **Purpose**: Detecting the area (i.e., the edge) of a sharp change in pixel values in an image.

- **Methods**：

  - Separate calculations using the Sobel operator **Horizontal direction Gx** and **Vertical direction Gy** The gray scale changes.

  - Calculate gradient amplitude (intensity) per pixel:
    $$
    G = \sqrt{G_x^2 + G_y^2}
    $$
    
  - Calculate the gradient direction (direction of the edge):
    $$
    \theta = \arctan\left(\frac{G_y}{G_x}\right)
    $$
    

------

3. Non-maximum suppression (NMS) - thinning edge

- **Purpose** Retention of the center pixel of the edge, removing non-maximum values on the edge, making the edge line thinner and more accurate.
- **Methods**：
  - Check that the pixel is a local maximum along the gradient direction.
  - If not a local maximum, the pixel is set to 0.

> For example, one edge is a thick white line, and after non-maximum suppression only the middle pixel is retained, forming a clear thin line.

------

4. Hysteresis Threshold - Screening for strong and weak edges

- **Purpose**: Distinguish between definite edges, possible edges, and non-edges.
- **Methods**：
  - Set two thresholds: High threshold `T_high` and low threshold `T_low`。
  - **Strong edge**: gradient value &#62; high threshold → retained;
  - **Weak edge**: gradient values within `T_low ~ T_high` between → Retained, but only when it is connected to a strong edge;
  - **Non-edge** Gradient value &#60; low threshold → discarded.

------

5. Edge Tracking by Hysteresis - Maintains Edge Continuity

- **Purpose**: Connect the weak edge to the strong edge so that the edge line is unbroken.
- **Methods**：
  - Track all strong edges;
  - If a weak edge pixel is connected to a strong edge, it is also considered to be an effective edge;
  - Otherwise, throw it away.

### 2.2 API

```
image.find_edges(edge_type[, threshold])
```

Turn the image into black and white, keeping only the borders as white pixels.

image.EDGE_SIMPLE - Simple threshold high-pass filter algorithm image.EDGE_CANNY - Canny edge detection algorithm threshold is a binary subset containing a low threshold and a high threshold. You can control edge quality by adjusting this value.

The default is (100, 200).

Only grayscale images are supported.

## 3. Code walkthrough {#3代码解析}

### Camera initialization function {#摄像头初始化函数}

```
def camera_init():
```

Define the camera initialization function.

```
    global sensor
```

Declarations using global variables `sensor`。

```
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
```

Create a new account `Sensor` Object, resolution = `800x480` The video recording preparations have begun.

```
    sensor.reset()
```

Reset sensor hardware (equivalent to restarting the camera, clearing internal state).

```
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
```

Sets the image size for channel 0.

```
    sensor.set_pixformat(Sensor.GRAYSCALE)
```

Sets the image format to grayscale (Canny operator applies to single-channel images).

### Initializing Virtual Displays {#初始化虚拟显示器}

```
Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, fps=60, to_ide=True)
```

Initialized virtual display (ST7701 mode), supporting displaying images in IDE;

Set resolution, frame rate (60 FPS);

`to_ide=True` Indicates simultaneous output to the IDE.

### Media Resource Manager {#初始化媒体资源管理器}

```
    MediaManager.init()
```

Initialized media resource manager (bottom-level allocated cache area, DMA support, etc.).

### Start the camera {#启动摄像头}

```
    sensor.run()
```

- Start camera capture.

### Camera Resource Release Function {#摄像头资源释放函数}

```
def camera_deinit():
	global sensor
	sensor.stop()
```

Stops camera capture.

```
    Display.deinit()
```

Turn off the display output device.

```
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
```

Notify the IDE that the current module can go into hibernation.

```
    MediaManager.deinit()
```

Freeing up media pools (avoiding memory leaks or conflicts).

### Image acquisition and processing main loop {#图像采集与处理主循环}

```
        dect_img = sensor.snapshot()
```

- A frame of grayscale image captured and stored in `dect_img` In.

```
        dect_img.find_edges(image.EDGE_CANNY, threshold=(50, 80))
```

Edge detection of images using Canny algorithms.

- `50` It is a low threshold, `80` High threshold;
- Only the border lines are retained in the output image.

```
        Display.show_image(dect_img)
```

Send the processed image to the IDE or virtual screen display.

```
        del dect_img
        gc.collect()
```

Delete image objects, manually trigger junk recovery, free memory.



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

# Set resolution for image acquisition and processing (width aligned to 16)
DETECT_WIDTH = ALIGN_UP(480, 16)
DETECT_HEIGHT = 640

sensor = None

# Camera initialization function
def camera_init():
    global sensor

    # Create sensor objects, specify acquisition resolution
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)

    # Reset sensor hardware
    sensor.reset()

    # Optional: Horizontal image switch
    # sensor.set_hmirror(False)

    # Optional: vertical flip switch
    # sensor.set_vflip(False)

    # Set Output Resolution
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)

    # Set image format to grayscale (suitable for edge detection)
    sensor.set_pixformat(Sensor.GRAYSCALE)

    # Use virtual displays (also output to IDE)
    Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, fps=60, to_ide=True)

    # Initialized Media Buffer Pool Manager
    MediaManager.init()

    # Start image acquisition
    sensor.run()

# Camera release function
def camera_deinit():
    global sensor

    # Stop image acquisition
    sensor.stop()

    # Release display equipment
    Display.deinit()

    # Notifications IDE can go into hibernation
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # Release media buffer resources
    MediaManager.deinit()

# Image acquisition and processing main loop
def capture_picture():
    # Create an FPS timer object
    fps = time.clock()

    while True:
        fps.tick()

        try:
            # IDE control point check, supports click-to-stop in the IDE
            os.exitpoint()

            global sensor

            # Obtaining a frame image (greyscale map)
            dect_img = sensor.snapshot()

            # Edge detection using Canny algorithms
            dect_img.find_edges(image.EDGE_CANNY, threshold=(50, 80))

            # Optional: use simple edge detection algorithms (more efficient, slightly less effective)
            # dect_img.find_edges(image.EDGE_SIMPLE, threshold=(100, 255))

            # Displaying resulting images to IDE or screen
            Display.show_image(dect_img)

            # Release image objects for garbage recovery
            del dect_img
            gc.collect()

            # Print current frame rate
            print(fps.fps())

        except KeyboardInterrupt as e:
            print("用户中断运行：", e)
            break
        except BaseException as e:
            print(f"运行异常：{e}")
            break

# Main Program Entrance
def main():
    # Enable IDE control points (allow IDE exit control)
    os.exitpoint(os.EXITPOINT_ENABLE)

    camera_is_init = False

    try:
        print("摄像头初始化")
        camera_init()
        camera_is_init = True

        print("开始图像采集与边缘检测")
        capture_picture()

    except Exception as e:
        print(f"主程序异常：{e}")

    finally:
        # Freeing up resources before the program exits
        if camera_is_init:
            print("摄像头资源释放")
            camera_deinit()

# If the main module is running, call main()
if __name__ == "__main__":
    main()
```



## 5. Expected results {#5实验结果}

After executing the code, the results of the edge detection can be seen on the display screen.

![image-20250422160405100](../../../../../../docs/CanaanK230/part11/${images}/image-20250422160405100.png)