---
sidebar_position: 2
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Facial landmarks

## 1. Objective {#1实验目的}

Learn how to capture key parts of the face in camera-acquired images.

## 2. Core code {#2核心代码}

This code is a **Dual model collaborative human face critical point detection system** The system is based on the 3D model of the face, consisting of two phases: facial detection (FaceDetApp) and critical point positioning (FaceLandMarkApp), integrated through FaceLandMark class.

```
图像输入 → Pipeline获取帧 → 人脸检测 → 关键点检测 → 结果绘制 → HDMI/LCD显示
```

**1. FaceDetApp (Face Detection)**

- **Preprocessing**：

  - **Equal proportions of fill**: Adopted `get_pad_param()` Calculation of fill parameters, maintaining width-height ratio (avoid deformation)
  - **Scale to 320x320**: Scale to model input size using bilinear interpolation

  ```
  # Example of calculating fill parameters
  ratio = min(320/原图宽, 320/原图高)
  new_w = 原图宽*ratio → 填充左右使总宽=320
  ```

- **Post-processing**：

  - Call `aidemo.face_det_post_process` Confidence Filtering and NMS
  - Return format: `[x1,y1,w,h,conf]` List of test boxes

**2. FaceLandMarkApp (critical point detection)**

- **Radial transform preprocessing**：

  - Based on the human face frame **Radial matrix** And then align the face area to 192x192 input.

  ```
  matrix_dst = [
    [scale, 0, 平移X],
    [0, scale, 平移Y]
  ]
  ```

  - using `affine()` Implementation of a composite transformation of rotation + scaling + panning

- **Critical point post-processing**：

  - **Coordinate inverse transformation**: Map key points back to the original coordinates using an inverse matrix

  ```
  new_x = old_x * inv[0] + old_y * inv[1] + inv[2]
  new_y = old_x * inv[3] + old_y * inv[4] + inv[5]
  ```

**3. FaceLandMark (Integration Class)**

- **Multi-part critical point mapping**：
  - Delimit 10 facial areas (brows/eyes/lips etc.)
  - Different mapping methods used:
    - **Contour line**：`aidemo.contours()` Eyebrows / Lips
    - **Bend line**：`aidemo.polylines()` Pin-nose
    - **Round point**：`draw_circle()` Drawing pupils

**Radial matrix calculation**

```
def get_affine_matrix(bbox):
    scale = 192 / (max(w,h)*1.5)  # Retention of 1.5x margin context
    cx = (x1 + w/2) * scale       # Mapping the original center point
    cy = (y1 + h/2) * scale
    matrix_dst[0,2] = 96 - cx     # Pan to center of model (96=192/2)
```

**Critical point inverse transformation**

```
# Reverse transformation process
1. 关键点输出值域[-1,1] → 转换到[0,192]
   pred[i] = (pred[i]+1)*96
2. 通过逆矩阵映射回原图坐标
```

 **Multi-threaded optimization**

- **ScopedTiming**: Performance timers are used in many places in the code to optimize bottlenecks
- **Memory management**: explicit call `gc.collect()` Addressing Embedded Memory Limitations

Suppose a human face frame is detected `(x=100,y=200,w=300,h=300)`：

1. **Critical Point Preprocessing**：

   - Calculation scale=192/(300&#42;1.5)=0.426

   - Generate the matrix:

     ```
     [[0.426, 0, 96-127.5],
      [0, 0.426, 96-212.5]] 
     ```

2. **Critical point output**：

   - Model outputs normalized coordinates → reverse normalizes to 192x192 space
   - Reverse matrix mapping back to 1080P original coordinates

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
import image
import aidemo
import random
import gc
import sys

# Custom Face Detection Task Classes
class FaceDetApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # kmodel path
        self.kmodel_path=kmodel_path
        # Detection model input resolution
        self.model_input_size=model_input_size
        # Confidence threshold
        self.confidence_threshold=confidence_threshold
        # nms threshold
        self.nms_threshold=nms_threshold
        # Detection Task Anchor Box
        self.anchors=anchors
        # sensor gives AI image resolution, 16-byte wide alignment
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Video output VO resolution, 16-byte wide alignment
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        # debug mode
        self.debug_mode=debug_mode
        # Ai2d instances for model preprocessing
        self.ai2d=Ai2d(debug_mode)
        # Set input and output formats and types for Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    # Configure pre-processing operations, use the pad and reze, Ai2d for crop/shift/pad/resize/affine. The specific code is open/ sdcard/app/libs/AI2D.py
    def config_preprocess(self,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            # Set padding preprocessing
            self.ai2d.pad(self.get_pad_param(), 0, [104,117,123])
            # Set resize preprocessing
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            # Build a preprocessing process with parameters for the preprocessing input tensor shape and the preprocessing output tensor shape
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Custom postprocessing, results is an array list of the model output, here using the face_det_post_process list from aidemo
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            res = aidemo.face_det_post_process(self.confidence_threshold,self.nms_threshold,self.model_input_size[0],self.anchors,self.rgb888p_size,results)
            if len(res)==0:
                return res
            else:
                return res[0]

    # Calculating the padding parameter
    def get_pad_param(self):
        dst_w = self.model_input_size[0]
        dst_h = self.model_input_size[1]
        # Calculate the minimum scale, scale equal to
        ratio_w = dst_w / self.rgb888p_size[0]
        ratio_h = dst_h / self.rgb888p_size[1]
        if ratio_w < ratio_h:
            ratio = ratio_w
        else:
            ratio = ratio_h
        new_w = (int)(ratio * self.rgb888p_size[0])
        new_h = (int)(ratio * self.rgb888p_size[1])
        dw = (dst_w - new_w) / 2
        dh = (dst_h - new_h) / 2
        top = (int)(round(0))
        bottom = (int)(round(dh * 2 + 0.1))
        left = (int)(round(0))
        right = (int)(round(dw * 2 - 0.1))
        return [0,0,0,0,top, bottom, left, right]

# Customize Face Key Point Task Class
class FaceLandMarkApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # kmodel path
        self.kmodel_path=kmodel_path
        # Critical Point Model Input Resolution
        self.model_input_size=model_input_size
        # sensor gives AI image resolution, 16-byte wide alignment
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Video output VO resolution, 16-byte wide alignment
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        # debug mode
        self.debug_mode=debug_mode
        # Target matrix
        self.matrix_dst=None
        self.ai2d=Ai2d(debug_mode)
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT,nn.ai2d_format.NCHW_FMT,np.uint8, np.uint8)

    # Configure pre-processing operations. Use affine, Ai2d to support crop/shift/pad/resize/affine. Please open/ sdcard/app/libs/AI2D.py for specific codes
    def config_preprocess(self,det,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            # Target matrix calculated and simulated transformation matrix obtained
            self.matrix_dst = self.get_affine_matrix(det)
            affine_matrix = [self.matrix_dst[0][0],self.matrix_dst[0][1],self.matrix_dst[0][2],
                             self.matrix_dst[1][0],self.matrix_dst[1][1],self.matrix_dst[1][2]]
            # Set up the ray transform preprocessing
            self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,affine_matrix)
            # Build a preprocessing process with parameters for the preprocessing input tensor shape and the preprocessing output tensor shape
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # The result is an array of the model output, here using the invert_affine_transform interface of the aidemo library.
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            pred=results[0]
            # (1) Input the face key point output transformation model
            half_input_len = self.model_input_size[0] // 2
            pred = pred.flatten()
            for i in range(len(pred)):
                pred[i] += (pred[i] + 1) * half_input_len
            # (2) The inverse matrix of the emulation matrix
            matrix_dst_inv = aidemo.invert_affine_transform(self.matrix_dst)
            matrix_dst_inv = matrix_dst_inv.flatten()
            # (3) Reverse transformation for each critical point
            half_out_len = len(pred) // 2
            for kp_id in range(half_out_len):
                old_x = pred[kp_id * 2]
                old_y = pred[kp_id * 2 + 1]
                # Inverse transformation formula
                new_x = old_x * matrix_dst_inv[0] + old_y * matrix_dst_inv[1] + matrix_dst_inv[2]
                new_y = old_x * matrix_dst_inv[3] + old_y * matrix_dst_inv[4] + matrix_dst_inv[5]
                pred[kp_id * 2] = new_x
                pred[kp_id * 2 + 1] = new_y
            return pred

    def get_affine_matrix(self,bbox):
        # Obtaining a projection matrix for mapping the boundary box to the model input space
        with ScopedTiming("get_affine_matrix", self.debug_mode > 1):
            # Extract coordinates and dimensions from boundary boxes
            x1, y1, w, h = map(lambda x: int(round(x, 0)), bbox[:4])
            # Calculate the scale ratio so that the boundary box is mapped to part of the model input space
            scale_ratio = (self.model_input_size[0]) / (max(w, h) * 1.5)
            # Calculate the coordinates of the boundary box center in the model input space
            cx = (x1 + w / 2) * scale_ratio
            cy = (y1 + h / 2) * scale_ratio
            # Calculate half of the length of the model input space
            half_input_len = self.model_input_size[0] / 2
            # Create and set up a simulation matrix
            matrix_dst = np.zeros((2, 3), dtype=np.float)
            matrix_dst[0, 0] = scale_ratio
            matrix_dst[0, 1] = 0
            matrix_dst[0, 2] = half_input_len - cx
            matrix_dst[1, 0] = 0
            matrix_dst[1, 1] = scale_ratio
            matrix_dst[1, 2] = half_input_len - cy
            return matrix_dst

# Face symbol analysis
class FaceLandMark:
    def __init__(self,face_det_kmodel,face_landmark_kmodel,det_input_size,landmark_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        # Face detection model path
        self.face_det_kmodel=face_det_kmodel
        # Face identification model path
        self.face_landmark_kmodel=face_landmark_kmodel
        # Face detection model input resolution
        self.det_input_size=det_input_size
        # Face identification model input resolution
        self.landmark_input_size=landmark_input_size
        # anchors
        self.anchors=anchors
        # Confidence threshold
        self.confidence_threshold=confidence_threshold
        # nms threshold
        self.nms_threshold=nms_threshold
        # sensor gives AI image resolution, 16-byte wide alignment
        self.rgb888p_size=[ALIGN_UP(rgb888p_size[0],16),rgb888p_size[1]]
        # Video output VO resolution, 16-byte wide alignment
        self.display_size=[ALIGN_UP(display_size[0],16),display_size[1]]
        # debug_mode
        self.debug_mode=debug_mode

        # List of key points in different parts of the face
        self.dict_kp_seq = [
            [43, 44, 45, 47, 46, 50, 51, 49, 48],              # left_eyebrow
            [97, 98, 99, 100, 101, 105, 104, 103, 102],        # right_eyebrow
            [35, 36, 33, 37, 39, 42, 40, 41],                  # left_eye
            [89, 90, 87, 91, 93, 96, 94, 95],                  # right_eye
            [34, 88],                                          # pupil
            [72, 73, 74, 86],                                  # bridge_nose
            [77, 78, 79, 80, 85, 84, 83],                      # wing_nose
            [52, 55, 56, 53, 59, 58, 61, 68, 67, 71, 63, 64],  # out_lip
            [65, 54, 60, 57, 69, 70, 62, 66],                  # in_lip
            [1, 9, 10, 11, 12, 13, 14, 15, 16, 2, 3, 4, 5, 6, 7, 8, 0, 24, 23, 22, 21, 20, 19, 18, 32, 31, 30, 29, 28, 27, 26, 25, 17]  # basin
        ]

        # Color scheme of different parts of the face key points (in order with dict_kp_seq), argb
        self.color_list_for_osd_kp = [
            (255, 0, 255, 0),
            (255, 0, 255, 0),
            (255, 255, 0, 255),
            (255, 255, 0, 255),
            (255, 255, 0, 0),
            (255, 255, 170, 0),
            (255, 255, 255, 0),
            (255, 0, 255, 255),
            (255, 255, 220, 50),
            (255, 30, 30, 255)
        ]
        # Face detection examples
        self.face_det=FaceDetApp(self.face_det_kmodel,model_input_size=self.det_input_size,anchors=self.anchors,confidence_threshold=self.confidence_threshold,nms_threshold=self.nms_threshold,rgb888p_size=self.rgb888p_size,display_size=self.display_size,debug_mode=0)
        # Example of a face symbol analysis
        self.face_landmark=FaceLandMarkApp(self.face_landmark_kmodel,model_input_size=self.landmark_input_size,rgb888p_size=self.rgb888p_size,display_size=self.display_size)
        # Configuring preprocessing for face detection
        self.face_det.config_preprocess()

    # Run function
    def run(self,input_np):
        # Perform facial detection
        det_boxes=self.face_det.run(input_np)
        landmark_res=[]
        for det_box in det_boxes:
            # Analyzes key areas of each face detected
            self.face_landmark.config_preprocess(det_box)
            res=self.face_landmark.run(input_np)
            landmark_res.append(res)
        return det_boxes,landmark_res


    # Drawing Face Analysis Effect
    def draw_result(self,pl,dets,landmark_res):
        pl.osd_img.clear()
        if dets:
            draw_img_np = np.zeros((self.display_size[1],self.display_size[0],4),dtype=np.uint8)
            draw_img = image.Image(self.display_size[0], self.display_size[1], image.ARGB8888, alloc=image.ALLOC_REF,data = draw_img_np)
            for pred in landmark_res:
                # (1) Get the face key points corresponding to a single face frame
                for sub_part_index in range(len(self.dict_kp_seq)):
                    # (2) Building a key point set of a face region
                    sub_part = self.dict_kp_seq[sub_part_index]
                    face_sub_part_point_set = []
                    for kp_index in range(len(sub_part)):
                        real_kp_index = sub_part[kp_index]
                        x, y = pred[real_kp_index * 2], pred[real_kp_index * 2 + 1]
                        x = int(x * self.display_size[0] // self.rgb888p_size[0])
                        y = int(y * self.display_size[1] // self.rgb888p_size[1])
                        face_sub_part_point_set.append((x, y))
                    # (3) Drawing outline of different areas of the face
                    if sub_part_index in (9, 6):
                        color = np.array(self.color_list_for_osd_kp[sub_part_index],dtype = np.uint8)
                        face_sub_part_point_set = np.array(face_sub_part_point_set)
                        aidemo.polylines(draw_img_np, face_sub_part_point_set,False,color,5,8,0)
                    elif sub_part_index == 4:
                        color = self.color_list_for_osd_kp[sub_part_index]
                        for kp in face_sub_part_point_set:
                            x,y = kp[0],kp[1]
                            draw_img.draw_circle(x,y ,2, color, 1)
                    else:
                        color = np.array(self.color_list_for_osd_kp[sub_part_index],dtype = np.uint8)
                        face_sub_part_point_set = np.array(face_sub_part_point_set)
                        aidemo.contours(draw_img_np, face_sub_part_point_set,-1,color,2,8)
            pl.osd_img.copy_from(draw_img)


if __name__=="__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    # k230 remains unchanged, k230d can be adjusted to [640,360]
    rgb888p_size = [1920, 1080]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640,480]
    # Face detection model path
    face_det_kmodel_path="/sdcard/examples/kmodel/face_detection_320.kmodel"
    # Face Key Sign Model Path
    face_landmark_kmodel_path="/sdcard/examples/kmodel/face_landmark.kmodel"
    # Other parameters
    anchors_path="/sdcard/examples/utils/prior_data_320.bin"
    face_det_input_size=[320,320]
    face_landmark_input_size=[192,192]
    confidence_threshold=0.5
    nms_threshold=0.2
    anchor_len=4200
    det_dim=4
    anchors = np.fromfile(anchors_path, dtype=np.float)
    anchors = anchors.reshape((anchor_len,det_dim))

    # Initializing PipeLine, focusing only on the image resolution transmitted to AI, displayed resolution
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    flm=FaceLandMark(face_det_kmodel_path,face_landmark_kmodel_path,det_input_size=face_det_input_size,landmark_input_size=face_landmark_input_size,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size)
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                img=pl.get_frame()                          # Get current frame
                det_boxes,landmark_res=flm.run(img)         # Inference of the current frame
                flm.draw_result(pl,det_boxes,landmark_res)  # Drawing the inference Results
                pl.show_image()                             # Showing the inference effect
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        flm.face_det.deinit()
        flm.face_landmark.deinit()
        pl.destroy()
```

## 4. Expected results {#4实验结果}

![image-20250423171814319](../../../../../../../docs/CanaanK230/part14/part2/${images}/image-20250423171814319.png)

After executing the code, the results of the key parts of the face can be seen on the display screen.

![image-20250423171917279](../../../../../../../docs/CanaanK230/part14/part2/${images}/image-20250423171917279.png)
