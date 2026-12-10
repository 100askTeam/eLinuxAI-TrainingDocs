---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# YOLOv8 object detection

## 1. Objective {#1实验目的}

Learning camera image for yolov8 target detection.

## 2. How it works {#2实验原理}

IQYOLOv8 (You Only Look Once version 8) is the latest version of the YOLO target detection model, a class of deep learning-based real-time object detection algorithms proposed by Joseph Redmon and others. YOLOv8 inherited the efficient and fast features of YOLO, and optimized for accuracy and speed. YOLOv8 is a further development of the YOLO architecture, which through a series of new improvements and optimizations enables the model to maintain high-precision target detection with less computing resources.

The core idea of IQYOLO is to convert the target detection task into a return problem, rather than detecting objects through traditional sliding windows and classificators. This allows YOLO to perform target detection (including border return and category prediction) once in a single image.

![image-20250423114211046](../../../../../../../docs/CanaanK230/part14/part6/${images}/image-20250423114211046.png)

## 3. Core code {#3核心代码}

### Configuring Image Preprocessing {#配置图像预处理}

```
self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
self.ai2d.build([1, 3, H_in, W_in], [1, 3, H_model, W_model])
```

Using bilinear resize method, the sensor image size is converted to the input required by the model.

Support for use `crop/resize/affine` Wait for the operation.

### Post-processing {#后处理}

```
result = results[0].reshape((num_boxes, 6)) → 解出 [x, y, w, h, class_scores...]
```

**Confidence-level screening**: Only keep the maximum class score &#62; `confidence_threshold` The result.

**Frame coordinate decoding**:YOLOv8 outputs &#91;cx, cy, w, h&#93;, which is converted to &#91;x1, y1, x2, y2&#93; and multiplied by the scale factor to restore the original scale.

**NMS de-loading**: Call `self.nms()` The method performs Non-Maximum Suppression, removing duplicate boxes.



### Non-maximum suppression {#非极大值抑制}

```
ovr = inter / (areas[i] + areas[j] - inter)
if ovr < thresh → 保留
```

Yes, I am. `scores` Sort, select box with highest score `i`。

IoU (merge ratio) is calculated with other boxes, and if the overlap ratio is greater than the threshold, the box is suppressed.

Returns the index of the reserved box `keep`。

### Drawing results {#绘制结果}

```
pl.osd_img.draw_rectangle(x, y, w, h, color=...)
pl.osd_img.draw_string_advanced(x, y-50, "label conf", ...)
```

Converts the output coordinates to display dimensions according to the model.

Each target is drawn in a box and shows the category label and confidence level.

### Main cycle process {#主循环流程}

```
while True:
    img = pl.get_frame()
    res = ob_det.run(img)
    ob_det.draw_result(pl, res)
    pl.show_image()
```

**Image acquisition**：`pl.get_frame()` Gets a frame of an RGB image from the camera.

**Reasonable execution**：`ob_det.run()` is `AIBase` Provides a unified interface (including preprocessing + model inference + postprocessing).

**Mapping of results**：`draw_result()` Draw the detection box to `osd_img` Up.

**Display an image**: Call `pl.show_image()` Displays the result image.

```
 ┌──────────┐        ┌────────────┐        ┌────────────┐        ┌───────────┐
 │ PipeLine │ ─────> │ Ai2d预处理 │ ─────> │ YOLOv8推理  │ ─────> │ 后处理+NMS │
 └──────────┘        └────────────┘        └────────────┘        └─────┬─────┘
                                                                       │
                                                                       ▼
                                                                ┌────────────┐
                                                                │ 图像绘制+显示 │
                                                                └────────────┘

```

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

# Customize the YOLOv8 detection class
class ObjectDetectionApp(AIBase):
    def __init__(self,kmodel_path,labels,model_input_size,max_boxes_num,confidence_threshold=0.5,nms_threshold=0.2,rgb888p_size=[224,224],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        self.kmodel_path=kmodel_path
        self.labels=labels
        # Model input resolution
        self.model_input_size=model_input_size
        # Threshold Setting
        self.confidence_threshold=confidence_threshold
        self.nms_threshold=nms_threshold
        self.max_boxes_num=max_boxes_num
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
        # Wide-high zoom ratio
        self.x_factor = float(self.rgb888p_size[0])/self.model_input_size[0]
        self.y_factor = float(self.rgb888p_size[1])/self.model_input_size[1]
        # Ai2d example, for implementing model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set input and output formats and types for Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    # Configure pre-processing operations, use reese, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializes the ai2d preprocessing configuration. By default, the sensor gives the AI size. You can modify the input size by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Customize post-processing of current jobs
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            result=results[0]
            result = result.reshape((result.shape[0] * result.shape[1], result.shape[2]))
            output_data = result.transpose()
            boxes_ori = output_data[:,0:4]
            scores_ori = output_data[:,4:]
            confs_ori = np.max(scores_ori,axis=-1)
            inds_ori = np.argmax(scores_ori,axis=-1)
            boxes,scores,inds = [],[],[]
            for i in range(len(boxes_ori)):
                if confs_ori[i] > confidence_threshold:
                    scores.append(confs_ori[i])
                    inds.append(inds_ori[i])
                    x = boxes_ori[i,0]
                    y = boxes_ori[i,1]
                    w = boxes_ori[i,2]
                    h = boxes_ori[i,3]
                    left = int((x - 0.5 * w) * self.x_factor)
                    top = int((y - 0.5 * h) * self.y_factor)
                    right = int((x + 0.5 * w) * self.x_factor)
                    bottom = int((y + 0.5 * h) * self.y_factor)
                    boxes.append([left,top,right,bottom])
            if len(boxes)==0:
                return []
            boxes = np.array(boxes)
            scores = np.array(scores)
            inds = np.array(inds)
            # NMS process
            keep = self.nms(boxes,scores,nms_threshold)
            dets = np.concatenate((boxes, scores.reshape((len(boxes),1)), inds.reshape((len(boxes),1))), axis=1)
            dets_out = []
            for keep_i in keep:
                dets_out.append(dets[keep_i])
            dets_out = np.array(dets_out)
            dets_out = dets_out[:self.max_boxes_num, :]
            return dets_out

    # Drawing results
    def draw_result(self,pl,dets):
        with ScopedTiming("display_draw",self.debug_mode >0):
            if dets:
                pl.osd_img.clear()
                for det in dets:
                    x1, y1, x2, y2 = map(lambda x: int(round(x, 0)), det[:4])
                    x= x1*self.display_size[0] // self.rgb888p_size[0]
                    y= y1*self.display_size[1] // self.rgb888p_size[1]
                    w = (x2 - x1) * self.display_size[0] // self.rgb888p_size[0]
                    h = (y2 - y1) * self.display_size[1] // self.rgb888p_size[1]
                    pl.osd_img.draw_rectangle(x,y, w, h, color=self.get_color(int(det[5])),thickness=4)
                    pl.osd_img.draw_string_advanced( x , y-50,32," " + self.labels[int(det[5])] + " " + str(round(det[4],2)) , color=self.get_color(int(det[5])))
            else:
                pl.osd_img.clear()


    # Multi-target detection Non-maximum suppression method implemented
    def nms(self,boxes,scores,thresh):
        """Pure Python NMS baseline."""
        x1,y1,x2,y2 = boxes[:, 0],boxes[:, 1],boxes[:, 2],boxes[:, 3]
        areas = (x2 - x1 + 1) * (y2 - y1 + 1)
        order = np.argsort(scores,axis = 0)[::-1]
        keep = []
        while order.size > 0:
            i = order[0]
            keep.append(i)
            new_x1,new_y1,new_x2,new_y2,new_areas = [],[],[],[],[]
            for order_i in order:
                new_x1.append(x1[order_i])
                new_x2.append(x2[order_i])
                new_y1.append(y1[order_i])
                new_y2.append(y2[order_i])
                new_areas.append(areas[order_i])
            new_x1 = np.array(new_x1)
            new_x2 = np.array(new_x2)
            new_y1 = np.array(new_y1)
            new_y2 = np.array(new_y2)
            xx1 = np.maximum(x1[i], new_x1)
            yy1 = np.maximum(y1[i], new_y1)
            xx2 = np.minimum(x2[i], new_x2)
            yy2 = np.minimum(y2[i], new_y2)
            w = np.maximum(0.0, xx2 - xx1 + 1)
            h = np.maximum(0.0, yy2 - yy1 + 1)
            inter = w * h
            new_areas = np.array(new_areas)
            ovr = inter / (areas[i] + new_areas - inter)
            new_order = []
            for ovr_i,ind in enumerate(ovr):
                if ind < thresh:
                    new_order.append(order[ovr_i])
            order = np.array(new_order,dtype=np.uint8)
        return keep

    # Get box color based on current category index
    def get_color(self, x):
        idx=x%len(self.color_four)
        return self.color_four[idx]


if __name__=="__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    rgb888p_size=[320,320]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640, 480]
    # Model path
    kmodel_path="/sdcard/examples/kmodel/yolov8n_320.kmodel"
    labels = ["person", "bicycle", "car", "motorcycle", "airplane", "bus", "train", "truck", "boat", "traffic light", "fire hydrant", "stop sign", "parking meter", "bench", "bird", "cat", "dog", "horse", "sheep", "cow", "elephant", "bear", "zebra", "giraffe", "backpack", "umbrella", "handbag", "tie", "suitcase", "frisbee", "skis", "snowboard", "sports ball", "kite", "baseball bat", "baseball glove", "skateboard", "surfboard", "tennis racket", "bottle", "wine glass", "cup", "fork", "knife", "spoon", "bowl", "banana", "apple", "sandwich", "orange", "broccoli", "carrot", "hot dog", "pizza", "donut", "cake", "chair", "couch", "potted plant", "bed", "dining table", "toilet", "tv", "laptop", "mouse", "remote", "keyboard", "cell phone", "microwave", "oven", "toaster", "sink", "refrigerator", "book", "clock", "vase", "scissors", "teddy bear", "hair drier", "toothbrush"]
    # Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.2
    max_boxes_num = 50

    # Initialized PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    # Initialize Custom Target Detection Instance
    ob_det=ObjectDetectionApp(kmodel_path,labels=labels,model_input_size=[320,320],max_boxes_num=max_boxes_num,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    ob_det.config_preprocess()
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                # Get current frame data
                img=pl.get_frame()
                # Inference of the current frame
                res=ob_det.run(img)
                # Drawing results to PipeLine OSD image
                ob_det.draw_result(pl,res)
                # Displaying the current drawing results
                pl.show_image()
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        ob_det.deinit()
        pl.destroy()
```

## 5. Expected results {#5实验结果}

![bus](../../../../../../../docs/CanaanK230/part14/part6/${images}/bus.jpg)

After the results of the operation, the target detection results can be seen on the display screen:

![image-20250423183305900](../../../../../../../docs/CanaanK230/part14/part6/${images}/image-20250423183305900.png)
