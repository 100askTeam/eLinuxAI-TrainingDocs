---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Palm detection

## 1. Learning objective {#1学习目的}

Learn to perform hand detection on camera images.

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

# Custom palm detection class, inherited from AIBase
class HandDetectionApp(AIBase):
    def __init__(self, kmodel_path, model_input_size, labels, anchors, confidence_threshold=0.2, nms_threshold=0.5, nms_option=False, strides=[8,16,32], rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)  # Calls the constructor function of the base class, initializes the model file path, model input resolution, RGB image resolution and debugging mode
        self.kmodel_path = kmodel_path  # Model file path
        self.model_input_size = model_input_size  # Model input resolution
        self.labels = labels  # Category tag list for model output
        self.anchors = anchors  # List of anchor point sizes for target detection
        self.strides = strides  # Sample multipliers under features
        self.confidence_threshold = confidence_threshold  # Confidence threshold, used to filter low confidence test results
        self.nms_threshold = nms_threshold  # NMS (non-maximum suppression) threshold, for detection boxes to remove overlap
        self.nms_option = nms_option  # NMS options that may affect the specific implementation of NMS
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]  # sensor gives AI image resolution, aligned to the nearest 16 times
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]  # Display resolution, aligned to the nearest multiple of 16
        self.debug_mode = debug_mode  # Debugging mode for outputting debugging information
        self.ai2d = Ai2d(debug_mode)  # Exempt Ai2d class for model preprocessing
        # Sets the input and output format and type for Ai2d, here using NCHW format and data type uint8
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)

    # Configure preprocessing operations, here using pad and resize
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):  # 使用ScopedTiming装饰器来测量预处理配置的时间
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            # Calculate the padding parameter and apply the pad operation to ensure that the input image size matches the model input size
            top, bottom, left, right = self.get_padding_param()
            self.ai2d.pad([0, 0, 0, 0, top, bottom, left, right], 0, [0, 0, 0])
            # Resize operation using bilinear insertion to adjust image size to fit model input requirements
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            # Build Pre-treatment Process
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Customize the post-processing of the current task for processing the model output results
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):  # 使用ScopedTiming装饰器来测量后处理的时间
            # Post-processing using functions from the aicube library to obtain the final test results
            dets = aicube.anchorbasedet_post_process(results[0], results[1], results[2], self.model_input_size, self.rgb888p_size, self.strides, len(self.labels), self.confidence_threshold, self.nms_threshold, self.anchors, self.nms_option)
            return dets

    # Drawing the test results on the screen
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):  # 使用ScopedTiming装饰器来测量绘制结果的时间
            if dets:  # If there is a test result
                pl.osd_img.clear()  # Clear old content on the screen
                for det_box in dets:  # Go through each test box
                    # Based on the model output, calculate pixel coordinates of the detection frame and resize to fit display resolution
                    x1, y1, x2, y2 = det_box[2], det_box[3], det_box[4], det_box[5]
                    w = float(x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                    h = float(y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                    x1 = int(x1 * self.display_size[0] // self.rgb888p_size[0])
                    y1 = int(y1 * self.display_size[1] // self.rgb888p_size[1])
                    x2 = int(x2 * self.display_size[0] // self.rgb888p_size[0])
                    y2 = int(y2 * self.display_size[1] // self.rgb888p_size[1])
                    # Filter out detection boxes that are too small or inappropriately positioned
                    if (h < (0.1 * self.display_size[0])):
                        continue
                    if (w < (0.25 * self.display_size[0]) and ((x1 < (0.03 * self.display_size[0])) or (x2 > (0.97 * self.display_size[0])))):
                        continue
                    if (w < (0.15 * self.display_size[0]) and ((x1 < (0.01 * self.display_size[0])) or (x2 > (0.99 * self.display_size[0])))):
                        continue
                    # Drawing Rectangle Boxes and Category Labels
                    pl.osd_img.draw_rectangle(x1, y1, int(w), int(h), color=(255, 0, 255, 0), thickness=2)
                    pl.osd_img.draw_string_advanced(x1, y1-50,32, " " + self.labels[det_box[0]] + " " + str(round(det_box[1], 2)), color=(255, 0, 255, 0))
            else:
                pl.osd_img.clear()  # Clear screen if no test results

    # Calculates the padding parameter to ensure that the input image size matches the model input size
    def get_padding_param(self):
        # Calculating the proportion factor based on target width and height
        dst_w = self.model_input_size[0]
        dst_h = self.model_input_size[1]
        input_width = self.rgb888p_size[0]
        input_high = self.rgb888p_size[1]
        ratio_w = dst_w / input_width
        ratio_h = dst_h / input_high
        # Select smaller scale factors to ensure image content integrity
        if ratio_w < ratio_h:
            ratio = ratio_w
        else:
            ratio = ratio_h
        # Calculate new width and height
        new_w = int(ratio * input_width)
        new_h = int(ratio * input_high)
        # Calculate the difference between width and height and determine the position of padding
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = int(round(dh - 0.1))
        bottom = int(round(dh + 0.1))
        left = int(round(dw - 0.1))
        right = int(round(dw + 0.1))
        return top, bottom, left, right

if __name__=="__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    # k230 remains unchanged, k230d can be adjusted to [640,360]
    rgb888p_size = [1920, 1080]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640, 480]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/hand_det.kmodel"
    # Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.5
    labels = ["hand"]
    anchors = [26,27, 53,52, 75,71, 80,99, 106,82, 99,134, 140,113, 161,172, 245,276]   #Anchor settings

    # Initialized PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    # Initializing Custom Palm Detection Examples
    hand_det=HandDetectionApp(kmodel_path,model_input_size=[512,512],labels=labels,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,nms_option=False,strides=[8,16,32],rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    hand_det.config_preprocess()
    try:
        while True:
            os.exitpoint()                              # Check for exit signals
            with ScopedTiming("total",1):
                img=pl.get_frame()                      # Get current frame data
                res=hand_det.run(img)                   # Inference of the current frame
                hand_det.draw_result(pl,res)            # Drawing results to PipeLine OSD image
                pl.show_image()                         # Displaying the current drawing results
                gc.collect()                            # Garbage recycling
    except Exception as e:
        sys.print_exception(e)
    finally:
        hand_det.deinit()                               # Antiinitialization
        pl.destroy()                                    # Destroy PipeLine instances
```



## 3. Expected results {#3实验结果}

The results of the hand-test performed by the running program are as follows:

![image-20250423175609874](../../../../../../../docs/CanaanK230/part14/part3/${images}/image-20250423175609874.png)
