---
sidebar_position: 2
exclude_boards: [AIMaix,CanMV_V3]
---
# QR code recognition

## 1. Achieving the objectives {#1实现目的}

How to configure the camera sensor, capture images, recognize the QR code and display the results on the screen.

## 2. How it works {#2实验原理}

QR Codes are a type of code that can be used to identify a product. **Code numbers, letters, characters, even images** The 2D barcode is highly information-dense and error-tolerant.

### 2.1 Locating the code area {#21-定位二维码区域}

Principle:

The 2D code has distinct structural characteristics:

- **Three Finder Patterns** located at the three corners of the 2D code;
- **An Alignment Pattern** For correcting image distortion;
- **Quiet Zone** The blank area around the 2D code.

Methods of achievement:

- **Edge detection + contour analysis**: Finding typical concentric square structures;
- **Graphical geometry relationship validation**: Determine whether the position of the three positioning points is in a right triangle;
- **Proportional analysis**: The proportion of black and white blocks in the positioning marker is approximately 1:1:3:1:1.

Once these features are successfully detected, the position, angle and size of the 2D code can be inferred.

------

### 2.2. Data decoding {#22-数据解码decode}

**Encoding format (QR Code example):**

- **Format information** Record error correction levels, mask information;
- **Version information**: size of the 2D code;
- **Data region**: data contents actually stored;
- **Error correction code** Data used to repair broken parts of the 2D code.

**Decoding process:**

- (a) Apply mask reversal;
- Decoding character mode (Numeric, Alphanumeric, Byte, Kanji, etc.);
- Restore damaged data using Reed-Solomon error correction algorithms;
- Returns to string or binary data.

## 3. Code walkthrough {#3代码解析}

### Image capture {#图像捕获}

```
    img = sensor.snapshot()
```

### 2D code detection {#二维码检测}

```
    for code in img.find_qrcodes():
        rect = code.rect()
        img.draw_rectangle([v for v in rect], color=(255, 0, 0), thickness = 5)
        img.draw_string_advanced(rect[0], rect[1], 32, code.payload())
        print(code)
```

`img.find_qrcodes()`: Detects all the 2D codes in the image and returns a list of 2D code objects.

`code.rect()`: Get the position of the 2D code (coordinates of the rectangle).

`img.draw_rectangle()`: Draw a red rectangle box in the 2D code area.

`img.draw_string_advanced()`: Draw the payload of the 2D code (2D content) in the box next to the 2D code rectangle.

`print(code)` Printing the QR code

###  Displaying images {#显示图像}

```
Display.show_image(img)
```

Displays the processed image on the screen.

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

from media.sensor import *       # Camera module
from media.display import *      # Display screen module
from media.media import *        # Media Management Module

# Define width and height of image detection
DETECT_WIDTH = 800
DETECT_HEIGHT = 480

sensor = None

try:
    # Build a Camera Object with Default Configuration
    sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    
    # Reset the camera
    sensor.reset()
    
    # Set image horizontal mirroring (on if needed)
    # sensor.set_hmirror(False)
    
    # Set vertical image flip (on if needed)
    # sensor.set_vflip(False)
    
    # Set the resolution of the output image on channel 0
    sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    
    # Set the pixel format of the output image on channel 0 to RGB565
    sensor.set_pixformat(Sensor.RGB565)

    # Use HDMI output (VGA resolution)
    # Display.init(Display.LT9611, width = 640, height = 480, to_ide = True)

    # HDMI output (1080P resolution)
    # Display.init(Display.LT9611, width = 1920, height = 1080, to_ide = True)

    # Using LCD screen as display output
    Display.init(Display.ST7701, to_ide = True)

    # Use IDE virtual display output (high refresh rate)
    # Display.init(Display.VIRT, width = DETECT_WIDTH, height = DETECT_HEIGHT, fps = 100)

    # Initialized media manager (for frame buffering, DMA, resource management, etc.)
    MediaManager.init()

    # Start the camera to capture images
    sensor.run()

    # Create an FPS timer
    fps = time.clock()

    while True:
        fps.tick()  # Starts a new frame timing

        # Check for triggered exit points (for hot plug, power-off exit, etc.)
        os.exitpoint()

        # Get current frame image
        img = sensor.snapshot()

        # Scanning the QR code in an image
        for code in img.find_qrcodes():
            rect = code.rect()  # Get the rectangular area where the 2D code is located
            
            # Draw a 2D code border on the image, red, line width 5
            img.draw_rectangle([v for v in rect], color=(255, 0, 0), thickness = 5)
            
            # Draw the contents of the 2D code (string) in the upper left corner of the 2D code
            img.draw_string_advanced(rect[0], rect[1], 32, code.payload())

            # Printing the QR code message to the serial port
            print(code)

        # Displaying the image result on the screen
        Display.show_image(img)

        # Actively triggers garbage collection to avoid memory debris
        gc.collect()

        # Print current frame rate
        print(fps.fps())

except KeyboardInterrupt as e:
    # Capture Ctrl+C Manually terminate program
    print(f"user stop")

except BaseException as e:
    # Capture other exceptions and print information
    print(f"Exception '{e}'")

finally:
    # Freeing up resources before the program exits

    # Stop the camera.
    if isinstance(sensor, Sensor):
        sensor.stop()

    # Turn off the display
    Display.deinit()

    # Set exit point status to allow sleep
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)

    # Time delay to ensure full resource release of monitors and cameras
    time.sleep_ms(100)

    # Freeing up media manager resources (e.g. frame buffer pool)
    MediaManager.deinit()
```



## 5. Expected results {#5实验结果}

IQ clicks to run the code, and the result of the 2D code recognition can be seen on the display screen.