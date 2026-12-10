---
sidebar_position: 3
boards: [CanMV_V3]
---
# Robot line following

## 1. Objective {#1实验目的}

Based on the CanMV development platform, we built a basic image recognition system that uses cameras to identify "black track lines." Through grayscale image splitting, image area weighting, and multi-ROI tracking strategies, we can calculate the location of black lines in an image in real time and output angle information for applications such as intelligent car path control.

## 2. How it works {#2实验原理}

The experiment uses cameras to capture images in real time, through **Grayscale threshold division** and **Multi ROI Weighted** The combined method estimates the deflection of the black track line in the image relative to the robot's front and converts it into the deflection angle as the basis for the car's direction control. The entire processing process is: grayscale -&#62; threshold division extracting black line connected area -&#62; multi ROI segmentation to maximize connected area -&#62; weighted center -&#62; calculating deflection angle.

### 2.1 Grayscale and threshold separation {#21-灰度化与阈值分割}

Camera outputs QVGA (320×240) image in grayscale mode. Black track lines are pixel valued low in grayscale, so use gray threshold `GRAYSCALE_THRESHOLD = [(0, 64)]` The pixel values between 0 and 64 are considered as "black lines" and are then passed through the matrix. `img.find_blobs()` Extract the blob of these regions. To track white lines, simply change the threshold to `[(128, 255)]`。

### 2.2 Multi-ROI Partition Detection {#22-多-roi-分区检测}

Divide the image into 3 horizontal stripes (ROI) along the vertical direction:

- Bottom ROI (y=200): closest to the robot, most directly reflecting the segment of the line currently to be followed;
- Intermediate ROI (y=100): transition region;
- Top ROI (y=0): far-away segment, used to predict the course.

The advantage of partitioning is that a single ROI only gives the horizontal position of the line in the region, while multiple ROIs can be combined to show the direction and bending of the line, and even if one region is not detected due to reflection, broken lines, etc., other regions can still provide information, increasing overall robustness.

### 2.3 Weighted center calculation {#23-加权中心计算}

In each ROI, select the one with the largest area (`max(blobs, key=lambda b: b.pixels())`(as the trajectory line of the region, taking the horizontal coordinates of the centre) `cx` Weighted average of each ROI weight:

$$
center\_pos = \frac{\sum (cx_i \times weight_i)}{\sum weight_i}
$$

Weights set at bottom 0.7, middle 0.3, top 0.1, **The closer to the bottom, the greater the weight.** The reason is that the bottom region is closest to the robot, the clearest image and most critical for the current steering decision, and should be the dominant calculation; the top region is more affected by perspective distortion and noise and is only auxiliary. `center_pos` The whole line is a "weighted representation of position" in the image.

### 2.4 Deflection angle calculation {#24-偏转角度计算}

Get the center of the line `center_pos` Then, the horizontal shift of the relative image center is converted into the angle of deflection by the inverse intersection function:

$$
deflection\_angle = -\arctan\left(\frac{center\_pos - 160}{120}\right)
$$

Subsequently adopted `math.degrees()` Convert arc degrees to degrees.

- `160` is the midpoint of the horizontal image (320/2), `center_pos - 160` (a) The horizontal shift relative to the centre of the line in front of it;
- `120` is half the vertical direction of the image (240/2), where it acts like a focal length, mapping pixel-level horizontal shifts proportionally to angles (understood as: a right-angle triangle with half the height of the depth of the image as the adjacent side and the horizontal shift as the opposite side);
- The negative sign is used to convert the direction of deflection into a symbol agreement that matches the car steering control.

when `center_pos = 160`(the line is in front of the vehicle) the offset is 0 and the angle is 0°, indicating a straight line; the greater the offset, the greater the absolute value of the angle, indicating a need for a more steep turn.

### 2.5 Output of results {#25-结果输出}

The deflection angle calculated for each frame is printed through the serial port and plotted in the upper left corner of the screen, with the detection box and center cross of each ROI overlapping. This angle can be used as an error input for control algorithms such as PID, which drives the motor differential speed turning, thus enabling automatic navigation.

## 3. Code walkthrough {#3代码解析}

### Define areas of interest {#定义感兴趣区域}

```
ROIS = [
    (0, 200, 320, 40, 0.7),  # This part is the region of the image (ROI)
    (0, 100, 320, 40, 0.3),
    (0,   0, 320, 40, 0.1)
]
```

**`ROIS`** Three areas of interest (ROI) are defined. Each area is represented by five elements `(x, y, w, h, weight)` The following are the results:

- `(x, y)`: The upper-left coordinates of the ROI area.
- `(w, h)`: The width and height of the ROI area.
- `weight`: The weight value of each region is given the greater the weight given to the region closest to the bottom, which means that the bottom image has a greater impact on the final calculation.

### Camera initialization {#摄像头初始化}

```
sensor = Sensor(width=1280, height=960)
sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
sensor.set_pixformat(Sensor.GRAYSCALE)  # Set to grayscale mode
```

**`sensor = Sensor(width=1280, height=960)`**: Creates a camera object and sets its resolution to 1280x960 pixels.

**`sensor.reset()`**: Initialization of camera.

**`sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)`**: Set the image resolution of the camera output to 320x240.

**`sensor.set_pixformat(Sensor.GRAYSCALE)`**: Sets the pixel format of the image to grayscale.

### Initialization display screen {#初始化显示屏}

```
Display.init(Display.ST7701, to_ide=True) # Initialize the LCD display and set it to 800x480
```

**`Display.init(Display.ST7701, to_ide=True)`**: initialize the display and set it to `ST7701` Display type, resolution 800x480.

### Media Resource Manager {#初始化媒体资源管理器}

```
MediaManager.init() # Initialization media manager, management resources
sensor.run() # Turn on the camera, start image acquisition.
```

**`MediaManager.init()`**: Initialize the Media Resource Manager, ready to manage resources such as images.

**`sensor.run()`**: Cameras are activated to capture images and real-time capture is started.

### Detection of joint areas {#检测连同区域}

```
for r in ROIS:
    blobs = img.find_blobs(GRAYSCALE_THRESHOLD, roi=r[0:4], merge=True) # r[0:4] is the group of the rois defined above.
```

**`for r in ROIS:`**: Go through all ROI areas.

**`blobs = img.find_blobs(GRAYSCALE_THRESHOLD, roi=r[0:4], merge=True)`**: In each ROI area, blobs (connected areas) that meet the grayscale threshold are detected. If matching areas are found, they are stored in `blobs` In the list.

```
if blobs:
    largest_blob = max(blobs, key=lambda b: b.pixels()) # Find the blob with the largest area
    img.draw_rectangle(largest_blob.rect()) # Drawing a Rectangle Box on an Image
    img.draw_cross(largest_blob.cx(), largest_blob.cy()) # Drawing crosses (center points) on the image
    centroid_sum += largest_blob.cx() * r[4] # Cumulative weighted center position
```

**`if blobs:`** If a matching blob is found.

**`largest_blob = max(blobs, key=lambda b: b.pixels())`** Find the blob with the largest area.

**`img.draw_rectangle(largest_blob.rect())`**: Draws the rectangle of the largest blob.

**`img.draw_cross(largest_blob.cx(), largest_blob.cy())`**: Draws the center of the largest blob.

**`centroid_sum += largest_blob.cx() \* r[4]`**: Multiply the X coordinates of the largest blob by the weights of the ROI area and accumulate for subsequent calculations.

### Calculate the center position of a line {#计算线条中心位置}

```
center_pos = (centroid_sum / weight_sum) # Calculate weighted center position
```

Calculates the weighted line center position of all ROI regions.

### Calculate the angle of deflection of a line {#计算线条的偏转角度}

```
deflection_angle = -math.atan((center_pos - 160) / 120)
```

**`deflection_angle = -math.atan((center_pos - 160) / 120)`**: Calculate the angle of deviation of the centre of the line. Calculate the deviation by the inverse intersection function and by `(center_pos - 160)` Calculates the deviation from the center position.

- `160` The middle of the image.
- `120` Half the height of the image, used for calculating angles.

### Arc rotation number {#弧度转度数}

```
deflection_angle = math.degrees(deflection_angle) # Convert to Angle
```

Converts the angle of deflection from arc degrees to degrees.

### Drawing angle information {#绘制角度信息}

```
img.draw_string_advanced(2, 2, 20, str('%.1f' % deflection_angle), color=(255, 255, 255)) # 绘制偏转角度文字
```

Draw the deflection angle information in white font in the upper left corner of the image.

### Display an image {#图像显示}

```
Display.show_image(img, x=round((800 - DETECT_WIDTH) / 2), y=round((480 - DETECT_HEIGHT) / 2)) # Center display image
```

Display the image on the LCD screen and center it.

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
import time, os, gc, sys, math

from media.sensor import *
from media.display import *
from media.media import *

# Image resolution is QVGA 320x240
DETECT_WIDTH = 320
DETECT_HEIGHT = 240

# Track black lines (grey threshold 0-64), change to [(128, 255)] for white lines
GRAYSCALE_THRESHOLD = [(0, 64)]

# Set the ROI area, from bottom to top of the image in 3 blocks, each block area has a corresponding weight
ROIS = [
    (0, 200, 320, 40, 0.7),  # Bottom ROI, close to robot, maximum weight
    (0, 100, 320, 40, 0.3),  # Intermediate ROI, second
    (0,   0, 320, 40, 0.1)   # Top ROI, lowest weight
]

# Calculate the total weight of all ROIs
weight_sum = sum(r[4] for r in ROIS)

sensor = None

try:
    # Initialization camera
    sensor = Sensor(width=1280, height=960)
    sensor.reset()
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.GRAYSCALE)

    # Initializing display (using 3.5-inch LCD and enabled IDE buffering)
    Display.init(Display.ST7701, width=640, height=480, to_ide=True)

    # Initialized Media Manager
    MediaManager.init()
    sensor.run()

    clock = time.clock()

    while True:
        clock.tick()

        os.exitpoint()  # Checking whether to exit the procedure
        img = sensor.snapshot()

        centroid_sum = 0

        for r in ROIS:
            blobs = img.find_blobs(GRAYSCALE_THRESHOLD, roi=r[0:4], merge=True)
            if blobs:
                largest_blob = max(blobs, key=lambda b: b.pixels())

                # Drawing ROI borders and cross centers
                img.draw_rectangle(largest_blob.rect())
                img.draw_cross(largest_blob.cx(), largest_blob.cy())

                # Accumulate Center X Coordinates by Weight
                centroid_sum += largest_blob.cx() * r[4]

        # Calculate the center position of the weighted average
        center_pos = centroid_sum / weight_sum

        # Offset angle calculation (image width 320, center at 160, using triangle function offset)
        deflection_angle = -math.atan((center_pos - 160) / 120)
        deflection_angle = math.degrees(deflection_angle)

        # Print offset angle
        print("Turn Angle: %f" % deflection_angle)

        # Draw offset text on an image
        img.draw_string_advanced(2, 2, 20, str('%.1f' % deflection_angle), color=(255, 255, 255))

        # Centered display of the image (centering the image on a 800x480 LCD)
        Display.show_image(img, x=round((480 - DETECT_WIDTH) / 2), y=round((360 - DETECT_HEIGHT) / 2))

        print(clock.fps())  # Print frame rate

        gc.collect()

except KeyboardInterrupt:
    print("用户终止程序")
except BaseException as e:
    print(f"异常：{e}")
finally:
    if isinstance(sensor, Sensor):
        sensor.stop()
    Display.deinit()

    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    MediaManager.deinit()
```



## 5. Achieving results {#5实现结果}

After running, the angle of the detected straight line can be seen on the screen.

![image-20250422175240428](../../../../../../docs/CanaanK230/part12/${images}/image-20250422175240428.png)

