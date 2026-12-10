---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Barcode recognition

## 1. Objective {#1实验目的}

Learn how to set up the camera, perform barcode recognition and display the results on the screen.

## 2. How it works {#2实验原理}

### 2.1 Barcode area detection {#21-条形码区域检测}

**Principle:**

Barcodes consist of black and white stripes of rules, which are represented in the image as **High frequency brightness changes** The differences are particularly marked in the horizontal direction.

**Common technologies:**

- **Edge detection**(e.g. Sobel operator): detects the edge features of the barcode;
- **Gradient direction analysis**: analysis of gradient changes in the horizontal or vertical direction of the image;
- **Morphological operations**: Expansion, corrosion, closed operations, etc., used to extract distinct linear regions;
- **Hough transform**: used to extract linear structures and to assist in barcode positioning;
- **Slide window scanning + local histogram analysis**: Identify areas where stripes may be present.

------

### 2.2 Barcode decoding {#22-条形码解码}

Principle:

One-dimensional barcodes (e.g. EAN13, CODE128) are transmitted by **Black and white stripes of different widths** To represent numbers or letters:

- The black bar = binary "1"
- White bar = binary "0"

Decoding process:

1. **Binomialization**: Convert the image to black and white (0 and 255) to increase contrast;
2. **Bandwidth detection**: Analysis of strip widths and identification of patterns in each set of strips;
3. **List match**: Each barcode standard (e.g. EAN-13, CODE128) has a "code table" against which the program matches the recognized patterns;
4. **School validation**: Many barcodes have a check digit (e.g., the 13th digit of EAN13) to verify that the decoding is correct;



## 3. Code walkthrough {#3代码解析}

### Define barcode types {#定义条形码类型}

```
def barcode_name(code):
    if(code.type() == image.EAN2):
        return "EAN2"
    if(code.type() == image.EAN5):
        return "EAN5"
    if(code.type() == image.EAN8):
        return "EAN8"
    if(code.type() == image.UPCE):
        return "UPCE"
    if(code.type() == image.ISBN10):
        return "ISBN10"
    if(code.type() == image.UPCA):
        return "UPCA"
    if(code.type() == image.EAN13):
        return "EAN13"
    if(code.type() == image.ISBN13):
        return "ISBN13"
    if(code.type() == image.I25):
        return "I25"
    if(code.type() == image.DATABAR):
        return "DATABAR"
    if(code.type() == image.DATABAR_EXP):
        return "DATABAR_EXP"
    if(code.type() == image.CODABAR):
        return "CODABAR"
    if(code.type() == image.CODE39):
        return "CODE39"
    if(code.type() == image.PDF417):
        return "PDF417"
    if(code.type() == image.CODE93):
        return "CODE93"
    if(code.type() == image.CODE128):
        return "CODE128"
```

The function receives the barcode object and returns the corresponding name based on the barcode type. It calls `code.type()` The method obtains the type of barcode and returns the corresponding name according to the type.

### Configuration of sensors {#配置传感器}

```
DETECT_WIDTH = 800
DETECT_HEIGHT = 480

sensor = None

try:
    sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    sensor.reset()
    sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.RGB565)
```

**`DETECT_WIDTH` and `DETECT_HEIGHT`**: Defines the resolution of the captured image. Set here to 800x480 pixels.

**`Sensor` Class**: Used to initialize and control the camera. Create a `Sensor` The object and set its resolution to 800x480.

**`sensor.set_pixformat(Sensor.RGB565)`**: Set the image format to RGB565.

### Initialization Display Module {#初始化显示模块}

```
Display.init(Display.ST7701, to_ide = True)
```

Initialize the display module, configure it to use the ST7701 display, and set its output to the IDE environment.

### Media Manager initialization {#媒体管理器初始化}

```
MediaManager.init()
sensor.run()
```

Initialized media manager, responsible for managing images and other resources.

Sensors activated and image acquisition started.

### Barcode detection and output {#条形码检测和输出}

```
    img = sensor.snapshot()
```

Capture a frame of image

```
    for code in img.find_barcodes():
        img.draw_rectangle([v for v in code.rect()], color=(255, 0, 0))
        print_args = (barcode_name(code), code.payload(), (180 * code.rotation()) / math.pi, code.quality(), fps.fps())
        print("Barcode %s, Payload \"%s\", rotation %f (degrees), quality %d, FPS %f" % print_args)
```

**`img.find_barcodes()`**: Identifies all barcodes in the image.

**`img.draw_rectangle([v for v in code.rect()], color=(255, 0, 0))`**: Draw a red rectangle box in the barcode area.

**Barcode information**：

- `barcode_name(code)`: Name of barcode type.
- `code.payload()`: Content of the barcode (payload).
- `code.rotation()`: Angle of rotation of the barcode, converted to degrees.
- `code.quality()`: Barcode quality.
- `fps.fps()` Current frame rate.

### Displaying results {#显示结果}

```
    Display.show_image(img)
    gc.collect()
    print(fps.fps())
```

**`Display.show_image(img)`**: Displays the image on the screen.

**`gc.collect()`**: performs garbage collection and frees up memory.

**`print(fps.fps())`** Prints the current frame rate.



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

# Define a function to return the corresponding name based on the barcode type
def barcode_name(code):
    if(code.type() == image.EAN2):
        return "EAN2"
    if(code.type() == image.EAN5):
        return "EAN5"
    if(code.type() == image.EAN8):
        return "EAN8"
    if(code.type() == image.UPCE):
        return "UPCE"
    if(code.type() == image.ISBN10):
        return "ISBN10"
    if(code.type() == image.UPCA):
        return "UPCA"
    if(code.type() == image.EAN13):
        return "EAN13"
    if(code.type() == image.ISBN13):
        return "ISBN13"
    if(code.type() == image.I25):
        return "I25"
    if(code.type() == image.DATABAR):
        return "DATABAR"
    if(code.type() == image.DATABAR_EXP):
        return "DATABAR_EXP"
    if(code.type() == image.CODABAR):
        return "CODABAR"
    if(code.type() == image.CODE39):
        return "CODE39"
    if(code.type() == image.PDF417):
        return "PDF417"
    if(code.type() == image.CODE93):
        return "CODE93"
    if(code.type() == image.CODE128):
        return "CODE128"

# Define width and height of inspection image
DETECT_WIDTH = 640
DETECT_HEIGHT = 480

# Initializing sensor objects
sensor = None

try:
    # Build a sensor object with default configuration
    sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    # Reset sensor
    sensor.reset()
    # Set horizontal mirroring (not commented on, can be enabled on demand)
    # sensor.set_hmirror(False)
    # Set vertical flip (notified, can be enabled as required)
    # sensor.set_vflip(False)
    # Set the output size of the sensor
    sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    # Set the sensor output format to RGB565
    sensor.set_pixformat(Sensor.RGB565)

    # Using LCD as display output
    Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, to_ide=True)

    # Initialized Media Manager
    MediaManager.init()
    # Start sensor to run
    sensor.run()

    # Using Time Module to Record Frame Rate
    fps = time.clock()

    while True:
        # Refresh frame rate count
        fps.tick()

        # Checking if you need to exit
        os.exitpoint()

        # Capture a frame of image
        img = sensor.snapshot()

        # Find all barcodes in an image
        for code in img.find_barcodes():
            # Draw a rectangle box in the barcode area, colored red
            img.draw_rectangle([v for v in code.rect()], color=(255, 0, 0))

            # Printing barcode details
            print_args = (barcode_name(code), code.payload(), (180 * code.rotation()) / math.pi, code.quality(), fps.fps())
            print("条形码类型: %s, 有效载荷: \"%s\", 旋转角度: %f (度), 质量: %d, 帧率: %f" % print_args)

        # Displaying the image on the screen
        Display.show_image(img)

        # Implementation of garbage collection
        gc.collect()

        # Print the current frame rate
        print(fps.fps())
except KeyboardInterrupt as e:
    # Output prompt when user manually interrupts
    print(f"用户停止")
except BaseException as e:
    # Capture other exceptions and print exception information
    print(f"异常 '{e}'")
finally:
    # Ensure sensor stops when exiting
    if isinstance(sensor, Sensor):
        sensor.stop()

    # Turn off the display
    Display.deinit()

    # Enable sleep mode
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # Release media buffer
    MediaManager.deinit()
```

## 5. Expected results {#5实验结果}

![test](../../../../../../docs/CanaanK230/part13/${images}/test.png)

After clicking Run, the recognized barcode can be displayed on the display screen.