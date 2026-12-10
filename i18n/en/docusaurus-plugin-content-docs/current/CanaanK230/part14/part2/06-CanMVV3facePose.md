---
sidebar_position: 6
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Head pose estimation

## 1. Objective {#1实验目的}

The camera captures images, positions the face and calculates its posture information, including pitch, yaw and roll.



## 2. Core code {#2核心代码}

### Preprocessing {#预处理}

```
    def config_preprocess(self,det,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            # Calculate affine matrix and set affine preprocessing
            matrix_dst = self.get_affine_matrix(det)
            self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,matrix_dst)
            # Build a preprocessing process with parameters for the preprocessing input tensor shape and the preprocessing output tensor shape
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])
```

**Selecting Preprocessed Input Dimensions**：

- Default as original image size `rgb888p_size` You can also manually specify `input_image_size`。

**Radial matrix generation**：

- Call `get_affine_matrix(det)` The 2x3 emulation matrix required for affine warp is generated from the bbox of the human face frame.

**Set the affine parameter**：

- Use `cv2_bilinear` Interpolation values, background filled in gray (127).

**Building flowcharts**：

- `build()` Receives the input tensor and output tensor shapes, used by the preprocessing module to generate the image stream.



### Radial transform {#仿射变换}

```
    def get_affine_matrix(self,bbox):
        # Obtaining a projection matrix for mapping the boundary box to the model input space
        with ScopedTiming("get_affine_matrix", self.debug_mode > 1):
            # Set the zoom factor
            factor = 2.7
            # Extract coordinates and dimensions from boundary boxes
            x1, y1, w, h = map(lambda x: int(round(x, 0)), bbox[:4])
            # Model input size
            edge_size = self.model_input_size[1]
            # Displacement distance, so that the model is centered in the input space and aligned with the origin
            trans_distance = edge_size / 2.0
            # Calculate the coordinates of the boundary box center
            center_x = x1 + w / 2.0
            center_y = y1 + h / 2.0
            # Calculate maximum edge length
            maximum_edge = factor * (h if h > w else w)
            # Calculate the scale ratio
            scale = edge_size * 2.0 / maximum_edge
            # Calculating the transition parameter
            cx = trans_distance - scale * center_x
            cy = trans_distance - scale * center_y
            # Creating a projection matrix
            affine_matrix = [scale, 0, cx, 0, scale, cy]
            return affine_matrix
```

Using a Scale Factor `factor = 2.7` The face area is appropriately expanded to accommodate the model &apos; s expected input.

Calculate the center coordinates of a boundary box

Scale ratio `scale = (edge_size * 2.0) / maximum_edge`: Ensure that the face is displayed in the model input area

Offset cx, cy calculated for displacement

Building a simulation matrix `affine_matrix = [scale, 0, cx, 0, scale, cy]` The 2×3 matrix of the radial transform

### Post-processing {#后处理}

```
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            R,eular = self.get_euler(results[0][0])
            return R,eular
```

Extracting the rotation matrix from the model output (result tensor) and converting it to Euler angles

- `results[0][0]`: usually represents the first batch, the first sample, of the model output, i.e. a 3×3 rotation matrix
- `get_euler()`: Extract Euler angles (Pitch, Yaw, Roll) from the rotation matrix

### Trans-Eura {#转欧拉角}

```
    def rotation_matrix_to_euler_angles(self,R):
        # Convert rotation matrix (3x3 matrix) to Euler angle (pitch, yaw, roll)
        # Calculate sin(yaw)
        sy = np.sqrt(R[0, 0] ** 2 + R[1, 0] ** 2)
        if sy < 1e-6:
            # If sin(yaw) is too small, the pitch is close to ±90 degrees
            pitch = np.arctan2(-R[1, 2], R[1, 1]) * 180 / np.pi
            yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
            roll = 0
        else:
            # Calculate pitch, yaw, roll angles
            pitch = np.arctan2(R[2, 1], R[2, 2]) * 180 / np.pi
            yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
            roll = np.arctan2(R[1, 0], R[0, 0]) * 180 / np.pi
        return [pitch,yaw,roll]
```

Rotate the matrix `R`(3×3) converted to Euler angles (pitch, yaw, roll).

The formula for the Euler angle rotation based on the classical three-dimensional rotation matrix, if it is `Y` Rotation sin of the axis `sy` Too small, it is considered to be in a strange state (gimbal lock) and requires special treatment.

### Extraction of rotation matrices {#提取旋转矩阵}

```
    def get_euler(self,data):
        # Get rotation matrix and Euler angle
        R = data[:3, :3].copy()
        eular = self.rotation_matrix_to_euler_angles(R)
        return R,eular
```

Extract the first three rows and columns (3×3) of the rotation matrix, and call the above function to obtain the Euler angle

### Core logic {#核心逻辑}

```
         +---------------------+
         | 捕获图像 (camera)  |
         +---------+-----------+
                   |
                   v
         +---------------------+
         | 人脸检测 -> BBox    |
         +---------------------+
                   |
                   v
         +---------------------------+
         | get_affine_matrix(bbox)  |
         | -> 构建仿射矩阵          |
         +---------------------------+
                   |
                   v
         +---------------------------+
         | AI2D.affine + build       |
         | 图像预处理                |
         +---------------------------+
                   |
                   v
         +--------------------------+
         | 模型推理 (kmodel)       |
         +--------------------------+
                   |
                   v
         +--------------------------+
         | 提取旋转矩阵 -> 欧拉角  |
         +--------------------------+
```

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
            # Calculate the padding parameter and set the padding preprocessing
            self.ai2d.pad(self.get_pad_param(), 0, [104,117,123])
            # Set resize preprocessing
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            # Build a preprocessing process with parameters for the preprocessing input tensor shape and the preprocessing output tensor shape
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Custom postprocessing, results is an array list of the model output, here using the face_det_post_process interface of the aidemo library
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

# Custom Face Gesture Task Class
class FacePoseApp(AIBase):
    def __init__(self,kmodel_path,model_input_size,rgb888p_size=[1920,1080],display_size=[1920,1080],debug_mode=0):
        super().__init__(kmodel_path,model_input_size,rgb888p_size,debug_mode)
        # kmodel path
        self.kmodel_path=kmodel_path
        # Human Face Possure Model Input Resolution
        self.model_input_size=model_input_size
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

    # Configure pre-processing operations. Use affine, Ai2d to support crop/shift/pad/resize/affine. Please open/ sdcard/app/libs/AI2D.py for specific codes
    def config_preprocess(self,det,input_image_size=None):
        with ScopedTiming("set preprocess config",self.debug_mode > 0):
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size=input_image_size if input_image_size else self.rgb888p_size
            # Calculate affine matrix and set affine preprocessing
            matrix_dst = self.get_affine_matrix(det)
            self.ai2d.affine(nn.interp_method.cv2_bilinear,0, 0, 127, 1,matrix_dst)
            # Build a preprocessing process with parameters for the preprocessing input tensor shape and the preprocessing output tensor shape
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # The result is an array of the model output, calculating the Euler angle
    def postprocess(self,results):
        with ScopedTiming("postprocess",self.debug_mode > 0):
            R,eular = self.get_euler(results[0][0])
            return R,eular

    def get_affine_matrix(self,bbox):
        # Obtaining a projection matrix for mapping the boundary box to the model input space
        with ScopedTiming("get_affine_matrix", self.debug_mode > 1):
            # Set the zoom factor
            factor = 2.7
            # Extract coordinates and dimensions from boundary boxes
            x1, y1, w, h = map(lambda x: int(round(x, 0)), bbox[:4])
            # Model input size
            edge_size = self.model_input_size[1]
            # Displacement distance, so that the model is centered in the input space and aligned with the origin
            trans_distance = edge_size / 2.0
            # Calculate the coordinates of the boundary box center
            center_x = x1 + w / 2.0
            center_y = y1 + h / 2.0
            # Calculate maximum edge length
            maximum_edge = factor * (h if h > w else w)
            # Calculate the scale ratio
            scale = edge_size * 2.0 / maximum_edge
            # Calculating the transition parameter
            cx = trans_distance - scale * center_x
            cy = trans_distance - scale * center_y
            # Creating a projection matrix
            affine_matrix = [scale, 0, cx, 0, scale, cy]
            return affine_matrix

    def rotation_matrix_to_euler_angles(self,R):
        # Convert rotation matrix (3x3 matrix) to Euler angle (pitch, yaw, roll)
        # Calculate sin(yaw)
        sy = np.sqrt(R[0, 0] ** 2 + R[1, 0] ** 2)
        if sy < 1e-6:
            # If sin(yaw) is too small, the pitch is close to ±90 degrees
            pitch = np.arctan2(-R[1, 2], R[1, 1]) * 180 / np.pi
            yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
            roll = 0
        else:
            # Calculate pitch, yaw, roll angles
            pitch = np.arctan2(R[2, 1], R[2, 2]) * 180 / np.pi
            yaw = np.arctan2(-R[2, 0], sy) * 180 / np.pi
            roll = np.arctan2(R[1, 0], R[0, 0]) * 180 / np.pi
        return [pitch,yaw,roll]

    def get_euler(self,data):
        # Get rotation matrix and Euler angle
        R = data[:3, :3].copy()
        eular = self.rotation_matrix_to_euler_angles(R)
        return R,eular

# Face gesture task class
class FacePose:
    def __init__(self,face_det_kmodel,face_pose_kmodel,det_input_size,pose_input_size,anchors,confidence_threshold=0.25,nms_threshold=0.3,rgb888p_size=[1280,720],display_size=[1920,1080],debug_mode=0):
        # Face detection model path
        self.face_det_kmodel=face_det_kmodel
        # Human Face Posture Model Path
        self.face_pose_kmodel=face_pose_kmodel
        # Face detection model input resolution
        self.det_input_size=det_input_size
        # Human Face Possure Model Input Resolution
        self.pose_input_size=pose_input_size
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
        self.face_det=FaceDetApp(self.face_det_kmodel,model_input_size=self.det_input_size,anchors=self.anchors,confidence_threshold=self.confidence_threshold,nms_threshold=self.nms_threshold,rgb888p_size=self.rgb888p_size,display_size=self.display_size,debug_mode=0)
        self.face_pose=FacePoseApp(self.face_pose_kmodel,model_input_size=self.pose_input_size,rgb888p_size=self.rgb888p_size,display_size=self.display_size)
        self.face_det.config_preprocess()

    # Run function
    def run(self,input_np):
        # Face detection
        det_boxes=self.face_det.run(input_np)
        pose_res=[]
        for det_box in det_boxes:
            # Estimates facial posture for each face detected
            self.face_pose.config_preprocess(det_box)
            R,eular=self.face_pose.run(input_np)
            pose_res.append((R,eular))
        return det_boxes,pose_res


    # Drawing Face Possure Angle Effect
    def draw_result(self,pl,dets,pose_res):
        pl.osd_img.clear()
        if dets:
            draw_img_np = np.zeros((self.display_size[1],self.display_size[0],4),dtype=np.uint8)
            draw_img=image.Image(self.display_size[0], self.display_size[1], image.ARGB8888,alloc=image.ALLOC_REF,data=draw_img_np)
            line_color = np.array([255, 0, 0 ,255],dtype=np.uint8)    #bgra
            for i,det in enumerate(dets):
                # (1) Obtaining the face posture matrix and Euler angle
                projections,center_point = self.build_projection_matrix(det)
                R,euler = pose_res[i]
                # (2) Projection of the face projection matrix through the key points and drawing the result on the image
                first_points = []
                second_points = []
                for pp in range(8):
                    sum_x, sum_y = 0.0, 0.0
                    for cc in range(3):
                        sum_x += projections[pp][cc] * R[cc][0]
                        sum_y += projections[pp][cc] * (-R[cc][1])
                    center_x,center_y = center_point[0],center_point[1]
                    x = (sum_x + center_x) / self.rgb888p_size[0] * self.display_size[0]
                    y = (sum_y + center_y) / self.rgb888p_size[1] * self.display_size[1]
                    x = max(0, min(x, self.display_size[0]))
                    y = max(0, min(y, self.display_size[1]))
                    if pp < 4:
                        first_points.append((x, y))
                    else:
                        second_points.append((x, y))
                first_points = np.array(first_points,dtype=np.float)
                aidemo.polylines(draw_img_np,first_points,True,line_color,2,8,0)
                second_points = np.array(second_points,dtype=np.float)
                aidemo.polylines(draw_img_np,second_points,True,line_color,2,8,0)
                for ll in range(4):
                    x0, y0 = int(first_points[ll][0]),int(first_points[ll][1])
                    x1, y1 = int(second_points[ll][0]),int(second_points[ll][1])
                    draw_img.draw_line(x0, y0, x1, y1, color = (255, 0, 0 ,255), thickness = 2)
            pl.osd_img.copy_from(draw_img)

    def build_projection_matrix(self,det):
        x1, y1, w, h = map(lambda x: int(round(x, 0)), det[:4])
        # Calculate the center coordinates of a boundary box
        center_x = x1 + w / 2.0
        center_y = y1 + h / 2.0
        # Define the dimensions and depth of the rear and front
        rear_width = 0.5 * w
        rear_height = 0.5 * h
        rear_depth = 0
        factor = np.sqrt(2.0)
        front_width = factor * rear_width
        front_height = factor * rear_height
        front_depth = factor * rear_width  # Depth calculated using width or height, depending on requirements
        # Define the vertex coordinates of a cube
        temp = [
            [-rear_width, -rear_height, rear_depth],
            [-rear_width, rear_height, rear_depth],
            [rear_width, rear_height, rear_depth],
            [rear_width, -rear_height, rear_depth],
            [-front_width, -front_height, front_depth],
            [-front_width, front_height, front_depth],
            [front_width, front_height, front_depth],
            [front_width, -front_height, front_depth]
        ]
        projections = np.array(temp)
        # Return to projection matrix and center coordinates
        return projections, (center_x, center_y)


if __name__=="__main__":
    # Display mode, default is "hdmi", optional "hdmi" and "lcd"
    display_mode="lcd"
    # k230 remains unchanged, k230d can be adjusted to [640,360]
    rgb888p_size = [1920, 1080]

    if display_mode=="hdmi":
        display_size=[1920,1080]
    else:
        display_size=[640, 480]
    # Face detection model path
    face_det_kmodel_path="/sdcard/examples/kmodel/face_detection_320.kmodel"
    # Human Face Posture Model Path
    face_pose_kmodel_path="/sdcard/examples/kmodel/face_pose.kmodel"
    # Other parameters
    anchors_path="/sdcard/examples/utils/prior_data_320.bin"
    face_det_input_size=[320,320]
    face_pose_input_size=[120,120]
    confidence_threshold=0.5
    nms_threshold=0.2
    anchor_len=4200
    det_dim=4
    anchors = np.fromfile(anchors_path, dtype=np.float)
    anchors = anchors.reshape((anchor_len,det_dim))

    # Initializing PipeLine, focusing only on the image resolution transmitted to AI, displayed resolution
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    fp=FacePose(face_det_kmodel_path,face_pose_kmodel_path,det_input_size=face_det_input_size,pose_input_size=face_pose_input_size,anchors=anchors,confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size)
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                img=pl.get_frame()                      # Get current frame
                det_boxes,pose_res=fp.run(img)          # Inference of the current frame
                fp.draw_result(pl,det_boxes,pose_res)   # Plot inference Effect
                pl.show_image()                         # Showing the inference effect
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        fp.face_det.deinit()
        fp.face_pose.deinit()
        pl.destroy()
```

## 4. Expected results {#4实验结果}

![person_122](../../../../../../../docs/CanaanK230/part14/part2/${images}/person_122.png)

After executing the code, the result of the face gesture estimation can be seen on the display screen.

![image-20250423173014833](../../../../../../../docs/CanaanK230/part14/part2/${images}/image-20250423173014833.png)
