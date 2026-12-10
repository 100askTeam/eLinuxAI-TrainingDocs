---
sidebar_position: 3
boards: [AIMaix]
---
# Circle detection

## 1. Objective {#1实验目的}

The K230 detects circles in the image.

## 2. How it works {#2实验原理}

### 2.1 Principle analysis {#21-原理解析}

Circular detection is usually done by **Hough Circle Transform** It is implemented as an extension of the classic Hof transform (used for linear detection) for detecting circles in images.

The goal of the Hof-circle transformation is:
 From the image **Finding Edge Pixels** And then... **Reverse the possible centers and radii** The group (a, b, r) with the most votes is the detected circle.

**The steps are as follows:**

1. **Edge detection**(if using Canny operator)
    Extract potential edge pixels in the image (these points may be on the edge of the circle).

2. **Vote accumulation (Hough accumulator)**
    For each edge point (x,y), list the possible radii r and calculate the possible centres (a,b) from the circular equation:
   $$
   a = x - r \cdot \cos(\theta), \quad b = y - r \cdot \sin(\theta)
   $$
   All possible (a, b, r) votes in three-dimensional space.

3. **Finding the Local Maximum**
    The highest vote value in the accumulator is where the circle is most likely to be present in the image.





## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```python
import time, os, sys

from media.sensor import *    # Camera-related interfaces
from media.display import *   # Display screen related interfaces
from media.media import *     # Multimedia resource management interface
```

- **`time`**: Provides delay and frame rate timing (`time.clock()`）。
- **`os`**、**`sys`**: Used for system control and exception handling.
- **`media.sensor`** Camera sensor interface, providing image acquisition, formatting and other functions.
- **`media.display`** Display module interface, supporting LCD, virtual display, etc. output.
- **`media.media`** Media Manager: Media manager, responsible for pool and buffer management.

---

### Configuration parameters {#配置参数}

```python
# === === Configuration parameters ===
SENSOR_W, SENSOR_H     = 1280, 960          # Camera capture resolution (native)
FRAME_W, FRAME_H       = 320, 240           # Actual output frame size
LCD_W, LCD_H           = 480, 360           # LCD screen resolution
CIRCLE_THRESHOLD       = 2000               # Circles detect intensity threshold, the higher the fewer but more accurate circles
CIRCLE_X_MARGIN        = 10                 # Combining tolerance of the X coordinate
CIRCLE_Y_MARGIN        = 10                 # Y coordinate combination tolerance
CIRCLE_R_MARGIN        = 10                 # Radial consolidation tolerance
CIRCLE_R_MIN           = 2                  # Minimum detection radius
CIRCLE_R_MAX           = 100                # Maximum detection radius
CIRCLE_R_STEP          = 2                  # Radial step
CIRCLE_COLOR           = (255, 0, 0)        # Detection of circle drawing color (red)
```

- **Camera capture resolution**：`1280x960` The sensor &apos; s native resolution, used to capture details.
- **Output frame size**：`320x240` The actual image size obtained from the camera (possibly scaled).
- **LCD Resolution**：`480x360` The physical screen display area, used for centered display.
- **Round detection parameters**（`find_circles` Function parameters):
  - `threshold`: Circle strength threshold, the higher the value, the fewer but more reliable circles are detected.
  - `x_margin`、`y_margin`、`r_margin`: Combining the centripetal coordinates and radial tolerance when similar to the circle.
  - `r_min`、`r_max`、`r_step`: Scanning radius range and step length.
- **Drawing Colors**: The detected circle is marked with a red border (R=255, G=0, B=0).

---

### Initialization camera {#初始化摄像头}

```python
# === === Initializing the camera ===
sensor = Sensor(width=SENSOR_W, height=SENSOR_H)   # Create a camera object
sensor.reset()                                     # Initialization camera
sensor.set_framesize(width=FRAME_W, height=FRAME_H) # Set the image frame size
sensor.set_pixformat(Sensor.RGB565)                # Set image format to RGB565
```

- `Sensor(width, height)`: Creates a camera object and specifies the sensor acquisition resolution.
- `reset()`: Reposition the camera and restore the default configuration.
- `set_framesize()` The output frame size is 1000 bytes. `320x240`。
- `set_pixformat()`: Set pixel format to RGB565 (16-bit color, suitable for fast display).

---

### Initialization display screen {#初始化显示屏}

```python
# === === Initialization screen ===
Display.init(Display.AML020T, to_ide=True)          # Initializing MIPI LCD and IDE display outputs
# Display.init(Display.VIRT, sensor.width(), sensor.height()) # Use IDE display output only (for debugging)
```

- `Display.init()`: Initialized display device.
  - `Display.AML020T`: Specify the use of MIPI LCD screen (resolution 480x360).
  - `to_ide=True`: Sends the image to the IDE preview window at the same time for easy debugging.
- The comment line provides the virtual display option (IDE output only) for debugging without a physical screen.

---

### Initialized Media System {#初始化媒体系统}

```python
# === === Initializing Media System ===
MediaManager.init()                                # Enable Media Manager
sensor.run()                                       # Start image acquisition
```

- `MediaManager.init()`: Initialize media bottom-level resources (buffer, DMA, etc.) that must be called before using the camera and display.
- `sensor.run()`: Initiates camera continuous acquisition, after which it can be used `snapshot()` Gets the image frame.

---

### Main loop: capture image and detect circle {#主循环捕获图像并检测圆形}

```python
# === Main loop: capture image and detect circle ===
clock = time.clock()

while True:
    clock.tick()                                   # Start Timing (for FPS calculation)
    img = sensor.snapshot()                        # Shoot a frame of image
```

- `time.clock()` Creates a timer object.
- `clock.tick()`: Starts a frame timer, used to calculate FPS.
- `sensor.snapshot()`: Capture a frame from the camera, return `image` Subject.

#### Circle detection {#圆形检测-1}

```python
    # Detecting circles in images
    circles = img.find_circles(
        threshold=CIRCLE_THRESHOLD,
        x_margin=CIRCLE_X_MARGIN,
        y_margin=CIRCLE_Y_MARGIN,
        r_margin=CIRCLE_R_MARGIN,
        r_min=CIRCLE_R_MIN,
        r_max=CIRCLE_R_MAX,
        r_step=CIRCLE_R_STEP
    )
```

- `img.find_circles()`: detects circles in the image, returns a list, each element containing the centre coordinates `(x, y)` Radius `r` and strength values.
- The parameters are consistent with the configuration area definition and control the sensitivity and accuracy of the detection.

#### Drawing the test results {#绘制检测结果}

```python
    # Go through all detected circles
    for c in circles:
        img.draw_circle(c.x(), c.y(), c.r(), color=CIRCLE_COLOR, thickness=2)  # Drawing a circle
        print(c)  # Output circle parameters (centre coordinates, radius, intensity)
```

- Runs through each detected circle, calls `draw_circle()` Draw a red circle (line width 2) on the image.
- Printed detailed information on the circle, for easy debugging and observation.

#### Center display image {#居中显示图像}

```python
    # Center display image
    Display.show_image(
        img,
        x=round((LCD_W - sensor.width()) / 2),
        y=round((LCD_H - sensor.height()) / 2)
    )
```

- Center offset is calculated by dividing the screen width and height by the image width and height, divided by 2.
- `Display.show_image()`: Display the image on the LCD screen, specifying the coordinates of the display position in the upper left corner.

#### Print frame rate {#打印帧率}

```python
    print(clock.fps())  # Print frame rate per second
```

- `clock.fps()` Returns the frame rate (frames per second) from the previous frame to the current frame, for performance monitoring.

## 4. Example code {#4示例代码}

```
import cv2
import numpy as np

# Camera configuration parameters
SENSOR_W, SENSOR_H = 1280, 960  # Camera capture resolution (native)
FRAME_W, FRAME_H = 320, 240     # Actual output frame size

# Turn on Camera 1 and set the resolution
cap = cv2.VideoCapture(1)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, SENSOR_W)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, SENSOR_H)

# Check if the camera is successfully turned on
if not cap.isOpened():
    print(f"无法打开摄像头1(分辨率{SENSOR_W}x{SENSOR_H})！请检查设备连接。")
    exit()

print(f"摄像头设置: 采集 {SENSOR_W}x{SENSOR_H} → 处理 {FRAME_W}x{FRAME_H}")


# Scale ratio calculation (for adjustment of inspection parameters)
SCALE_FACTOR = max(SENSOR_W/FRAME_W, SENSOR_H/FRAME_H)

while True:
    # Capture high resolution frames
    ret, frame_high_res = cap.read()
    if not ret:
        print("无法获取帧，退出中...")
        break
    
    # Scale to Process Size
    frame = cv2.resize(frame_high_res, (FRAME_W, FRAME_H))
    
    # Convert to grayscale image
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    
    # Gaussian blur
    blurred = cv2.GaussianBlur(gray, (9, 9), 2)
    
    # Auto-adaptive parameter calculation (adjusted according to scale ratio)
    min_dist_scaled = max(20, int(50 / SCALE_FACTOR))
    min_radius_scaled = max(5, int(10 / SCALE_FACTOR))
    max_radius_scaled = min(100, int(100 / SCALE_FACTOR))
    
    # Hof-circle test
    circles = cv2.HoughCircles(
        blurred, 
        cv2.HOUGH_GRADIENT, 
        dp=1,   # Resolution factor
        minDist=min_dist_scaled,  # Minimum distance between circles (scale adjustment)
        param1=50,   # Canny Edge Detection Threshold
        param2=30,   # Circular detection threshold (the smaller the detection, the more)
        minRadius=min_radius_scaled, # Minimum radius (scale adjustment)
        maxRadius=max_radius_scaled   # Maximum radius (scale adjustment)
    )
    
    # Drawing the detected circle
    if circles is not None:
        circles = np.uint16(np.around(circles))
        for circle in circles[0, :]:
            # Converting coordinates back to high resolution coordinate systems
            x_high_res = int(circle[0] * SCALE_FACTOR)
            y_high_res = int(circle[1] * SCALE_FACTOR)
            radius_high_res = int(circle[2] * SCALE_FACTOR)
            
            # Drawing on high-resolution frames
            cv2.circle(frame_high_res, 
                      (x_high_res, y_high_res), 
                      radius_high_res, 
                      (0, 255, 0), 3)
            # Drawing a Circle
            cv2.circle(frame_high_res, 
                      (x_high_res, y_high_res), 
                      3, 
                      (0, 0, 255), 5)
    
    # Add resolution information to high-resolution frames
    cv2.putText(frame_high_res, 
               f"Sensor: {SENSOR_W}x{SENSOR_H} | Display: {FRAME_W}x{FRAME_H}",
               (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (0, 0, 255), 2)
    
    # Display high resolution results
    cv2.imshow('Real-time Circle Detection', frame_high_res)
    
    # Press 'q' to exit
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release of resources
cap.release()
cv2.destroyAllWindows()
```



## 5. Expected results {#5实验结果}

After running the code, the detected circle can be displayed on the display in real time.

