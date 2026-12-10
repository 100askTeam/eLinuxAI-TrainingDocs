---
sidebar_position: 3
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Fall detection

## 1. Objective {#1实验目的}

Use of YOLOv5n model to detect Fall and NoFall targets and visualize on screen (LCD or HDMI)



## 2. Core Code Explanation {#2核心代码讲解}

### Preprocessing {#预处理}

```
            top, bottom, left, right = self.get_padding_param()                             # Get the padding parameter
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0,0,0])               # Fill Edge
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)       # Scaling an image
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])  # Build Pre-treatment Process
```

Calculate how to scale camera images, etc. proportionally to model input sizes `[640, 640]` The padding is automatically added.

### Model inference {#模型推理}

```
                res = fall_det.run(img)  
```

### Post-processing {#后处理}

```
            dets = aicube.anchorbasedet_post_process(results[0], results[1], results[2], self.model_input_size, self.rgb888p_size, self.strides, len(self.labels), self.confidence_threshold, self.nms_threshold, self.anchors, self.nms_option)
```

This function is used to `aicube` Provides anchor-based YOLO post-processing functions, with the following main functions:

- Reduce the model raw output (usually a feature map) to bounding box coordinates and categories
- Application of confidence-level screening, NMS (non-maximum suppression)
- The return value is 1. `[cls_id, score, x1, y1, x2, y2]`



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
from libs.PipeLine import PipeLine, ScopedTiming
from libs.AIBase import AIBase
from libs.AI2D import Ai2d
import os
import ujson
from media.media import *
from time import *
import nncase_runtime as nn
import ulab.numpy as np
import time
import utime
import image
import random
import gc
import sys
import aicube

# Custom fall detection class, inherited from AIBase
class FallDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, labels, anchors, confidence_threshold=0.2, nms_threshold=0.5, nms_option=False, strides=[8,16,32], rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)  # Calling the constructor function of a base class
        self.kmodel_path = kmodel_path                      # Model file path
        self.model_input_size = model_input_size            # Model input resolution
        self.labels = labels                                # Category tags
        self.anchors = anchors                              # Anchor data for fall detection
        self.strides = strides                              # Step length setting
        self.confidence_threshold = confidence_threshold    # Confidence threshold
        self.nms_threshold = nms_threshold                  # NMS (non-maximum suppression) threshold
        self.nms_option = nms_option                        # NMS Options
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]  # The sensor gives AI the image resolution and aligns the width to 16
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]  # Display resolution and align width 16
        self.debug_mode = debug_mode                                          # Whether to enable debugging mode
        self.color = [(255,0, 0, 255), (255,0, 255, 0), (255,255,0, 0), (255,255,0, 255)]  # Colors used to draw different categories
        # Ai2d example, for implementing model preprocessing
        self.ai2d = Ai2d(debug_mode)
        # Set input and output formats and types for Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)

    # Configure pre-processing operations, use the pad and reze, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):                    # 计时器，如果debug_mode大于0则开启
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size   # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            top, bottom, left, right = self.get_padding_param()                             # Get the padding parameter
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0,0,0])               # Fill Edge
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)       # Scaling an image
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])  # Build Pre-treatment Process

    # Customize the postprocessing of the current task. Results is a list of the array of models output, here using the anchorbasedet_post_process interface of the aicube library.
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            dets = aicube.anchorbasedet_post_process(results[0], results[1], results[2], self.model_input_size, self.rgb888p_size, self.strides, len(self.labels), self.confidence_threshold, self.nms_threshold, self.anchors, self.nms_option)
            return dets

    # Drawing the test results on the screen
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            if dets:
                pl.osd_img.clear()  # Clear OSD image
                for det_box in dets:
                    # Calculating coordinates at display resolution
                    x1, y1, x2, y2 = det_box[2], det_box[3], det_box[4], det_box[5]
                    w = (x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                    h = (y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                    x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                    y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                    x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                    y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])
                    # Drawing Rectangle Boxes and Category Labels
                    pl.osd_img.draw_rectangle(x1, y1, int(w), int(h), color=self.color[det_box[0]], thickness=2)
                    pl.osd_img.draw_string_advanced(x1, y1-50, 32," " + self.labels[det_box[0]] + " " + str(round(det_box[1],2)), color=self.color[det_box[0]])
            else:
                pl.osd_img.clear()

    # Get the padding parameter
    def get_padding_param(self):
        dst_w = self.model_input_size[0]
        dst_h = self.model_input_size[1]
        input_width = self.rgb888p_size[0]
        input_high = self.rgb888p_size[1]
        ratio_w = dst_w / input_width
        ratio_h = dst_h / input_high
        if ratio_w < ratio_h:
            ratio = ratio_w
        else:
            ratio = ratio_h
        new_w = int(ratio * input_width)
        new_h = int(ratio * input_high)
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = int(round(dh - 0.1))
        bottom = int(round(dh + 0.1))
        left = int(round(dw - 0.1))
        right = int(round(dw - 0.1))
        return top, bottom, left, right

if __name__ == "__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    # k230 remains unchanged, k230d can be adjusted to [640,360]
    rgb888p_size = [1920, 1080]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640,480]
    # Set model path and other parameters
    kmodel_path = "/sdcard/examples/kmodel/yolov5n-falldown.kmodel"
    confidence_threshold = 0.3
    nms_threshold = 0.45
    labels = ["Fall","NoFall"]  # 模型输出类别名称
    anchors = [10, 13, 16, 30, 33, 23, 30, 61, 62, 45, 59, 119, 116, 90, 156, 198, 373, 326]  # Anchor settings

    # Initialized PipeLine for image processing processes
    pl = PipeLine(rgb888p_size=rgb888p_size, display_size=display_size, display_mode=display_mode)
    pl.create()
    # Initializing Custom Fall Detection Instances
    fall_det = FallDetectionApp(kmodel_path, model_input_size=[640, 640], labels=labels, anchors=anchors, confidence_threshold=confidence_threshold, nms_threshold=nms_threshold, nms_option=False, strides=[8,16,32], rgb888p_size=rgb888p_size, display_size=display_size, debug_mode=0)
    fall_det.config_preprocess()
    try:
        while True:
            os.exitpoint()                                  # Check for exit signals
            with ScopedTiming("total",1):
                img = pl.get_frame()                        # Get current frame data
                res = fall_det.run(img)                     # Inference of the current frame
                fall_det.draw_result(pl, res)               # Drawing results to PipeLine OSD image
                pl.show_image()                             # Displaying the current drawing results
                gc.collect()                                # Garbage recycling
    except Exception as e:
        sys.print_exception(e)                              # Print exception information
    finally:
        fall_det.deinit()                                   # Antiinitialization
        pl.destroy()                                        # Destroy PipeLine instances
```



## 4. Expected results {#4实验结果}

![people(180)](../../../../../../../docs/CanaanK230/part14/part1/${images}/people(180).jpg)

After clicking on the run code, the fall detection results can be seen on the display screen.

![image-20250423171045731](../../../../../../../docs/CanaanK230/part14/part1/${images}/image-20250423171045731.png)
