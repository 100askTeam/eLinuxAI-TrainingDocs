---
sidebar_position: 2
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# YOLOv8 object segmentation

## 1. Objective {#1实验目的}

Learning to perform yolov8 target splitting of camera images.



## 2. How it works {#2实验原理}

YOLOv8 excels not only in object detection tasks, but also in instance segmentation. The goal of the instance segmentation task is to segment each object instance in an image at the pixel level, which requires the model not only to identify the object's type and location (such as target detection), but also to accurately mark out the contours and areas of the object (i.e. segmentation).

YOLOv8 shows excellent performance in target splitting tasks through improved network architecture and technology. The principle of YOLOv8 target splitting is described in detail below.

1. **Network architecture improvements**

Target partitioning in YOLOv8 is based on YOLO and enhanced by combining target detection and semantic partitioning features. Target partitioning is achieved mainly through improved neural network structure and decoding strategy.

- **Backbone:** Like YOLOv8, the target segmentation part of YOLOv8 also uses an efficient core network (such as CSPDarknet) for feature extraction.
- **Neck network:** Target segmentation in YOLOv8 uses techniques such as FPN (Feature Pyramid Networks) and PAN (Path Aggregation Network) for multidimensional feature fusion in the neck section, ensuring that the network can simultaneously focus on targets of different sizes. This is particularly important for segmentation accuracy, especially when dealing with objects of different sizes, which allows better detection and segmentation of boundary regions.

2. **Segmentation Head**

YOLOv8 introduces an additional Segmentation Head in target segmentation, which works in parallel with the target detection head and is dedicated to pixel-level segmentation tasks.Specifically, the Segmentation Head is used to predict segment masks pixel by pixel by using rollover operations, i.e., for each detected object instance, the network outputs a binary mask map.

- **Mask generation:** The split head classifies each pixel of the object by pixel-level rollover operations to determine whether the pixel belongs to the currently detected object. The final output is a mask map of the same size as the input image, in which the region of each object instance is marked 1 and the other regions are marked 0.

3. **Multi-task learning**

YOLOv8 uses multitasking learning to simultaneously test and divide objectives. For each object detected, the network not only exports the location, type and confidence of the boundary frame (bunding box), but also generates a pixel-level partition mask. This multitasking learning enhances the network ' s learning capability, enabling it to optimize detection and partitioning tasks while a single training process.

4. **Border box returns combined with split masks**

YOLOv8 combines the return of boundary frames (bunding box partition) with the target split mask. When the network detects an object example, it predicts the boundary frame of the object and creates a partitioned mask for each instance. This mask is not just a binary map within the boundary frame, but it precisely maps the contours of the object. In this way, YOLOv8 not only identifies the location of the object but also accurately divides its shape.

- **Border box return**: Boundary frame parameters (center coordinates, width and height) of the network projection object.
- **Split mask prediction**: The network generates a split mask for each instance of the object by returning the mask.

5. **Non-maximum suppression (NMS)**

In the YOLOV8 target split, as in the target detection task, non-maximum suppression (NMS) is used to remove redundant detection results. For each detected object instance, NMS filters overlapping frames based on the predicted confidence value, leaving only high-confidence and non-overlapping prediction frames.

6. **Training and loss functions**

YOLOv8 optimizes both the target detection task and the target splitting task during training. The loss function consists of two parts:

- **Detection of losses:** This part of the loss function is responsible for detecting returns (border boxes) and classifications (object categories) of the mission.
- **Split loss:** This part of the loss function is concerned with pixel-level accuracy of the splitting task, usually using cross-entropic loss or dice loss (IoU loss) to optimize the accuracy of the splitting result.

7. **Post-processing**

Similar to the target detection mission, YOLOv8's target partition also needs to be reprocessed. After removing the redundant prediction box from NMS, the partition mask for each detection frame will be properly reprocessed to ensure that the boundaries of the mask are smoother and more accurate. The partition results can be further refined by fine-tuning algorithms (e.g. CRF).



## 3. Core processes {#3核心流程}

**YOLOv8 Model Initialization**: Initialization `SegmentationApp` Example, loading model and label.

**Preprocessing configuration**: Call `config_preprocess()` Configure preprocessing operations for input images.

**Cyclic inference and Display**: Use `while True` Loops to process input images in real time:

- Get current frame data (`pl.get_frame()`）。
- Use `seg.run(img)` The current frame image is inferred to obtain the split result.
- Plot the results on the image and pass `pl.show_image()` Show.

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

# Customize the YOLOv8 split class
class SegmentationApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,confidence_threshold=0.2,nms_threshold=0.5,mask_threshold=0.5,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # Model path
        self.kmodel_path=kmodel_path
        # Category tags
        self.labels=labels
        # Model input resolution
        self.model_input_size=model_input_size
        # Confidence threshold
        self.confidence_threshold=confidence_threshold
        # nms threshold
        self.nms_threshold=nms_threshold
        # mask threshold
        self.mask_threshold=mask_threshold
        # sensor gives AI image resolution
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Display resolution
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        self.debug_mode=debug_mode
        # Detection box preset color value
        self.color_four=[(255, 220, 20, 60), (255, 119, 11, 32), (255, 0, 0, 142), (255, 0, 0, 230),
                         (255, 106, 0, 228), (255, 0, 60, 100), (255, 0, 80, 100), (255, 0, 0, 70),
                         (255, 0, 0, 192), (255, 250, 170, 30), (255, 100, 170, 30), (255, 220, 220, 0),
                         (255, 175, 116, 175), (255, 250, 0, 30), (255, 165, 42, 42), (255, 255, 77, 255),
                         (255, 0, 226, 252), (255, 182, 182, 255), (255, 0, 82, 0), (255, 120, 166, 157)]
        # Numpy.array for partitioning to aidemo reprocessing interface
        self.masks=np.zeros((1,self.display_size[1],self.display_size[0],4))
        # Ai2d example, for implementing model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set input and output formats and types for Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    # Configure pre-processing operations, use the pad and reze, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializes the ai2d preprocessing configuration. By default, the sensor gives the AI size. You can modify the input size by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            top,bottom,left,right=self.get_padding_param()
            self.ai2d.pad([0,0,0,0,top,bottom,left,right], 0, [114,114,114])
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Customize post-processing of current jobs
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            # The segment_postprocess interface is used here.
            seg_res = aidemo.segment_postprocess(results,[self.rgb888p_size[1],self.rgb888p_size[0]],self.model_input_size,[self.display_size[1],self.display_size[0]],self.confidence_threshold,self.nms_threshold,self.mask_threshold,self.masks)
            return seg_res

    # Drawing results
    def draw_result(self,pl,seg_res):
        with ScopedTiming("display_draw",self.debug_mode >0):
            if seg_res[0]:
                pl.osd_img.clear()
                mask_img=image.Image(self.display_size[0], self.display_size[1], image.ARGB8888,alloc=image.ALLOC_REF,data=self.masks)
                pl.osd_img.copy_from(mask_img)
                dets,ids,scores = seg_res[0],seg_res[1],seg_res[2]
                for i, det in enumerate(dets):
                    x1, y1, w, h = map(lambda x: int(round(x, 0)), det)
                    pl.osd_img.draw_string_advanced(x1,y1-50,32, " " + self.labels[int(ids[i])] + " " + str(round(scores[i],2)) , color=self.get_color(int(ids[i])))
            else:
                pl.osd_img.clear()

    # Calculating the padding parameter
    def get_padding_param(self):
        dst_w = self.model_input_size[0]
        dst_h = self.model_input_size[1]
        ratio_w = float(dst_w) / self.rgb888p_size[0]
        ratio_h = float(dst_h) / self.rgb888p_size[1]
        if ratio_w < ratio_h:
            ratio = ratio_w
        else:
            ratio = ratio_h
        new_w = (int)(ratio * self.rgb888p_size[0])
        new_h = (int)(ratio * self.rgb888p_size[1])
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = (int)(round(dh - 0.1))
        bottom = (int)(round(dh + 0.1))
        left = (int)(round(dw - 0.1))
        right = (int)(round(dw + 0.1))
        return  top, bottom, left, right

    # Get box color based on current category index
    def get_color(self, x):
        idx=x%len(self.color_four)
        return self.color_four[idx]


if __name__=="__main__":
    # Display mode, default is "hdmi", you can choose "hdmi" and "lcd", k230d is limited by memory not supported
    display_mode="lcd"
    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640, 480]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/yolov8n_seg_320.kmodel"
    labels = ["person", "bicycle", "car", "motorcycle", "airplane", "bus", "train", "truck", "boat", "traffic light", "fire hydrant", "stop sign", "parking meter", "bench", "bird", "cat", "dog", "horse", "sheep", "cow", "elephant", "bear", "zebra", "giraffe", "backpack", "umbrella", "handbag", "tie", "suitcase", "frisbee", "skis", "snowboard", "sports ball", "kite", "baseball bat", "baseball glove", "skateboard", "surfboard", "tennis racket", "bottle", "wine glass", "cup", "fork", "knife", "spoon", "bowl", "banana", "apple", "sandwich", "orange", "broccoli", "carrot", "hot dog", "pizza", "donut", "cake", "chair", "couch", "potted plant", "bed", "dining table", "toilet", "tv", "laptop", "mouse", "remote", "keyboard", "cell phone", "microwave", "oven", "toaster", "sink", "refrigerator", "book", "clock", "vase", "scissors", "teddy bear", "hair drier", "toothbrush"]
    #Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.5
    mask_threshold=0.5
    rgb888p_size=[320,320]

    # Initialized PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    # Initialization Custom YOLOV8 Split Example
    seg=SegmentationApp(kmodel_path,labels=labels,model_input_size=[320,320],confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,mask_threshold=mask_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    seg.config_preprocess()
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                # Get current frame data
                img=pl.get_frame()
                # Inference of the current frame
                seg_res=seg.run(img)
                # Drawing results to PipeLine OSD image
                seg.draw_result(pl,seg_res)
                # Displaying the current drawing results
                pl.show_image()
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        seg.deinit()
        pl.destroy()
```

## 5. Expected results {#5实验结果}

![bus](../../../../../../../docs/CanaanK230/part14/part6/${images}/bus.jpg)

After executing the code, the result of the target split can be seen on the display screen.

![image-20250423183644923](../../../../../../../docs/CanaanK230/part14/part6/${images}/image-20250423183644923.png)
