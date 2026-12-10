---
sidebar_position: 11
exclude_boards: [AIMaix]
---
# Read touch input

Hardware requirements:

- MIPI screen
- CanMV Development Board

Before you start, make sure to connect the MIPI screen and the CanMV development board.

![image-20250423141935833](../../../../../../docs/CanaanK230/part9/${images}/image-20250423141935833.png)

## 1. Objective {#1实验目的}

Learn to read capacitive touch screen data.



## 2. Function description {#2函数讲解}

**Constructive function**

```
# when index is 0
touch = TOUCH(index, type = TOUCH.TYPE_CST328, rotate = -1)

# when index is 1
touch = TOUCH(index, type = TOUCH.TYPE_CST328, rotate = -1, range_x = -1, range_y = -1, i2c : I2C = None, slave_addr = None, rst : Pin = None, int : Pin = None)
```

**Parameters**

- `index`: `TOUCH` Equipment No., as `0` When using the system-in-built touch, it is indicated as `1` When, indicate use `CanMV` Proprietary Touch Drive
- `type`: Touch drive type, specific definition reference [Touch type](https://www.kendryte.com/k230_canmv/zh/main/zh/api/machine/K230_CanMV_TOUCH模块API手册.html#id6)
- `rotate`: Rotation of the panel output coordinates with the screen coordinates, range &#91;0-3&#93;, specific definition reference [Coordinate rotation](https://www.kendryte.com/k230_canmv/zh/main/zh/api/machine/K230_CanMV_TOUCH模块API手册.html#id5)。
- `range_x`: `index=1` Effective when touching the maximum width of the output coordinates
- `range_y`: `index=1` Effective when touching the maximum height of the output coordinates
- `i2c`: `index=1` Effective when touched `I2C` Bus object
- `slave_addr`: `index=1` When valid, touch chip from machine address, optional parameter, not passed to use driver default
- `rst`: `index=1` When active, touch the reposition pin object
- `int`: `index=1` Effective when touch interrupt pin object, currently not supported

**`read` Methods**

```
TOUCH.read([count])
```

Get touch data.

**Parameters**

- `count`: Maximum number of touch points to be read, range &#91;0:10&#93;, default 0, meaning all touch points are read.

**Return value**

Returns touchpoint data, type is subset `([tp[, tp...]])` Each of which `tp` One. `touch_info` Examples of the type.

**`deinit` Methods**

```
TOUCH.deinit()
```

Free up TOUCH resources.

**Parameters**

No

**Return value**

No

**3. TOUCH_INFO class**

The TOUCH_INFO class is used to store touchpoint information, which users can access through the associated read-only attribute.

- `event`: Event code, specific reference [Touch event](https://www.kendryte.com/k230_canmv/zh/main/zh/api/machine/K230_CanMV_TOUCH模块API手册.html#id4)。
- `track_id`: Touch ID, for multi-touch.
- `width`: Contact width.
- `x`: The x coordinate of the contact.
- `y`: The y coordinate of the contact.
- `timestamp`: Touchpoint time stamp.

**Touch event**

- `EVENT_NONE` No events.
- `EVENT_UP`: Touch and press to lift.
- `EVENT_DOWN`: Touch to start.
- `EVENT_MOVE`: Touch and press to move.

**Coordinate rotation**

- `ROTATE_0`: Coordinates do not rotate.
- `ROTATE_90`: Rotate coordinates by 90 degrees.
- `ROTATE_180`: Rotate coordinates by 180 degrees.
- `ROTATE_270`: Coordinates rotated 270 degrees.

**Touch type**

- `TYPE_CST328`: `CanMV` Proprietary touch drive
- `TYPE_CST226SE`: `CanMV` Proprietary touch drive
- `TYPE_GT911`: `CanMV` Proprietary touch drive



## 3. Example code {#3示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
from machine import TOUCH
import time

# Create an instance of the TOUCH class using device number 0
touch_panel = TOUCH(0)

# Maximum number of touch points per print (typically touch screens support up to 5 touch points)
MAX_TOUCH_POINTS = 5

while True:
    # Read touch data (returns a metaset containing multiple touch points)
    touch_points = touch_panel.read()

    if touch_points:
        print("检测到触摸事件")

        # Passing through each touch point, printing only coordinate information
        for point in touch_points[:MAX_TOUCH_POINTS]:
            print("x = {}, y = {}".format(point.x, point.y))

    time.sleep_ms(50)
```

## 4. Expected results {#4实验结果}

After running the program, the printed coordinate information can be seen in the terminal after a touch screen is clicked by hand.

![image-20250423143057314](../../../../../../docs/CanaanK230/part9/${images}/image-20250423143057314.png)