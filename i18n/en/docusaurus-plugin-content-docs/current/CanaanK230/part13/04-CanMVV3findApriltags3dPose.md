---
sidebar_position: 4
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# AprilTag pose estimation

## 1. Objective {#1实验目的}

Identification of AprilTag and output of stance information (Tx, Ty, Tz, Rx, Ry, Rz), i.e. displacement and rotation angle.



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
import time, math, os, gc, sys

from media.sensor import *
from media.display import *
from media.media import *

# Note! Unlike find_qrcodes, the find_apriltags method does not require distortion correction of the image during detection.

# What are the differences between the different Tag families? For example, TAG16H5 is a 4x4 square tag,
# So it can be detected at a much longer distance. And TAG36H11 is a 6x6 tag,
# It is more difficult to identify but more reliable. Lower H values (such as H5 versus H11) mean higher error rates.
# Therefore, unless you have special requirements, the default is TAG36H11.

# The AprilTags library outputs position information when it detects a tag, including x/y/z pan and rotation.
# The units of displacement are non-systematic (conversions are required according to the practical situation), and the units of rotation are arc degrees, which can be converted into angles.
# The program will convert it to angles for output.

# f_x is the horizontal focal length of the camera, calculated as: lens focal length ÷ horizontal sensor size × image width (pixels)
# f_y is the vertical focal length of the camera, calculated as: lens focal length ÷ vertical size of sensor × image height (pixels)
# The following parameters apply to the OV7725 camera with a 2.8mm lens.

# c_x and c_y are pixel coordinates of the image center, usually set to half the image width and height.

DETECT_WIDTH = 320    # Image width
DETECT_HEIGHT = 240   # Image height

f_x = (2.8 / 3.984) * DETECT_WIDTH    # Horizontal focal length
f_y = (2.8 / 2.952) * DETECT_HEIGHT   # Vertical focal length
c_x = DETECT_WIDTH * 0.5              # Image Center X Coordinates
c_y = DETECT_HEIGHT * 0.5             # Image Center Y Coordinate

def degrees(radians):
    return (180 * radians) / math.pi  # Arc angle

sensor = None

try:
    # Building Sensor Objects
    sensor = Sensor(width = DETECT_WIDTH, height = DETECT_HEIGHT)
    sensor.reset()  # Repositioning camera

    # Optional: image and Flip Settings
    # sensor.set_hmirror(False)  # Set horizontal image
    # sensor.set_vflip(False)    # Set vertical flip

    sensor.set_framesize(width = DETECT_WIDTH, height = DETECT_HEIGHT)  # Set Output Image Size
    sensor.set_pixformat(Sensor.RGB565)  # Set image format to RGB565

    # Initialized LCD display (default use ST7701)
    Display.init(Display.ST7701, width=640, height=480, to_ide=True)

    # If you use HDMI, please unnote any of the following configurations (and note the LCD section)
    # HDMI output (VGA mode)
    # Display.init(Display.LT9611, width = 640, height = 480, to_ide = True)

    # HDMI output (1080P mode)
    # Display.init(Display.LT9611, width = 1920, height = 1080, to_ide = True)

    # Initialized Media Manager
    MediaManager.init()

    # Start camera capture
    sensor.run()

    fps = time.clock()  # Initialization frame rate counter

    while True:
        fps.tick()  # Startup frame rate timing

        os.exitpoint()  # Check exit points (CanMV specific, for debugging or script management)
        img = sensor.snapshot()  # Shoot the current image

        # AprilTag detection, default use of TAG36H11 family
        for tag in img.find_apriltags(fx=f_x, fy=f_y, cx=c_x, cy=c_y):
            # Drawing the detection box
            img.draw_rectangle([v for v in tag.rect()], color=(255, 0, 0))
            # Drawing a cross in the center
            img.draw_cross(tag.cx(), tag.cy(), color=(0, 255, 0))

            print_args = (
                tag.x_translation(), tag.y_translation(), tag.z_translation(),
                degrees(tag.x_rotation()), degrees(tag.y_rotation()), degrees(tag.z_rotation())
            )

            # Output label gesture information
            print("Tx: %f, Ty %f, Tz %f, Rx %f, Ry %f, Rz %f" % print_args)

        # Image displayed to the center of the screen
        Display.show_image(
            img,
            x=round((480 - sensor.width()) / 2),
            y=round((360 - sensor.height()) / 2)
        )

        gc.collect()  # Enforce junk recovery (freeing memory)
        print(fps.fps())  # Output current frame rate

except KeyboardInterrupt as e:
    print(f"用户主动中断程序")
except BaseException as e:
    print(f"发生异常: '{e}'")
finally:
    # Stop the camera.
    if isinstance(sensor, Sensor):
        sensor.stop()

    # Release the display
    Display.deinit()

    # Set exit point and hibernate for a period of time (for system switching)
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # Freeing up media resources
    MediaManager.deinit()
```

## 3. Expected results {#3实验结果}

After clicking on the run code, the AprilTag tag is recognized on the display screen and the gesture information of the tag is printed.