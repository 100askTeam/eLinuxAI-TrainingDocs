---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Person detection

## 1. Objective {#1实验目的}

Based on the YOLOv5n model, real-time detection of human body, image acquisition, AI preprocessing, inference, postprocessing and display are fully serialized.



## 2. Code walkthrough {#2代码解析}

### Core class analysis {#核心类解析}

`PersonDetectionApp`: Custom Human Testing Class

Succession from `AIBase` The following functions are included:

- Model initialization, loading
- Ai2d image preprocessing configuration (pad + resize)
- Post-processing of YOLO output (calls) `aicube.anchorbasedet_post_process`）
- Drawing detection boxes and labels to display

```
person_det = PersonDetectionApp(
    kmodel_path="/sdcard/examples/kmodel/person_detect_yolov5n.kmodel",
    model_input_size=[640,640],
    labels=["person"],
    anchors=[...],
    ...
)
```

### Image Acquisition and Display {#图像采集与显示}

```
pl = PipeLine(rgb888p_size=[1920, 1080], display_size=[800, 480], display_mode="lcd")
```

Image sensor initialization, frame acquisition, OSD layer drawing, image display and other functions are encapsulated.

### Image processing processes {#图像处理流程}

1. Pre-treatment: `config_preprocess()`

using `Ai2d` Uniform setting of input image format, type and size, common operations include:

- **Pad**: Fill the edges to prevent image distortion
- **Resize**: Scale to model input size (e.g. 640x640)

```
self.ai2d.pad([...])
self.ai2d.resize(...)
self.ai2d.build(...)
```

2. inference: `run()`(inherited from AIBase)

```
res = person_det.run(img)
```

Internal transfers:

- `self.preprocess(img)`
- `self.interpreter.run(...)`
- `self.postprocess(results)`

3. Reprocessing: `postprocess()`

Use `aicube.anchorbasedet_post_process()` Implements anchor-based test result conversion, returning test box information `[cls_id, score, x1, y1, x2, y2]`。

### Drawing results {#绘制结果}

Draw the detection box proportionally scaled to the OSD layer:

```
pl.osd_img.draw_rectangle(...)
pl.osd_img.draw_string_advanced(...)
```

Eliminates too small and edge-to-edge interference boxes, improving the detection experience.

### Main circuit {#主循环}

```
while True:
    img = pl.get_frame()
    res = person_det.run(img)
    person_det.draw_result(pl, res)
    pl.show_image()
    gc.collect()
```

Each frame executes the complete process:

1. Acquiring a frame
2. Image preprocessing + inference
3. Post-processing analysis
4. Drawing results
5. Display to screen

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
from libs.PipeLine import PipeLine, ScopedTiming  # Image processing pipeline (image acquisition, display) and timer
from libs.AIBase import AIBase                    # AI inference basic class (encapsulation model loading, inference, etc. basic operations)
from libs.AI2D import Ai2d                        # Image preprocessing classes (image pad, resize, etc.)
import os
import ujson                                      # Lightweight JSON library for configuration reads (not used here)
from media.media import *                         # Media library (camera image acquisition, image display, etc.)
from time import *                                # Time module (including sleep, time, etc.)
import nncase_runtime as nn                       # NNCase inference engine library for model loading and execution
import ulab.numpy as np                           # ulab library: lightweight array library compatible with numpy, suitable for resource-limited platforms such as MCUs
import time
import utime                                      # Lighter timebase (for MCU)
import image                                      # Image processing-related APIs (e.g., plotting, image information extraction, etc.)
import random                                     # Random number library (not used in this code)
import gc                                          # Garbage collection module for manual memory release
import sys
import aicube                                     # Custom aicube library, including anchor-based target detection postprocessing

# Define human detection application class, inherited from AIBase (general model inference base class)
class PersonDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, labels, anchors,
                 confidence_threshold=0.2, nms_threshold=0.5, nms_option=False,
                 strides=[8, 16, 32], rgb888p_size=[224, 224], display_size=[1920, 1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
        # Parameter saving
        self.kmodel_path = kmodel_path
        self.model_input_size = model_input_size         # Model input size (usually square, e.g. 640x640)
        self.labels = labels                             # Category tag list, e.g. ["person"]
        self.anchors = anchors                           # Anchor box parameters
        self.strides = strides                           # Step length of each layer output feature map
        self.confidence_threshold = confidence_threshold # Filtering low confidence boxes
        self.nms_threshold = nms_threshold               # IOU threshold for non-maximum suppression
        self.nms_option = nms_option                     # Whether to use NMS for optimized acceleration
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]  # Image acquisition resolution, width alignment up to 16
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]] # Display image resolution
        self.debug_mode = debug_mode

        # Creating Image Preprocessing Objects
        self.ai2d = Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)

    # Configuration of image preprocessing processes, including padding and resize policies
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            # Get the top and bottom left and right padding values
            top, bottom, left, right = self.get_padding_param()
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0, 0, 0])  # Fill with black
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)  # Scaling method
            self.ai2d.build([1, 3, ai2d_input_size[1], ai2d_input_size[0]],
                            [1, 3, self.model_input_size[1], self.model_input_size[0]])

    # Post-processing of the inference results (coordinate reversal, NMS, filtering)
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            dets = aicube.anchorbasedet_post_process(
                results[0], results[1], results[2],
                self.model_input_size, self.rgb888p_size,
                self.strides, len(self.labels),
                self.confidence_threshold, self.nms_threshold,
                self.anchors, self.nms_option
            )
            return dets

    # Drawing the test results to the screen
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            if dets:
                pl.osd_img.clear()
                for det_box in dets:
                    # Reverse unification to real coordinates
                    x1, y1, x2, y2 = det_box[2], det_box[3], det_box[4], det_box[5]
                    w = float(x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                    h = float(y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                    x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                    y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                    x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                    y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])

                    # Filter exception boxes (by borders, small boxes, etc.)
                    if (h < 0.1 * self.display_size[0]):
                        continue
                    if (w < 0.25 * self.display_size[0] and (x1 < 0.03 * self.display_size[0] or x2 > 0.97 * self.display_size[0])):
                        continue
                    if (w < 0.15 * self.display_size[0] and (x1 < 0.01 * self.display_size[0] or x2 > 0.99 * self.display_size[0])):
                        continue

                    # Drawing detection boxes and text
                    pl.osd_img.draw_rectangle(x1, y1, int(w), int(h), color=(255, 0, 255, 0), thickness=2)
                    pl.osd_img.draw_string_advanced(x1, y1 - 50, 32, " " + self.labels[det_box[0]] + " " + str(round(det_box[1], 2)), color=(255, 0, 255, 0))
            else:
                pl.osd_img.clear()

    # Calculates padding values to center the image in proportion to the model input
    def get_padding_param(self):
        dst_w, dst_h = self.model_input_size
        input_width, input_high = self.rgb888p_size
        ratio_w = dst_w / input_width
        ratio_h = dst_h / input_high
        ratio = min(ratio_w, ratio_h)
        new_w = int(ratio * input_width)
        new_h = int(ratio * input_high)
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = int(round(dh - 0.1))
        bottom = int(round(dh + 0.1))
        left = int(round(dw - 0.1))
        right = int(round(dw - 0.1))
        return top, bottom, left, right

# Master Program Entry: Initialization of the system and continuous testing
if __name__ == "__main__":
    display_mode = "lcd"  # 显示设备类型
    rgb888p_size = [1920, 1080]  # Camera capture resolution

    # Select output size according to display device
    display_size = [1920, 1080] if display_mode == "hdmi" else [640, 480]

    # Model configuration
    kmodel_path = "/sdcard/examples/kmodel/person_detect_yolov5n.kmodel"
    confidence_threshold = 0.2
    nms_threshold = 0.6
    labels = ["person"]
    anchors = [10, 13, 16, 30, 33, 23, 30, 61, 62, 45, 59, 119, 116, 90, 156, 198, 373, 326]

    # Initialized image processing pipeline
    pl = PipeLine(rgb888p_size=rgb888p_size, display_size=display_size, display_mode=display_mode)
    pl.create()

    # Initialized Human Body Inspection Applications
    person_det = PersonDetectionApp(
        kmodel_path,
        model_input_size=[640, 640],
        labels=labels,
        anchors=anchors,
        confidence_threshold=confidence_threshold,
        nms_threshold=nms_threshold,
        nms_option=False,
        strides=[8, 16, 32],
        rgb888p_size=rgb888p_size,
        display_size=display_size,
        debug_mode=0
    )
    person_det.config_preprocess()

    try:
        while True:
            os.exitpoint()  # Checking for exit loops
            with ScopedTiming("total", 1):
                img = pl.get_frame()              # Obtaining an image frame
                res = person_det.run(img)         # Executive inference
                person_det.draw_result(pl, res)   # Drawing the test results
                pl.show_image()                   # Refresh the display
                gc.collect()                      # Free up unusable memory
    except Exception as e:
        sys.print_exception(e)                   # Print exception stack
    finally:
        person_det.deinit()                      # Release model resources
        pl.destroy()                             # Destruction of image processing pipelines
```



## 4. Expected results {#4实验结果}

![person_274](../../../../../../../docs/CanaanK230/part14/part1/${images}/person_274.png)

After executing the code, the result of the puppet detection can be seen on the display screen.

![image-20250423165257731](../../../../../../../docs/CanaanK230/part14/part1/${images}/image-20250423165257731.png)