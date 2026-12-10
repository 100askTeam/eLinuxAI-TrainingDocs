---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# License plate detection

## 1. Learning objective {#1学习目的}

Learn to use camera images to perform license plate detection inference.

## 2. Core code {#2核心代码}

### License plate inspection {#车牌检测类}

```
def __init__(self, kmodel_path, model_input_size, confidence_threshold=0.5, nms_threshold=0.2, rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
    super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)
    self.kmodel_path = kmodel_path
    self.model_input_size = model_input_size
    self.confidence_threshold = confidence_threshold
    self.nms_threshold = nms_threshold
    self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
    self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
    self.debug_mode = debug_mode
    self.ai2d = Ai2d(debug_mode)
    self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)
```

**`__init__`**: Initialization function for setting parameters of the license plate detection application.

- `kmodel_path`: Path of the license plate detection model.
- `model_input_size`: Input model size (usually 640x640).
- `confidence_threshold`: Confidence threshold of the test result, test boxes below this value will be ignored.
- `nms_threshold`: Threshold for non-maximum suppression (NMS) used to remove duplicate test boxes.
- `rgb888p_size`: The size of the input RGB image.
- `display_size`: Displays the size of the image.
- `debug_mode`: Debugging mode switch.
- Initialized. `Ai2d` For example, for the preprocessing of images, an input-output format is set.

### Configuration Preprocessing {#配置预处理}

```
def config_preprocess(self, input_image_size=None):
    with ScopedTiming("set preprocess config", self.debug_mode > 0):
        ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
        self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
        self.ai2d.build([1, 3, ai2d_input_size[1], ai2d_input_size[0]], [1, 3, self.model_input_size[1], self.model_input_size[0]])
```

**`config_preprocess`** The image needs to be resized, cropped, scaled, etc. to fit the input size of the model.

- using `Ai2d` of `resize` Methods for scaling input images to fit model inputs.
- `build` Methods for establishing a pre-processing process to convert input image data formats from sensor size (e.g., 1000 pixels) to sensor size (e.g., 1000 pixels). `rgb888p_size` The model is a 3D model of the 3D model.

### Post-processing {#后处理}

```
def postprocess(self, results):
    with ScopedTiming("postprocess", self.debug_mode > 0):
        det_res = aidemo.licence_det_postprocess(results, [self.rgb888p_size[1], self.rgb888p_size[0]], self.model_input_size, self.confidence_threshold, self.nms_threshold)
        return det_res
```

**`postprocess`**: Post-processing of model inference results, including non-maximum suppression (NMS) and threshold screening.

- Use `aidemo.licence_det_postprocess` Methods process the inference results, screen and process target boxes, retaining only confidence levels greater than `confidence_threshold`, and use NMS to remove the overlap box.

### Drawing results {#绘制结果}

```
def draw_result(self, pl, dets):
    with ScopedTiming("display_draw", self.debug_mode > 0):
        if dets:
            pl.osd_img.clear()  # Clear the screen
            point_8 = np.zeros((8), dtype=np.int16)
            for det in dets:
                for i in range(4):
                    x = det[i * 2 + 0] / self.rgb888p_size[0] * self.display_size[0]
                    y = det[i * 2 + 1] / self.rgb888p_size[1] * self.display_size[1]
                    point_8[i * 2 + 0] = int(x)
                    point_8[i * 2 + 1] = int(y)
                for i in range(4):
                    pl.osd_img.draw_line(point_8[i * 2 + 0], point_8[i * 2 + 1], point_8[(i + 1) % 4 * 2 + 0], point_8[(i + 1) % 4 * 2 + 1], color=(255, 0, 255, 0), thickness=4)
        else:
            pl.osd_img.clear()  # Clear screen
```

**`draw_result`**: Used to plot the test results on the screen.

- The coordinates of the detection frame are changed from the original resolution (`rgb888p_size` The display resolution is 1024 x 768 pixels. `display_size`）。
- Use `osd_img.draw_line` Drawing a detection box, which displays the results of the license plate detection in the form of a rectangular box on the screen.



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

# Custom license plate detection class
class LicenceDetectionApp(AIBase):
    # Initialization function, setting parameters for license plate detection applications
    def __init__(self, kmodel_path, model_input_size, confidence_threshold=0.5, nms_threshold=0.2, rgb888p_size=[224,224], display_size=[1920,1080], debug_mode=0):
        super().__init__(kmodel_path, model_input_size, rgb888p_size, debug_mode)  # Initialization function for calling base classes
        self.kmodel_path = kmodel_path  # Model path
        # Model input resolution
        self.model_input_size = model_input_size
        # Classification threshold
        self.confidence_threshold = confidence_threshold
        self.nms_threshold = nms_threshold
        # sensor gives AI image resolution
        self.rgb888p_size = [ALIGN_UP(rgb888p_size[0], 16), rgb888p_size[1]]
        # Display resolution
        self.display_size = [ALIGN_UP(display_size[0], 16), display_size[1]]
        self.debug_mode = debug_mode
        # Ai2d example, for implementing model preprocessing
        self.ai2d = Ai2d(debug_mode)
        # Set input and output formats and types for Ai2d
        self.ai2d.set_ai2d_dtype(nn.ai2d_format.NCHW_FMT, nn.ai2d_format.NCHW_FMT, np.uint8, np.uint8)

    # Configuring preprocessing operations, here using pad and resize, Ai2d supports crop/shift/pad/resize/affine
    def config_preprocess(self, input_image_size=None):
        with ScopedTiming("set preprocess config", self.debug_mode > 0):
            # Initializing ai2d preprocessing configuration, default sensor to AI size, can be modified by setting input_image_size
            ai2d_input_size = input_image_size if input_image_size else self.rgb888p_size
            self.ai2d.resize(nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)
            self.ai2d.build([1,3,ai2d_input_size[1],ai2d_input_size[0]],[1,3,self.model_input_size[1],self.model_input_size[0]])

    # Customize post-processing of current jobs
    def postprocess(self, results):
        with ScopedTiming("postprocess", self.debug_mode > 0):
            # Post-processing of test results
            det_res = aidemo.licence_det_postprocess(results, [self.rgb888p_size[1], self.rgb888p_size[0]], self.model_input_size, self.confidence_threshold, self.nms_threshold)
            return det_res

    # Drawing the test results on the screen
    def draw_result(self, pl, dets):
        with ScopedTiming("display_draw", self.debug_mode > 0):
            if dets:
                pl.osd_img.clear()  # Clear the screen
                point_8 = np.zeros((8), dtype=np.int16)
                for det in dets:
                    # Converting the detection frame coordinates from sensor image resolution to display resolution
                    for i in range(4):
                        x = det[i * 2 + 0] / self.rgb888p_size[0] * self.display_size[0]
                        y = det[i * 2 + 1] / self.rgb888p_size[1] * self.display_size[1]
                        point_8[i * 2 + 0] = int(x)
                        point_8[i * 2 + 1] = int(y)
                    # Drawing the detection box on the screen
                    for i in range(4):
                        pl.osd_img.draw_line(point_8[i * 2 + 0], point_8[i * 2 + 1], point_8[(i + 1) % 4 * 2 + 0], point_8[(i + 1) % 4 * 2 + 1], color=(255, 0, 255, 0), thickness=4)
            else:
                pl.osd_img.clear()  # Clear screen if no detection results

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
    kmodel_path="/sdcard/examples/kmodel/LPD_640.kmodel"
    # Other parameter settings
    confidence_threshold = 0.2
    nms_threshold = 0.2

    # Initialized PipeLine
    pl=PipeLine(rgb888p_size=rgb888p_size,display_size=display_size,display_mode=display_mode)
    pl.create()
    # Initializing Custom License Plate Detection Examples
    licence_det=LicenceDetectionApp(kmodel_path,model_input_size=[640,640],confidence_threshold=confidence_threshold,nms_threshold=nms_threshold,rgb888p_size=rgb888p_size,display_size=display_size,debug_mode=0)
    licence_det.config_preprocess()
    try:
        while True:
            os.exitpoint()
            with ScopedTiming("total",1):
                # Get current frame data
                img=pl.get_frame()
                # Inference of the current frame
                res=licence_det.run(img)
                # Drawing results to PipeLine OSD image
                licence_det.draw_result(pl,res)
                # Displaying the current drawing results
                pl.show_image()
                gc.collect()
    except Exception as e:
        sys.print_exception(e)
    finally:
        licence_det.deinit()
        pl.destroy()
```



## 4. Expected results {#4实验结果}

![image-20250423181744733](../../../../../../../docs/CanaanK230/part14/part4/${images}/image-20250423181744733.png)

The following code is used to display the license plate detection results:

![image-20250423181936241](../../../../../../../docs/CanaanK230/part14/part4/${images}/image-20250423181936241.png)
