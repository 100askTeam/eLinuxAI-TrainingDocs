---
sidebar_position: 2
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Body keypoint detection

## 1. Objective {#1实验目的}

Learn to detect key points in the human body in the camera shot and draw hints.

## 2. Core code {#2核心代码}

### Image acquisition {#图像获取}

```
pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
img = pl.get_frame()  # Get an image frame for the next model
```

Use `PipeLine` The class obtains a frame of an image from the Camera.

The image format is usually RGB888 planar, i.e. three channels of data are stored independently (C, H, W).

### Image preprocessing {#图像预处理}

```
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

use `Ai2D` Doing on the image **Padding + Resize** And let it adapt to the model input. `[320, 320]`。

Maintain the vertical and horizontal ratio of the scale, fill the remaining area (letterbox padding) to prevent distortion.

Convert format to `NCHW` The uint8 type is used to convert the data to a string.

### Model inference {#模型推理}

```
                res=person_kp.run(img)
```

Succession from `AIBase` This function is called the "Controller" function.

1. Submit RGB images to Ai2D processing
2. Inference model `.kmodel`
3. Get the result (e.g. output shape is `[1, 6, 56, 56]` Form)

### Post-processing {#后处理}

```
            results = aidemo.person_kp_postprocess(results[0],[self.rgb888p_size[1],self.rgb888p_size[0]],self.model_input_size,self.confidence_threshold,self.nms_threshold)
```

Extract each from the model output `关键点位置 (x, y)` and `置信度 score`

Implement NMS (non-maximum suppression) to retain optimum human target

Reverse transform keypoints to the original coordinate system (remove padding scale effect)

The result format is as follows:

```
res[0] = 每个人的边界框信息
res[1] = 每个人的 17 个关键点信息，每个为 [x, y, score]
```

### Drawing display {#绘图显示}

```
                person_kp.draw_result(pl,res)
```

Goals for every person:

1. Drawing the key points (circle points)
2. According to `SKELETON` Definition, connecting skeletal lines (segments)

Drawing using the osd_img interface (On Screen Display)

For example:

```
pl.osd_img.draw_circle(x, y, 半径, 颜色, 线宽)
pl.osd_img.draw_line(x1, y1, x2, y2, 颜色, 线宽)
```



## 3. Example code {#3示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台:DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
from libs.PipeLine import PipeLine, ScopedTiming # Image Acquisition and Processing Pipeline Module
from libs.AIBase import AIBase                  # Basic classes of AI inference
from libs.AI2D import Ai2d                      # Image preprocessing module
import os
import ujson
from media.media import *                       # Media module, image frame acquisition, etc.
from time import *
import nncase_runtime as nn                     # nncase Logical Run Library
import ulab.numpy as np                         # numpy support provided by Ulab (lightweight)
import time
import utime
import image
import random
import gc
import sys
import aidemo                                 # Toolkit containing critical point post-processing

# Customized Critical Point Detection Classes
class PersonKeyPointApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,confidence_threshold=0.2,nms_threshold=0.5,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        # Model input resolution
        self.model_input_size=model_input_size
        # Confidence threshold setting
        self.confidence_threshold=confidence_threshold
        # nms threshold setting
        self.nms_threshold=nms_threshold
        # sensor gives AI image resolution
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Display resolution
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        #Bone information
        self.SKELETON = [(16, 14),(14, 12),(17, 15),(15, 13),(12, 13),(6,  12),(7,  13),(6,  7),(6,  8),(7,  9),(8,  10),(9,  11),(2,  3),(1,  2),(1,  3),(2,  4),(3,  5),(4,  6),(5,  7)]
        #Body colour
        self.LIMB_COLORS = [(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 255, 51,  255),(255, 255, 51,  255),(255, 255, 51,  255),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0)]
        #Key point colors, 17 in total
        self.KPS_COLORS = [(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 0,   255, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 255, 128, 0),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255),(255, 51,  153, 255)]

        # Ai2d example, for implementing model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set Ai2d data format to NCHW and data type to uint8
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    # Configure pre-processing operations, use the pad and reze, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializes the ai2d preprocessing configuration. By default, the sensor gives the AI size. You can modify the input size by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top,bottom,left,right=self.get_padding_param()
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [0,0,0])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Customize post-processing of current jobs
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            # The person_kp_postprocess interface of the aidemo library is used here.
            results = aidemo.person_kp_postprocess(results[0],[self.rgb888p_size[1],self.rgb888p_size[0]],self.model_input_size,self.confidence_threshold,self.nms_threshold)
            return results

    #Drawing results, drawing critical body points
    def draw_result(self,pl,res):
        with ScopedTiming("display_draw",self.debug_mode >0):
            if res[0]:
                pl.osd_img.clear()
                kpses = res[1]
                for i in range(len(res[0])):
                    for k in range(17+2):
                        if (k < 17):
                            kps_x,kps_y,kps_s = round(kpses[i][k][0]),round(kpses[i][k][1]),kpses[i][k][2]
                            kps_x1 = int(float(kps_x) * self.display_size[0] // self.rgb888p_size[0])
                            kps_y1 = int(float(kps_y) * self.display_size[1] // self.rgb888p_size[1])
                            if (kps_s > 0):
                                pl.osd_img.draw_circle(kps_x1,kps_y1,5,self.KPS_COLORS[k],4)
                        ske = self.SKELETON[k]
                        pos1_x,pos1_y= round(kpses[i][ske[0]-1][0]),round(kpses[i][ske[0]-1][1])
                        pos1_x_ = int(float(pos1_x) * self.display_size[0] // self.rgb888p_size[0])
                        pos1_y_ = int(float(pos1_y) * self.display_size[1] // self.rgb888p_size[1])

                        pos2_x,pos2_y = round(kpses[i][(ske[1] -1)][0]),round(kpses[i][(ske[1] -1)][1])
                        pos2_x_ = int(float(pos2_x) * self.display_size[0] // self.rgb888p_size[0])
                        pos2_y_ = int(float(pos2_y) * self.display_size[1] // self.rgb888p_size[1])

                        pos1_s,pos2_s = kpses[i][(ske[0] -1)][2],kpses[i][(ske[1] -1)][2]
                        if (pos1_s > 0.0 and pos2_s >0.0):
                            pl.osd_img.draw_line(pos1_x_,pos1_y_,pos2_x_,pos2_y_,self.LIMB_COLORS[k],4)
                    gc.collect()
            else:
                pl.osd_img.clear()

    # Calculating the padding parameter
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
        new_w = (int)(ratio * input_width)
        new_h = (int)(ratio * input_high)
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = int(round(dh - 0.1))
        bottom = int(round(dh + 0.1))
        left = int(round(dw - 0.1))
        right = int(round(dw - 0.1))
        return  top, bottom, left, right

if __name__=="__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    # k230 remains unchanged, k230d can be adjusted to [640,360]
    rgb888p_size = [1920, 1080]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640,480]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/yolov8n-pose.kmodel"
    # Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.5
    # Initialized PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    # Initialization of custom body critical point detection examples
    person_kp=PersonKeyPointApp(kmodel_path,model_input_size=[320,320],confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    person_kp.config_preprocess()
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                # Get current frame data
                img=pl.get_frame()
                # Inference of the current frame
                res=person_kp.run(img)
                # Drawing results to PipeLine OSD image
                person_kp.draw_result(pl,res)
                # Displaying the current drawing results
                pl.show_image()
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        person_kp.deinit()
        pl.destroy()
```



## 4. Expected results {#4实验结果}

![person_239](../../../../../../../docs/CanaanK230/part14/part1/${images}/person_239.png)

After clicking on the code, the results of the body critical point detection can be seen on the display screen.

![image-20250423165614605](../../../../../../../docs/CanaanK230/part14/part1/${images}/image-20250423165614605.png)
