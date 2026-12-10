---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Face detection

## 1. Objective {#1实验目的}

Learn how to use the camera for face detection.

## 2. Core code {#2核心代码}

1. **Class definition and initialization**：
   - `FaceDetectionApp` Succession from `AIBase` The model load and basic inference functions.
   - Initialization parameters include model path, input dimensions, anchor data, confidence threshold, NMS threshold, etc.
   - `Ai2d` The example is used for image preprocessing (fill and scale) and configured for uint8 type data in NCHW format.
2. **Preprocessing configuration**：
   - `config_preprocess` The method uses the calculation of fill parameters to maintain the image ratio and avoid distortion. `pad` Fill the black margins, `resize` Scale the image to the model input size.
   - `get_padding_param` Calculate the top and bottom margins of the fill to ensure that the image is centered.
3. **Model inference and Postprocessing**：
   - `postprocess` Call `aidemo.face_det_post_process` Processing the model output, applying confidence filtering and NMS, returning the test results.
   - Post-processing converts the relative coordinates of the model output to the original image size, taking into account fill and scaling in pre-processing.
4. **Mapping of results**：
   - `draw_result` The detection frame coordinates are changed from the original image size (`rgb888p_size` The 1990s `display_size`(1) The content of the website is provided in a format that is compatible with the Internet browsers and the Internet browsers of the users.
   - Use `PipeLine` of `osd_img` Draw a rectangular box on the screen, blue in color and 2 pixels wide.
5. **Mainstream**：
   - Initialization of display mode and image size, loading model and anchor data.
   - Creation `PipeLine` The example processes image streams, loops frame data, performs inference and plotting.
   - Exception handling and resource release ensures stable program exit.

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
import aidemo

# Custom face detection class, inherited from AIBase
class FaceDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, anchors, confidence_threshold=0.5, nms_threshold=0.2, rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)  # Calling the constructor function of a base class
        self.kmodel_path = kmodel_path  # Model file path
        self.model_input_size = model_input_size  # Model input resolution
        self.confidence_threshold = confidence_threshold  # Confidence threshold
        self.nms_threshold = nms_threshold  # NMS (non-maximum suppression) threshold
        self.anchors = anchors  # Anchor data for target detection
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]  # The sensor gives AI the image resolution and aligns the width to 16
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]  # Display resolution and align width 16
        self.debug_mode = debug_mode  # Whether to enable debugging mode
        self.ai2d = Ai2d(debug_mode)  # Ai2d instances for model preprocessing
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)  # Set input and output formats and types for Ai2d

    # Configure pre-processing operations, use the pad and reze, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):  # 计时器，如果debug_mode大于0则开启
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size  # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            top, bottom, left, right = self.get_padding_param()  # Get the padding parameter
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [104, 117, 123])  # Fill Edge
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)  # Scaling an image
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])  # Build Pre-treatment Process

    # Customize the postprocessing of the current task. Results is a list of array outputs from the model, here using the face_det_post_process interface of the aidemo library.
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            post_ret = aidemo.face_det_post_process(self.confidence_threshold, self.nms_threshold, self.model_input_size[1], self.anchors, self.rgb888p_size, results)
            if len(post_ret) == 0:
                return post_ret
            else:
                return post_ret[0]

    # Drawing the test results on the screen
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            if dets:
                pl.osd_img.clear()  # Clear OSD image
                for det in dets:
                    # Converting the coordinates of the inspection frame to the coordinates in display resolution
                    x, y, w, h = map(lambda x: int(round(x, 0)), det[:4])
                    x = x * self.display_size[0] // self.rgb888p_size[0]
                    y = y * self.display_size[1] // self.rgb888p_size[1]
                    w = w * self.display_size[0] // self.rgb888p_size[0]
                    h = h * self.display_size[1] // self.rgb888p_size[1]
                    pl.osd_img.draw_rectangle(x, y, w, h, color=(255, 255, 0, 255), thickness=2)  # Drawing a Rectangle Box
            else:
                pl.osd_img.clear()

    # Get the padding parameter
    def get_padding_param(self):
        dst_w = self.model_input_size[0]  # Model input width
        dst_h = self.model_input_size[1]  # Model input height
        ratio_w = dst_w / self.rgb888p_size[0]  # Width scale ratio
        ratio_h = dst_h / self.rgb888p_size[1]  # High scale ratio
        ratio = min(ratio_w, ratio_h)  # Take a smaller scale
        new_w = int(ratio * self.rgb888p_size[0])  # New width
        new_h = int(ratio * self.rgb888p_size[1])  # New Heights
        dw = (dst_w - new_w) / 2  # Width difference
        dh = (dst_h - new_h) / 2  # Altitude difference
        top = int(round(0))
        bottom = int(round(dh * 2 + 0.1))
        left = int(round(0))
        right = int(round(dw * 2 - 0.1))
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
    kmodel_path = "/sdcard/examples/kmodel/face_detection_320.kmodel"
    # Other parameters
    confidence_threshold = 0.5
    nms_threshold = 0.2
    anchor_len = 4200
    det_dim = 4
    anchors_path = "/sdcard/examples/utils/prior_data_320.bin"
    anchors = np.fromfile(anchors_path, dtype=np.float)
    anchors = anchors.reshape((anchor_len, det_dim))

    # Initialized PipeLine for image processing processes
    pl = PipeLine(rgb888p_size=rgb888p_size, display_size=display_size, display_mode=display_mode)
    pl.create()  # Create a PipeLine instance
    # Initializing Custom Face Detection Instances
    face_det = FaceDetectionApp(kmodel_path, model_input_size=[320, 320], anchors=anchors, confidence_threshold=confidence_threshold, nms_threshold=nms_threshold, rgb888p_size=rgb888p_size, display_size=display_size, debug_mode=0)
    face_det.config_preprocess()  # Configuration Preprocessing

    try:
        while True:
            os.exitpoint()                      # Check for exit signals
            with ScopedTiming("total",1):
                img = pl.get_frame()            # Get current frame data
                res = face_det.run(img)         # Inference of the current frame
                face_det.draw_result(pl, res)   # Drawing results
                pl.show_image()                 # Displaying results
                gc.collect()                    # Garbage recycling
    except Exception as e:
        sys.print_exception(e)                  # Print exception information
    finally:
        face_det.deinit()                       # Antiinitialization
        pl.destroy()                            # Destroy PipeLine instances
```

## 4. Expected results {#4实验结果}

![face_detect](../../../../../../../docs/CanaanK230/part14/part2/${images}/face_detect.jpg)

After executing the code, the result of the face detection can be seen on the display screen.

![image-20250423171607912](../../../../../../../docs/CanaanK230/part14/part2/${images}/image-20250423171607912.png)
