---
sidebar_position: 5
title: "Deploy an object detection model"
description: "K230 AI - Target Detection Model Deployment"
toc_max_heading_level: 3
---

# Deploy an object detection model

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

YOLOv8 is the latest iteration of the YOLO real-time object detector series, delivering cutting-edge performance in both accuracy and speed. Building on previous YOLO versions, YOLOv8 introduces new features and optimizations that make it ideal for a wide range of target detection tasks in a wide range of applications.

Main functions:

1.  **Advanced skeletal and neck structures:** YOLOv8 uses the most advanced skeleton and neck structures, thus increasing the [Feature extraction](https://www.ultralytics.com/glossary/feature-extraction) and object detection performance.
2.  **Ultralytics head:** YOLOv8 uses an anchorless Ultralytics head, which helps to increase the accuracy and efficiency of the detection process compared to anchor-based methods.
3.  **Optimize accuracy and** Between speeds **Trade-offs:** YOLOv8 focuses on maintaining the optimal balance between accuracy and speed for real-time target detection tasks in a wide range of applications.
4.  **Various pre-training models:** YOLOv8 provides a range of pre-trained models to meet a variety of tasks and performance requirements, making it easier to find the right model for your specific use case.

The YOLOv8 series offers a variety of models, each dedicated to specific tasks in computer vision. These models are designed to meet the needs of applications ranging from object detection to [Instance splitting](https://www.ultralytics.com/glossary/instance-segmentation) The requirements of more complex tasks such as position/critical point detection, targeted object detection and classification.

Each variant of the YOLOv8 series is optimized for its respective task to ensure high performance and high accuracy. In addition, these models are compatible with a variety of operating modes, including [Inference](https://docs.ultralytics.com/zh/modes/predict/)、[Verification](https://docs.ultralytics.com/zh/modes/val/)、[Training](https://docs.ultralytics.com/zh/modes/train/) and [Output](https://docs.ultralytics.com/zh/modes/export/) The scope of the project is to provide a framework for the development of a new system that can be used at different stages of deployment and development.

## PyTorch to ONNX conversion {#pytorch到onnx转换}

1.  **Process analysis**

When selecting a target detection model, lightweight models should be chosen. Therefore, we chose yolov8n based on YOLO as the target detection model, which has smaller parameters and is more suitable for deployment on embedded devices.

![K230 Embedded AI Full Stack Development Guide - 258](../../../../../../docs/K230FullStackManual/images/image-258.png)

1.  Load pth or ckpt model to cpu
2.  Build random model input
3.  Export onnx model

&#42;&#42;Note: &#42;&#42;pth and onnx support dynamic input, but K230 model does not support dynamic input, so when exporting onnx, onnx input shape is fixed.

1.  **Implementation steps**
2.  Create a new terminal in Ubuntu and enter the following command directly in the terminal:

```text
conda activate py39_yolov8
```

1.  Enter the yolov8 model repository directory

```text
cd yolov8_model/
```

![K230 Embedded AI Full Stack Development Guide - 259](../../../../../../docs/K230FullStackManual/images/image-259.png)

Yolov8n.pt can be downloaded from the following link:

[https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8n.pt](https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8n.pt)

The code corresponding to the model is available at: [ultralytics/ultralytics at v8.2.0](https://github.com/ultralytics/ultralytics/tree/v8.2.0)

1.  Execute the conversion command, convert the python model to the onx model, and support 320\*Image input at 320 pixels:

```text
yolo export model=yolov8n.pt format=onnx imgsz=320	
```

![K230 Embedded AI Full Stack Development Guide - 260](../../../../../../docs/K230FullStackManual/images/image-260.png)

After execution, you can view the generated onnx model file in the current directory.

## Using ONNXRuntime to Inference {#使用onnxruntime进行推理}

To verify the validity of onnx, we need to use ONNXRuntime to reason on onnx, which ensures that the image is read, preprocessed, run, postprocessed, displayed and displayed.pth/ckptThe inference process is consistent.

1.  **Reading the image**

![K230 Embedded AI Full Stack Development Guide - 261](../../../../../../docs/K230FullStackManual/images/image-261.png)

```text
#Ori_img (810,1080,3), opencv reads pictures in the default format hwc, bgr
image = cv2.imread(image_path)
```

1.  **Image preprocessing**

Preprocessing build (common methods: padding&#92;_resize, crop&#92;_resize, resize, affine, normalization): refer to train.py, test.py, predict.py, and the available onx inferrence scripts.

![K230 Embedded AI Full Stack Development Guide - 262](../../../../../../docs/K230FullStackManual/images/image-262.png)

```text
def preprocess(image,input_width=320, input_height=320,mean=[0,0,0],std=[1,1,1]):"""预处理输入图像，调整大小、归一化、转换通道顺序、添加批次维度。"""# 获取原始图像尺寸orig_h, orig_w = image.shape[:2]# 计算缩放比例，保持长宽比scale = min(input_width / orig_w, input_height / orig_h)new_w = int(orig_w * scale)new_h = int(orig_h * scale)# 缩放图像resized_image = cv2.resize(image, (new_w, new_h))# 创建一个背景图像canvas = np.ones((input_height, input_width, 3),dtype=np.uint8)*128# 将缩放后的图像粘贴到背景图像中canvas[0:new_h, 0:new_w, :] = resized_image# BGR 转 RGBimg = canvas[:, :, ::-1]# 转换为 float32img = img.astype(np.float32) / 255for i in range(3):    img[:, :, i] -= mean[i]    img[:, :, i] /= std[i]# HWC 转 CHWimg = np.transpose(img, (2, 0, 1))# 添加批次维度img = np.expand_dims(img, axis=0)onnx_input=img.copy()return onnx_input, scale
```

Reference: (consistent with pth preprocessing process) Face detection preprocessing code refers to the preprocessing called in predictor.py (input shape of k230 model currently only supports fixed input, training is batch fixed input, so it can be borrowed), adds pad&#92;_to&#92;_square, resize&#92;_subact&#92;_mean processing necessary for onnx inferring, ensures onnx consistent with pth preprocessing.

![K230 Embedded AI Full Stack Development Guide - 263](../../../../../../docs/K230FullStackManual/images/image-263.png)

1.  **ONNX inference**

Preprocessed data is fed to the model, and the onx inference results are obtained.

```text
outputs = ort_session.run(None, {input_name: img_input})
```

1.  **Post-processing**

Post-processing build (common methods: softmax, loc decoding, nms, etc.): refer to test scripts such as predict.py, ready-made onx inferrence script.

```text
def postprocess(predictions, scale, original_image, conf_threshold=0.25, iou_threshold=0.45, classes=None):"""后处理推理结果，进行非极大抑制（NMS），并将检测框映射回原始图像。"""predictions = predictions[0]  # 移除批次维度predictions=np.transpose(predictions,(1,0))# 分离边界框、置信度和类别概率boxes = predictions[:, :4]  # x_center, y_center, w, hclass_scores = predictions[:, 4:]scores=np.max(class_scores,axis=1)# 计算置信度class_ids = class_scores.argmax(axis=1)# 过滤低置信度的框mask = scores > conf_thresholdboxes = boxes[mask]scores = scores[mask]class_ids = class_ids[mask]# 转换边界框格式，从 (x_center, y_center, w, h) 转为 (x1, y1, x2, y2)boxes_xy = boxes[:, :2]boxes_wh = boxes[:, 2:4]boxes_xy -= boxes_wh / 2boxes_xy = boxes_xy/scaleboxes_wh = boxes_wh/scaleboxes_xy2 = boxes_xy + boxes_whboxes = np.concatenate([boxes_xy, boxes_xy2], axis=1)# 转换为 float32 类型boxes = boxes.astype(np.float32)scores = scores.astype(np.float32)# 使用 OpenCV 的 NMS 进行非极大抑制indices = cv2.dnn.NMSBoxes(boxes.tolist(), scores.tolist(), conf_threshold, iou_threshold)# 如果没有检测到目标，返回空列表if len(indices) == 0:    return []indices = indices.flatten()detections = []for i in indices:    box = boxes[i]    score = scores[i]    class_id = class_ids[i]    detections.append({        "box": box,        "score": score,        "class_id": class_id    })return detections
```

Reference: predict.py in the target detection source code, the model input results: loc (border box), conf (scoring), coordinate points etc. are post-processed, and then the prediction box, score, coordinates are obtained.

![K230 Embedded AI Full Stack Development Guide - 264](../../../../../../docs/K230FullStackManual/images/image-264.png)

1.  **Displaying results**

Display results: Draw the results after post-processing to the original diagram.

```text
def draw_boxes(image, detections, class_names,colors):"""在图像上绘制检测框和类别标签。"""for det in detections:    box = det["box"]    score = det["score"]    class_id = det["class_id"]    x1, y1, x2, y2 = map(int, box)    label = f"{class_names[class_id]}: {score:.2f}"    # 绘制边界框    cv2.rectangle(image, (x1, y1), (x2, y2), colors[class_id], 2)    # 绘制标签    (text_width, text_height), _ = cv2.getTextSize(label, cv2.FONT_HERSHEY_SIMPLEX, 0.5, 1)    cv2.putText(image, label, (x1, y1 - 5), cv2.FONT_HERSHEY_SIMPLEX, 0.5, colors[class_id], 1)return image
```

1.  **Implementation steps**
2.  Create a new terminal in Ubuntu and enter the following command directly in the terminal:

```text
conda activate py39_yolov8
```

1.  Go to the ONNX Deductive Source Code Directory

```text
cd k230_sdk/src/reference/yolov8_Analysis/detect/
```

1.  Copy the ONNX model to the current directory

```text
cp ~/yolov8_model/yolov8n.onnx .
```

![K230 Embedded AI Full Stack Development Guide - 265](../../../../../../docs/K230FullStackManual/images/image-265.png)

1.  Execute onnx inference procedure

```text
python test_det_onnx.py
```

![K230 Embedded AI Full Stack Development Guide - 266](../../../../../../docs/K230FullStackManual/images/image-266.png)

The program will read ../test-images/bus.pgThe image is then processed and the resulting image is saved as onnx&#92;_det&#92;_result.jpg in the current directory.

![K230 Embedded AI Full Stack Development Guide - 267](../../../../../../docs/K230FullStackManual/images/image-267.png)

## ONNX to Kmodel conversion {#onnx到kmodel转换}

The target detector onnx model, compiled by nncase, can generate model kmodel that reasoned on k230, and kmodel needs to call nncase **Compile Model APIs (Python)**。

1.  **Configuration of the kmodel parameters**

**1.1 Compile parameters: CompileOptions**

| Parameter category | Parameter name |
| --- | --- |
| Compile target parameters | target |
| Pre-treatment parameters | input_shape, input_layout, swapRB, input_type, input_range, mean, std, etc. |
| Post-processing parameters | output_layout |

**Compilation of target parameters:**

```text
# Specify the compilation target, e.g. 'cpu', 'k230'
compile_options.target = args.target
```

1.  target = “cpu”, generates a kmodel that is inferred on the CPU, without quantification;
2.  target = "k230", which generates a kmodel inferred on k230(kpu), at which point the model is quantified (default uint8 quantification);

**Pre-treatment parameters**: Because the pre-treatment parameters are complex, we will focus on the commonly used pre-treatment parameters.

```text
# Whether to enable preprocessing, default is False
compile_options.preprocess = True
```

1.  Preprocess parameters (preprocess = False, no preprocessing, kmodel ≈ onnx)
2.  Preprocess parameters (if preprocess = True, kmodel ≈ preprocess + onnx, then kmodel contains the preprocess settings, these preprocesses are calculated in the KPU, which is faster, so it is best to put as many preprocesses as possible on kmodel)

| Pre-treatment operation type | Related parameters |
| --- | --- |
| Transpose | input_shape、input_layout |
| SwapRB | swapRB |
| Dequantize | input_type、input_range |
| Normalization | mean、std |

**Transpose parameter**：

```text
# Shape 320*320compile_options.input_shape =input_shape
compile_options.input_layout = "NCHW"
```

**Real inference time** The target detection onx input layout: NCHW, shape is\[1, 3, 320, 320\] So input&#92;_layout = "NCHW", input&#92;_shape =\[1, 3, 320, 320\]

**SwapRB parameters:**

```text
compile_options.swapRB = False
```

swapRB: Whether to invert data in the channel dimension, default is False

```text
# The model input format is 'uint8' or 'float32' compile_options.input_type = 'uint8' # If the input is 'uint8', the input range after reverse quantification compile_options.input_range = [0, 1]
```

Related parameters:

-   input&#92;_type: corresponds to the actual input data type of kmodel; **If preprocess is True, it must be specified as "uint8" or "float32"**。
-   input&#92;_range: Specifies the range of the input data after reverse quantification **Floating point number range**；**If preprocess is True and input&#92;_type is uint8, then the following must be specified:**。
-   Analytical notes:
-   If kmodel input&#92;_type is float32, no reverse quantification
-   If kmodel input&#92;_type is uint8, range is\[0,255\], when input&#92;_range\[0,255\] then the counter-quantification effect is simply a type conversion that converts uint8 data to float32
-   If kmodel input&#92;_type is uint8, range is\[0,255\], when input&#92;_range\[0,1\] The reverse quantification converts the constants to\[0.0,1.0\] Number of floating points
-   **Real inference time** The objective is to detect kmodel actual input from sensor, data type is uint8, so input&#92;_type = 'uint8', input&#92;_range = \[0,255\] or\[0,1\] Anything.

**Normalization parameter**：

```text
compile_options.mean = [0, 0, 0] compile_options.std = [1, 1, 1]
```

-   mean: Preprocesses standardized parameter mean, default is\[0,0,0\]
-   std: preprocess standardized parameter variance, default is\[1,1,1\]

&#42;&#42;1.2 Import parameters: ImportOptions
&#42;&#42; Class ImportOptions, which configures the nncase import options, is rarely set separately and uses default parameters.

```text
model_content = read_model_file(model_file)import_options = nncase.ImportOptions()compiler.import_onnx(model_content, import_options)
```

**1.3 Quantifying parameters after training: PTQTensorOptions**

Post Training Quantization (PTQ), PTQ is a method of maintaining model accuracy while reducing the computing resources required for inference by mapping model weights from float32 to uint8 or uint16; when target = "k230", PTQ is a mandatory parameter, defaulting to uint8 quantification.

Using uint8 quantification can meet the target detection accuracy requirements, so use default uint8 quantification; correction sets are 100; assuming that it takes a long time to generate a kmodel using 100 correction sets, the correction sets can be reduced appropriately.

```text
ptq_options = nncase.PTQTensorOptions()ptq_options.samples_count = 100
#ptq_options.set_tensor_data(generate_data_ramdom(input_shape, ptq_options.samples_count))ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))compiler.use_ptq(ptq_options)
```

1.  **Preparing the correction set**

```text
因为生成kmodel时，使用了后处理量化，因此需要准备校正集。使用少量校正集计算量化因子，可以快速得到量化模型。使用该量化模型进行预测，可在保证模型准确性的同时，减少计算量、降低计算内存、减小模型大小。
校正集一般选用验证集的100张图片即可，目标检测模型的验证集coc128_val，故选用coco128_val的100张图像作为校正集。
```

**Note:**

1.  If kmodel **It takes a long time to generate** Or, if the validation set is small, try with less than 100 data
2.  generate&#92;_data function, generated data format, required **As much as possible** Consistent with the data format fed to kmodel during actual inference, otherwise generating kmodel will be problematic.

```text
def generate_data(shape, batch, calib_dir):img_paths = [os.path.join(calib_dir, p) for p in os.listdir(calib_dir)]data = []for i in range(batch):    assert i < len(img_paths), "calibration images not enough."    img_data = Image.open(img_paths[i]).convert('RGB')    img_data = img_data.resize((shape[3], shape[2]), Image.BILINEAR)    img_data = np.asarray(img_data, dtype=np.uint8)    img_data = np.transpose(img_data, (2, 0, 1))    data.append([img_data[np.newaxis, ...]])return np.array(data)
```

1.  **Implementation steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 268](../../../../../../docs/K230FullStackManual/images/image-268.png)

Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 269](../../../../../../docs/K230FullStackManual/images/image-269.png)

Enter the source directory of the kmodel converter

```text
cd src/reference/yolov8_Analysis/detect/
```

![K230 Embedded AI Full Stack Development Guide - 270](../../../../../../docs/K230FullStackManual/images/image-270.png)

Install nncase related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

Install the additional libraries needed for yolov8 model conversion

```text
pip install -r requirements.txt
```

Implement model conversion procedures

```text
python to_kmodel.py --target k230 --model ./yolov8n.onnx --dataset ../test --input_width 320 --input_height 320 --ptq_option 0
```

![K230 Embedded AI Full Stack Development Guide - 271](../../../../../../docs/K230FullStackManual/images/image-271.png)

After execution, the generated yolov8n.kmodel model file can be seen in the current directory. The generated kmodel is shown as follows:

```text
-rw-r--r-- 1 root root 3495944 Dec  5 15:56 yolov8n.kmodel
```

## Verification with K230Runtime {#使用k230runtime进行验证}

1.  **Simulator validation kmodel**

Simulator: simulates the inference process of kmodel on k230 on PC side, for comparing the consistency of kmodel and onnx outputs;

**1.1 Generating input.bin**

Before using the Simulator to validate kmodel, you need to prepare the input file. Since kmodel includes some preprocessing, you need to generate onnx&#92;_input.bin and kmodel&#92;_input.bin for the same image with different preprocessing.

![K230 Embedded AI Full Stack Development Guide - 272](../../../../../../docs/K230FullStackManual/images/image-272.png)

**Notes**: Generate the preprocessing needed by kmodel&#92;_input.bin because the generated kmodel contains some preprocessing ≈ Generate the preprocessing needed by onx&#92;_input.bin - Preprocessing contained in kmodel (transpose, dequantize, normalization, swapRB preprocessing in face detection kmodel)

1.  Dimension extensions can be omitted (bin files can be reshaped when read, and omitted when generated).
2.  Why is it not necessary to dequantize and normalize kmodel&#92;_input.bin?
3.  Why do you need to generate kmodel&#92;_input.bin need bgr-&#62;rgb? When generating face detection kmodel, due to the actual need, preprocessing opened swapRB switch, used for rgb-&#62;bgr, correspondingly, when generating kmodel&#92;_input.bin, it is necessary to first convert data to rgb sequence;
4.  Transpose is also placed in kmodel, why do we still need to transpose kmodel&#92;_input.bin? Since kmodel is generated, if the preprocessing switch is turned on, the relevant parameters for transpose must be set, we face detection kmodel's actual input is &#92;&#96;NCHW&#92;&#96;, input&#92;_layout is set to &#92;&#96;NCHW&#92;&#96;, both are consistent, so transpose is NCHW2NCHW, in fact, no conversion.

**The process of generating input.bin:**(in the preprocessing method of the onnx inference)

Code position:

```text
k230_sdk/src/reference/K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_inference/face_detection/face_detector.py
```

![K230 Embedded AI Full Stack Development Guide - 273](../../../../../../docs/K230FullStackManual/images/image-273.png)

![K230 Embedded AI Full Stack Development Guide - 274](../../../../../../docs/K230FullStackManual/images/image-274.png)

**1.2 Simulator validation**

For the same image, generate different onnx&#92;_input.bin and kmodel&#92;_input.bin using different preprocessing,

1.  Feed onnx&#92;_input.bin to onnx, and onnx infers cpu&#92;_results;
2.  Will kmodel &#92; _input.bin Here. kmodel After Simulator's inference, nncase &#92; _results ；
3.  Calculates the cosine similarity of cpu&#92;_results and nncase &#92;_results, and determines whether the resulting kmodel is correct by the size of the similarity.

```text
# mobile_retinaface_onnx_simu_640.py
import os
import copy
import argparse
import numpy as np
import onnx
import onnxruntime as ort
import nncase
def read_model_file(model_file):
with open(model_file, 'rb') as f:
    model_content = f.read()
return model_content
def cosine(gt, pred):
return (gt @ pred) / (np.linalg.norm(gt, 2) * np.linalg.norm(pred, 2))
def main():
parser = argparse.ArgumentParser(prog="nncase")
parser.add_argument("--target", type=str, help='target to run')
parser.add_argument("--model", type=str, help='original model file')
parser.add_argument("--model_input", type=str, help='input bin file for original model')
parser.add_argument("--kmodel", type=str, help='kmodel file')
parser.add_argument("--kmodel_input", type=str, help='input bin file for kmodel')
args = parser.parse_args()
# 1. Onnx inference, get cpu_results
ort_session = ort.InferenceSession(args.model)
output_names = []
model_outputs = ort_session.get_outputs()
for i in range(len(model_outputs)):
    output_names.append(model_outputs[i].name)
model_input = ort_session.get_inputs()[0]
  
model_input_name = model_input.name
model_input_type = np.float32
model_input_shape = model_input.shape
print('onnx_input：',model_input_shape)
model_input_data = np.fromfile(args.model_input, model_input_type).reshape(model_input_shape)
cpu_results = []
cpu_results = ort_session.run(output_names, { model_input_name : model_input_data })
    
# 2. Simulator ' s inference, obtained nncase_results
# create Simulator
sim = nncase.Simulator()
# read kmodel
kmodel = read_model_file(args.kmodel)
# load kmodel
sim.load_model(kmodel)
# read input.bin
input_shape = [1, 3, 640, 640]
dtype = sim.get_input_desc(0).dtype
input = np.fromfile(args.kmodel_input, dtype).reshape(input_shape)
# set input for Simulator
sim.set_input_tensor(0, nncase.RuntimeTensor.from_numpy(input))
# Simulator inference
nncase_results = []
sim.run()
for i in range(sim.outputs_size):
    nncase_result = sim.get_output_tensor(i).to_numpy()
    # print("nncase_result:",nncase_result)
    input_bin_file = 'bin/face_det_{}_{}_simu.bin'.format(i,args.target)
    nncase_result.tofile(input_bin_file)
    nncase_results.append(copy.deepcopy(nncase_result))
# 3. Calculate the similarity of onnx and simulator
for i in range(sim.outputs_size):
    cos = cosine(np.reshape(nncase_results[i], (-1)), np.reshape(cpu_results[i], (-1)))
    print('output {0} cosine similarity : {1}'.format(i, cos))
if __name__ == '__main__':
main()
```

 -
The above script can satisfy most of the comparison validation for onx and its kmodel, usually without much modification. Just change &#92;&#96;input&#92;_shape&#92;&#96; to fit the actual input size of the model.

1.  **Simulator validation kmodel execution steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 275](../../../../../../docs/K230FullStackManual/images/image-275.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 276](../../../../../../docs/K230FullStackManual/images/image-276.png)

1.  Enter the source directory of the kmodel validator

```text
cd src/reference/yolov8_Analysis/detect/
```

1.  Install nncase related library and model validation library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
pip install opencv-python==4.10.0.82
pip install opencv-python-headless
pip install onnx
pip install onnxruntime
pip install onnxsim
pip install --upgrade onnxruntime
```

1.  Generate binary files needed for testing

```text
python save_bin.py --image ../test-images/bus.jpg --input_width 320 --input_height 320
```

![K230 Embedded AI Full Stack Development Guide - 277](../../../../../../docs/K230FullStackManual/images/image-277.png)

1.  Add Simulator Environment Variables

```text
export NNCASE_PLUGIN_PATH=$NNCASE_PLUGIN_PATH:/usr/local/lib/python3.8/dist-packages/
export PATH=$PATH:/usr/local/lib/python3.8/dist-packages/
source /etc/profile
```

1.  Implement model validation procedures

```text
python simulate.py --model yolov8n.onnx --model_input onnx_input_float32.bin --kmodel yolov8n.kmodel --kmodel_input kmodel_input_uint8.bin --input_width 320 --input_height 320
```

![K230 Embedded AI Full Stack Development Guide - 278](../../../../../../docs/K230FullStackManual/images/image-278.png)

In general, the higher the similarity of the onnx and Simulator cosine, the better, usually above 0.99 is satisfied; if it is less than 0.99, but above 0.96, it can be verified by further onboard inference whether the generated kmodel meets the actual effect requirements.

## Using K230Runtime to inference {#使用k230runtime进行推理}

![K230 Embedded AI Full Stack Development Guide - 279](../../../../../../docs/K230FullStackManual/images/image-279.png)

Code position:

k230\_sdk/src/reference/ai\_poc/object\_detect\_yolov8n

```text
├── ai_base.cc                  #AI base class, install KPU (K230) runtime API, simplify kmodel related operations
├── ai_base.h
├── CMakeLists.txt
├── ob_det.cc           #yolov8 target detection demo, preprocessing, kmodel inference, postprocessing
├── ob_det.h
├── main.cc                     #Yolov8 Target Testing Demo Main Process
├── README.md
├── scoped_timing.hpp           #Time class
├── utils.cc                    #Tool class, install common functions and AI2D runtime APIs, simplify preprocessing operations
```

The K230Runtime is used to infer kmodel, which requires detailed knowledge of the K230Runtime documentation. To simplify the inferrence process, the K230Runtime interface is packaged, where ai&#92;_base.cc, scope&#92;_timing.hpp, utils.cc, vi&#92;_vo.h are installed methods that do not require modification; face&#92;_detection.cc is already implemented in the face detection demo, copy it directly; Face&#92;_recognition.cc simply copies face&#92;_detection.cc and modifies the corresponding construct functions, pre&#92;_process, and post&#92;_process.

1.  **Read a picture or video frame**
2.  **Reading the image**

```text
cv::Mat ori_img = cv::imread(xxx);
```

1.  **Read video frames**

Example of reading video frame:

K230\_AI\_Demo\_Development\_Process\_Analysis\\kmodel\_related\\kmodel\_inference\\test\_demo\\test\_vi\_vo

1.  **Image preprocessing**

&#42;&#42; Background knowledge: &#42;&#42; Without changing the parameters, &#92;&#96;ai2d&#92;_builder&#92;_&#92;&#96; can be called repeatedly; parameter changes require the creation of a new &#92;&#96;ai2d&#92;_builder&#92;_&#92;&#96;.

For image preprocessing: Because different images have different sizes, the AI2D parameters change every time for the padding&#92;_resize method, so it is necessary to recall Utils::padding&#92;_resize&#92;_one&#92;_side to create a new &#92;&#96;ai2d&#92;_builder&#92;_&#92;&#96; to preprocess.

![K230 Embedded AI Full Stack Development Guide - 280](../../../../../../docs/K230FullStackManual/images/image-280.png)

For video stream preprocessing: since the different frames have the same size, the padding value is not changed; therefore, for the 'padding&#92;_resize' method, the AI2D parameter remains unchanged, and after copying the image of a new frame to 'ai2d&#92;_in&#92;_tensor&#92;_', it is sufficient to call 'ai2d&#92;_builder&#92;_-&#62;invoke' (the 'ai2d&#92;_builder&#92;_' function has already been constructed in the target detection constructor function).

Examples of image pre-processing for detection:

```text
void OBDet::pre_process(cv::Mat ori_img)
{
ScopedTiming st(model_name_ + " pre_process image", debug_mode_);
std::vector<uint8_t> chw_vec;
Utils::bgr2rgb_and_hwc2chw(ori_img, chw_vec); //Convert BGR image from hwc to chw
Utils::resize({ori_img.channels(), ori_img.rows, ori_img.cols}, chw_vec, ai2d_out_tensor_);//对chw数据进行resize
// auto vaddr_out_buf = ai2d_out_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
// unsigned char *output = reinterpret_cast<unsigned char *>(vaddr_out_buf.data());
// Utils::dump_color_image("input_color.png", {input_shapes_[0][3],input_shapes_[0][2]},output);
}
```

Examples of preprocessing for video stream detection:

```text
void OBDet::pre_process()
{
ScopedTiming st(model_name_ + " pre_process video", debug_mode_);
size_t isp_size = isp_shape_.channel * isp_shape_.height * isp_shape_.width;
auto buf = ai2d_in_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();
memcpy(reinterpret_cast<char *>(buf.data()), (void *)vaddr_, isp_size);
hrt::sync(ai2d_in_tensor_, sync_op_t::sync_write_back, true).expect("sync write_back failed");
ai2d_builder_->invoke(ai2d_in_tensor_, ai2d_out_tensor_).expect("error occurred in ai2d running");
}
```

1.  **kmodel end-side model inference**

**Background knowledge:**

&#42;&#42;AIBase brief: &#42;&#42;AIBase mainly packages KPU related operations, including loading kmodel on AI devices (such as k230), setting kmodel input data, executingkpu/cpuComputing, obtaining kmodel output data, etc., the AIBase encapsulation simplifies the KPU call process.

Target detection kmode inference:

```text
//ai_base.cc
void AIBase::run()
{
ScopedTiming st(model_name_ + " run", debug_mode_);
kmodel_interp_.run().expect("error occurred in running model");
}
void AIBase::get_output()
{
ScopedTiming st(model_name_ + " get_output", debug_mode_);
p_outputs_.clear();
for (int i = 0; i < kmodel_interp_.outputs_size(); i++)
{
    auto out = kmodel_interp_.output_tensor(i).expect("cannot get output tensor");
    auto buf = out.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
    float *p_out = reinterpret_cast<float *>(buf.data());
    p_outputs_.push_back(p_out);
}
}
//face_detection.cc
void FaceDetection::inference()
{
this->run();
this->get_output();
}
//main.cc, check kmodel inferences for correctness: we have already verified using simulator
......
FaceDetection fd;
fd.inference();
......
```

1.  **inference the results after processing**

![K230 Embedded AI Full Stack Development Guide - 281](../../../../../../docs/K230FullStackManual/images/image-281.png)

**c++ postprocessing (see code for details):**

```text
//face_detection.cc
void FaceDetection::post_process(FrameSize frame_size, vector<FaceDetectionInfo> &results)
{
ScopedTiming st(model_name_ + " post_process", debug_mode_);
if (debug_mode_ > 3)
{
 //Verify the correctness of the post-processing process: eliminate pre-processing, model inference, directly take Simulator kmodel data, judge the correctness of the post-processing code.
 ......
}
else
{
    filter_confs(p_outputs_[1]);
    filter_locs(p_outputs_[0]);
    filter_landms(p_outputs_[2]);
 }
std::sort(confs_.begin(), confs_.end(), nms_comparator);
nms(results);
transform_result_to_src_size(frame_size, results);
}
```

![K230 Embedded AI Full Stack Development Guide - 282](../../../../../../docs/K230FullStackManual/images/image-282.png)

The kmodel inference process after the ordering is more suitable for C++ code.

**Face recognition post-processing code:**

```text
//face_detection.cc
void FaceDetection::post_process(FrameSize frame_size, vector<FaceDetectionInfo> &results)
{
ScopedTiming st(model_name_ + " post_process", debug_mode_);
if (debug_mode_ > 2)
{
    //Verify the correctness of the post-processing process: eliminate pre-processing, model inference, directly take Simulator kmodel data, judge the correctness of the post-processing code.
    vector<float> out0 = Utils::read_binary_file<float>("../debug/face_det_0_k230_simu.bin");
    vector<float> out1 = Utils::read_binary_file<float>("../debug/face_det_1_k230_simu.bin");
    vector<float> out2 = Utils::read_binary_file<float>("../debug/face_det_2_k230_simu.bin");
    filter_confs(out1.data());
    filter_locs(out0.data());
    filter_landms(out2.data());
}
else
{
    filter_confs(p_outputs_[1]);
    filter_locs(p_outputs_[0]);
    ilter_landms(p_outputs_[2]);
}
std::sort(confs_.begin(), confs_.end(), nms_comparator);
nms(results);
transform_result_to_src_size(frame_size, results);
}
/********************Based on the detection threshold kmodel data results***********************/
void FaceDetection::filter_confs(float *conf)
{
NMSRoiObj inter_obj;
confs_.clear();
for (uint32_t roi_index = 0; roi_index < objs_num_; roi_index++)
{
    float score = conf[roi_index * CONF_SIZE + 1];
    if (score > obj_thresh_)
    {
        inter_obj.ori_roi_index = roi_index;
        inter_obj.before_sort_conf_index = confs_.size();
        inter_obj.confidence = score;
        confs_.push_back(inter_obj);
    }
}
}
void FaceDetection::filter_locs(float *loc)
{
boxes_.clear();
boxes_.resize(confs_.size());
int roi_index = 0;
for (uint32_t conf_index = 0; conf_index < boxes_.size(); conf_index++)
{
    roi_index = confs_[conf_index].ori_roi_index;
    int start = roi_index * LOC_SIZE;
    for (int i = 0; i < LOC_SIZE; ++i)
    {
        boxes_[conf_index][i] = loc[start + i];
    }
}
}
void FaceDetection::filter_landms(float *landms)
{
landmarks_.clear();
landmarks_.resize(confs_.size());
int roi_index = 0;
for (uint32_t conf_index = 0; conf_index < boxes_.size(); conf_index++)
{
    roi_index = confs_[conf_index].ori_roi_index;
    int start = roi_index * LAND_SIZE;
    for (int i = 0; i < LAND_SIZE; ++i)
    {
        landmarks_[conf_index][i] = landms[start + i];
    }
}
}
/********************Based on the anchor decoding detection box, five points***********************/
Bbox FaceDetection::decode_box(int obj_index)
{
float cx, cy, w, h;
int box_index = confs_[obj_index].before_sort_conf_index;
int anchor_index = confs_[obj_index].ori_roi_index;
cx = boxes_[box_index][0];
cy = boxes_[box_index][1];
w = boxes_[box_index][2];
h = boxes_[box_index][3];
cx = g_anchors[anchor_index][0] + cx * 0.1 * g_anchors[anchor_index][2];
cy = g_anchors[anchor_index][1] + cy * 0.1 * g_anchors[anchor_index][3];
w = g_anchors[anchor_index][2] * std::exp(w * 0.2);
h = g_anchors[anchor_index][3] * std::exp(h * 0.2);
Bbox box;
box.x = cx - w / 2;
box.y = cy - h / 2;
box.w = w;
box.h = h;
return box;
}
SparseLandmarks FaceDetection::decode_landmark(int obj_index)
{
SparseLandmarks landmark;
int landm_index = confs_[obj_index].before_sort_conf_index;
int anchor_index = confs_[obj_index].ori_roi_index;
for (uint32_t ll = 0; ll < 5; ll++)
{
    landmark.points[2 * ll + 0] = g_anchors[anchor_index][0] + landmarks_[landm_index][2 * ll + 0] * 0.1 * g_anchors[anchor_index][2];
    landmark.points[2 * ll + 1] = g_anchors[anchor_index][1] + landmarks_[landm_index][2 * ll + 1] * 0.1 * g_anchors[anchor_index][3];
}
return landmark;
}
/********************IOU Calculations***********************/
float FaceDetection::overlap(float x1, float w1, float x2, float w2)
{
float l1 = x1 - w1 / 2;
float l2 = x2 - w2 / 2;
float left = l1 > l2 ? l1 : l2;
float r1 = x1 + w1 / 2;
float r2 = x2 + w2 / 2;
float right = r1 < r2 ? r1 : r2;
return right - left;
}
float FaceDetection::box_intersection(Bbox a, Bbox b)
{
float w = overlap(a.x, a.w, b.x, b.w);
float h = overlap(a.y, a.h, b.y, b.h);
if (w < 0 || h < 0)
    return 0;
return w * h;
}
float FaceDetection::box_union(Bbox a, Bbox b)
{
float i = box_intersection(a, b);
float u = a.w * a.h + b.w * b.h - i;
return u;
}
float FaceDetection::box_iou(Bbox a, Bbox b)
{
return box_intersection(a, b) / box_union(a, b);
}
/********************nms***********************/
void FaceDetection::nms(vector<FaceDetectionInfo> &results)
{
// nms
for (int conf_index = 0; conf_index < confs_.size(); ++conf_index)
{
    if (confs_[conf_index].confidence < 0)
        continue;
    FaceDetectionInfo obj;
    obj.bbox = decode_box(conf_index);
    obj.sparse_kps = decode_landmark(conf_index);
    obj.score = confs_[conf_index].confidence;
    results.push_back(obj);
    for (int j = conf_index + 1; j < confs_.size(); ++j)
    {
        if (confs_[j].confidence < 0)
            continue;
        Bbox b = decode_box(j);
        if (box_iou(obj.bbox, b) >= nms_thresh_) // iou greater than nms threshold, after which the loop will be ignored
            confs_[j].confidence = -1;
    }
}
}
/********************Converting the face detection results to the original image***********************/
void FaceDetection::transform_result_to_src_size(FrameSize &frame_size, vector<FaceDetectionInfo> &results)
{
// transform result to dispaly size
int max_src_size = std::max(frame_size.width, frame_size.height);
for (int i = 0; i < results.size(); ++i)
{
    auto &l = results[i].sparse_kps;
    for (uint32_t ll = 0; ll < 5; ll++)
    {
        l.points[2 * ll + 0] = l.points[2 * ll + 0] * max_src_size;
        l.points[2 * ll + 1] = l.points[2 * ll + 1] * max_src_size;
    }
    auto &b = results[i].bbox;
    float x0 = b.x * max_src_size;
    float x1 = (b.x + b.w) * max_src_size;
    float y0 = b.y * max_src_size;
    float y1 = (b.y + b.h) * max_src_size;
    x0 = std::max(float(0), std::min(x0, float(frame_size.width)));
    x1 = std::max(float(0), std::min(x1, float(frame_size.width)));
    y0 = std::max(float(0), std::min(y0, float(frame_size.height)));
    y1 = std::max(float(0), std::min(y1, float(frame_size.height)));
    b.x = x0;
    b.y = y0;
    b.w = x1 - x0;
        b.h = y1 - y0;
}
}
```

**Extension:**

Detection post-processing is written in a comparatively complex way, so we give some example code for common detection models.

1.  \- **retinaface**：[Face check. _process](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/face_detection/face_detection.cc)
2.  \- **yolov5**：[Falling testpost _process](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/falldown_detect/falldown_detect.cc)
3.  \- **yolov8**：[Head checkpost&#92;_process](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/head_detection/head_detection.cc)
4.  **Displaying results**

**Examples of displaying results:**

K230\_AI\_Demo\_Development\_Process\_Analysis\\kmodel\_related\\kmodel\_inference\\test\_demo\\test\_vi\_vo

1.  **Implementation steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 283](../../../../../../docs/K230FullStackManual/images/image-283.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 284](../../../../../../docs/K230FullStackManual/images/image-284.png)

```text
make CONF=k230_canmv_dongshanpi_defconfig prepare_memory
```

Configuring the Development Board Environment Variables

![K230 Embedded AI Full Stack Development Guide - 285](../../../../../../docs/K230FullStackManual/images/image-285.png)

1.  Enter the source code directory of kmodel

```text
cd src/reference/ai_poc/
```

1.  Execute compile script

```text
./build_app.sh object_detect_yolov8n
```

After the compilation is complete, the executable and the accompanying test files can be found in the k230&#92;_bin/object&#92;_detect&#92;_yolov8 directory.

![K230 Embedded AI Full Stack Development Guide - 286](../../../../../../docs/K230FullStackManual/images/image-286.png)

1.  Exit the docker environment

```text
exit
```

1.  Go to the yolov8 executable directory and use adb to transfer the executable to the development board

```text
cd src/reference/ai_poc/k230_bin/
adb push object_detect_yolov8n /sharefs	
```

![K230 Embedded AI Full Stack Development Guide - 287](../../../../../../docs/K230FullStackManual/images/image-287.png)

1.  Go to the yolov8 model conversion directory and transfer the converted model to the development board

```text
cd ../../yolov8_Analysis/detect/
adb push yolov8n.kmodel /sharefs/object_detect_yolov8n/
```

![K230 Embedded AI Full Stack Development Guide - 288](../../../../../../docs/K230FullStackManual/images/image-288.png)

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Enter the executable directory in the development board

```text
cd /sharefs/object_detect_yolov8n/
```

![K230 Embedded AI Full Stack Development Guide - 289](../../../../../../docs/K230FullStackManual/images/image-289.png)

1.  Enforcement procedures

1) Single picture inference

```text
./ob_det.elf yolov8n_320.kmodel 0.5 0.6 bus.jpg 0
```

![K230 Embedded AI Full Stack Development Guide - 290](../../../../../../docs/K230FullStackManual/images/image-290.png)

After the inference is completed, an image of the inference result object&#92;_det.jpg is generated in the current directory. The image of the inference result generated by the development board can be obtained on the Ubuntu side using ADB:

```text
adb pull /sharefs/object_detect_yolov8n/object_det.jpg
```

![K230 Embedded AI Full Stack Development Guide - 291](../../../../../../docs/K230FullStackManual/images/image-291.png)

2) Video stream inference

```text
./ob_det.elf yolov8n.kmodel 0.5 0.6 None 0
```

After executing the program, you can see the video stream of the model yolov8 on the display.

![K230 Embedded AI Full Stack Development Guide - 292](../../../../../../docs/K230FullStackManual/images/image-292.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
