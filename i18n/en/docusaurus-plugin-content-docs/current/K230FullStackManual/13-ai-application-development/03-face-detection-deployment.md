---
sidebar_position: 3
title: "Deploy a face detection model"
description: "K230 AI - Face Detection Model Deployment Practice"
toc_max_heading_level: 3
---

# Deploy a face detection model

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

For Pytoch, the AI development process based on K230 consists of two components: training and deployment, including the Pytorch training model, which includes PyTorch to ONNX conversion, the use of ONNXRuntime for inference, ONNX to kmodel conversion, and the use of K230Runtime for inference.

1.  PyTorch training model:

Use the PyTorch framework to define and train face detection and face recognition models. After training, save model parameters to a .pth file.

1.  PyTorch to ONNX conversion:

Using the PyTorch tool, the trained model is converted to ONNX format. This step will optimize some of the network structure.

1.  Use ONNXRuntime to reason:

The ONNX model is loaded on the PC and the inference is performed using ONNXRuntime to verify the correctness and performance of the ONNX model. The main processes of ONNXRuntime inference include preprocessing, execution, and postprocessing.

1.  ONNX to kmodel conversion:

Using the K230-supported conversion tool, convert the ONNX model to the K230-available kmodel format. This step optimizes the model for K230 and generates a model that runs efficiently on K230.

1.  Using K230Runtime to reason:

Load kmodel on K230 and use K230Runtime to reason. This ensures that the model runs on K230. The main processes of K230Runtime inference include preprocessing, execution, and postprocessing.

![K230 Embedded AI Full Stack Development Guide - 166](../../../../../../docs/K230FullStackManual/images/image-166.png)

The whole process achieved seamless deployment from PC to K230 by optimizing the PyTorch model through the intermediate ONNX format to the K230-compatible kmodel format.pth/ckpt-&#62;onnx-&#62;kmodel, model file has 3 file formats, various file formats correspond to the inference process one by one, so after conversion, we need to verify the accuracy of the conversion model under the corresponding inference process.

Running environment: Windows 7

```text
├── onnx_related               
├── onnx_export            #Export onx
│   ├── face_detection_convert_to_onnx.py       #Corresponds to 3.1.1
│   ├── face_recognition_convert_to_onnx.py
│   └── readme.txt
└── onnx_inference         #Onnx inference Process
    ├── face_detection     #Face detection onx inference process   #corresponds to 3.1.2
    └── face_recognition   #Face Recognition Onnx inference Process
```

&#92;# Compilation environment: k230 compilation environment, run environment: K230 development board

```text
├── kmodel_related     
│   ├── kmodel_export         #Export kmodel,
│   │   ├── build_model.sh    #Generate kmodel script
│   │   ├── face_detection    #Corresponds to 3.1.3+3.1.4.1 (both written in Python, for the sake of simplicity, put them together, logically put them to 3.1.4)
│   │   ├── face_recognition
│   │   ├── k230_kmodel       #Generate kmodel
│   │   └── k230_utils        #Generate other supporting files, bin, images, etc.
│   └── kmodel_inference      #kmodel inference             
│       ├── build_app.sh      #Generate executable file scripts
│       ├── cmake
│       ├── CMakeLists.txt
│       ├── face_detection    #Face detection kmodel inference process, corresponding to 3.1.4.2+3.1.4.3 (both written in C++)
│       ├── face_recognition  #Face Recognition kmodel inference Process
│       ├── k230_bin          #Generated executable files, kmodel, onboard execution scripts, etc.
│       ├── main_nncase       #kmodel onboard validation tool
│       ├── shell
│       └── test_demo  
```

Face detection is a search for any given image using a certain strategy to determine whether it contains a face, and if so, return the face detection box, the five-point key. [https://github.com/biubug6/Pytorch\_Retinaface](https://github.com/biubug6/Pytorch_Retinaface)

![K230 Embedded AI Full Stack Development Guide - 167](../../../../../../docs/K230FullStackManual/images/image-167.png)

## PyTorch to ONNX conversion {#pytorch到onnx转换}

1.  **Model conversion process**

When choosing a face detection model, lightweight models should be chosen, and backbone parameters are generally smaller than resnet50. Therefore, we chose RetinaFace based on MobileNetV1 as a face detection model.

1.  Load pth or ckpt model to cpu
2.  Build random model input
3.  Export onnx model

&#42;&#42;Note: &#42;&#42;pth and onnx support dynamic input, but K230 model does not support dynamic input, so when exporting onnx, onnx input shape is fixed.

![K230 Embedded AI Full Stack Development Guide - 168](../../../../../../docs/K230FullStackManual/images/image-168.png)

1.  **Model Transformation Implementation Steps**
2.  Create a new terminal in Ubuntu and activate the conda face-related environment

```text
conda activate py39_mobilenet
```

1.  Go to the source directory for face detection

```text
cd k230_sdk/src/reference/Pytorch_Retinaface/
```

Effectiveness of implementation:

![K230 Embedded AI Full Stack Development Guide - 169](../../../../../../docs/K230FullStackManual/images/image-169.png)

1.  Copy the ONNX converter to the current directory

```text
cp ../K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_export/face_detection_convert_to_onnx.py .
```

![K230 Embedded AI Full Stack Development Guide - 170](../../../../../../docs/K230FullStackManual/images/image-170.png)

Pre-trained models can be downloaded from the Python&#92;_Retinaface documentation, which is located in the weights directory.

1.  Implementation of conversion procedures

```text
python face_detection_convert_to_onnx.py
```

After the execution is complete, you can see the generated FaceDetector.onnx model file in the current directory. The execution results are shown as follows:![K230 Embedded AI Full Stack Development Guide - 171](../../../../../../docs/K230FullStackManual/images/image-171.png)

## Using ONNXRuntime to Inference {#使用onnxruntime进行推理}

To verify the validity of onnx, we need to use ONNXRuntime to reason on onnx, which ensures that the image is read, preprocessed, run, postprocessed, displayed and displayed.pth/ckptThe inference process is consistent.

![K230 Embedded AI Full Stack Development Guide - 172](../../../../../../docs/K230FullStackManual/images/image-172.png)

1.  **Reading the image**

![K230 Embedded AI Full Stack Development Guide - 173](../../../../../../docs/K230FullStackManual/images/image-173.png)

```text
#Ori_img (1024,624,3), opencv reads pictures in the default format hwc, bgr
ori_img = cv2.imread('bin/test.jpg')
```

1.  **Image preprocessing**

Preprocessing build (common methods: padding&#92;_resize, crop&#92;_resize, resize, affine, normalization): refer to train.py, test.py, predict.py, and the available onx inferrence scripts.

**Build facial recognition preprocessing code:**

![K230 Embedded AI Full Stack Development Guide - 174](../../../../../../docs/K230FullStackManual/images/image-174.png)

```text
#face_detector.py
def pre_process(self,ori_img):
max_ori_img = max(ori_img.shape[1], ori_img.shape[0])
self.scale = [max_ori_img] * 4
self.scale1 = [max_ori_img] * 10
# (1) padding：The padding of the original image is squared, pad_img(1024,1024,3)
pad_img = pad_to_square(ori_img,self.normalize_mean,True)
# (2) resize+tranpose+normalization：The image after padding is scaled to 640, hwc is converted to chw, and normalized, resize_img(3,640,640)
resize_img = resize_subtract_mean(pad_img,self.in_size,self.normalize_mean)
# (3) dequantize：Resize the image to float32, resize_img_float(3,640,640)
resize_img_float = np.float32(resize_img)
#(4) 3D expansion to 4D: input_data(1,3,640,640)
input_data = np.expand_dims(resize_img_float, 0)
return input_data
```

**Reference:**(Consistent with pth preprocessing process) Face detection preprocessing code refers to the preprocessing called in train.py (input shape of k230 model currently only supports fixed input, training is batch fixed input, so it can be borrowed) to remove crop, distortion, mirror (data enhancement) that are not suitable for inferring use, leaving only pad&#92;_to&#92;_square, resize&#92;_subact&#92;_mean processing necessary for onnx inferring, to ensure onnx consistency with pth preprocessing.

![K230 Embedded AI Full Stack Development Guide - 175](../../../../../../docs/K230FullStackManual/images/image-175.png)

1.  **ONNX inference**

Preprocessed data is fed to the model, and the onx inference results are obtained.

```text
#onnx_model.py
def forward(self, image_tensor):
'''
image_tensor = image.transpose(2, 0, 1)
image_tensor = image_tensor[np.newaxis, :]
onnx_session.run([output_name], {input_name: x})
:param image_tensor:
:return:
'''
input_feed = self.get_input_feed(image_tensor)
output = self.sess.run(self.out_names, input_feed=input_feed)
return output
#face_detector.py
loc,conf,landms = self.model.forward(input_data)
```

**3.1. Post-processing**

Post-processing build (common methods: softmax, loc decoding, nms, etc.): refer to test scripts such as test.py or predict.py, ready-made onx inferrence script.

Build face detection post-processing code: including decoding, nms, etc., because of post-processing more, we only capture part of the code for description, specific implementation reference K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis.

```text
#face_detector.py
def post_process(self,loc,conf,landms):
loc, conf, landms = loc[0],conf[0],landms[0]
boxes = decode(loc, self.priors_numpy, self.cfg['variance'])
boxes = boxes * self.scale / 1                     #Right, bottom padding
......
```

&#42;&#42;Reference: &#42;&#42;Face detection repo detect.py, the model input results: loc (detection box), conf (scoring), landms (critical points) are processed afterwards, and then get face detection box, score, five-point.

![K230 Embedded AI Full Stack Development Guide - 176](../../../../../../docs/K230FullStackManual/images/image-176.png)

1.  **Displaying results**

Displaying results: Draw the results after post-processing to the original diagram, perform face detection inference process, if the detection effect is correct, indicates that the process using ONNXRuntime to reason face detection is correct, and converted onx is also correct.

1.  **Implementation steps**

① Create a new terminal in Ubuntu and activate the face-related environment. If it has been activated, ignore this step.

```text
conda activate py39_mobilenet
```

② Enter the ONNX model inference source code directory

```text
cd k230_sdk/src/reference/K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_inference/face_detection
```

③ Copy the ONNX model to the ONNX folder after conversion

```text
cp ../../../../Pytorch_Retinaface/FaceDetector.onnx onnx/
```

![K230 Embedded AI Full Stack Development Guide - 177](../../../../../../docs/K230FullStackManual/images/image-177.png)

4. Execute ONNX inference procedure

```text
python face_detector.py
```

The implementation effect chart is shown below:

![K230 Embedded AI Full Stack Development Guide - 178](../../../../../../docs/K230FullStackManual/images/image-178.png)
If you want to exit the display, press q to exit.

## ONNX to kmodel conversion {#onnx到kmodel转换}

1.  **Kmodel Model Conversion Source Code Analysis**

The human face test ononnx model, compiled by nncase, can generate model kmodel, which reasoned on k230, and the kmodel compilation model APIs (Python), which requires nncase calls.

**1.1 Configuring the kmodel parameters**

Compilation parameters include compilation target parameters, preprocessing parameters, postprocessing parameters, and compilation target parameters specify the compilation target, such as 'cpu', 'k230'; common preprocessing parameters consist of Transpose parameters, SwapRB parameters, Dequantize parameters, Normalization parameters; postprocessing parameters currently only support Transpose parameters.

| Parameter category | Parameter name |
| --- | --- |
| Compile target parameters | target |
| Pre-treatment parameters | input_shape, input_layout, swapRB, input_type, input_range, mean, std, etc. |
| Post-processing parameters | output_layout |

Compilation of target parameters:

```text
# Specify the compilation target, e.g. 'cpu', 'k230'
compile_options.target = args.target
```

1.  target = “cpu”, generates a kmodel that is inferred on the CPU, without quantification;
2.  target = "k230", which generates a kmodel inferred on k230(kpu), at which point the model is quantified (default uint8 quantification);

Pre-treatment parameters: Because pre-treatment parameters are complex, we will focus on the commonly used pre-treatment parameters.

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

The format of &#91;onnx input data&#93; determines the format of &#91;new input&#93;;

The format of the &#91;kmodel actual input&#93; determines the format of the &#91;kmodel input&#93;;

![K230 Embedded AI Full Stack Development Guide - 179](../../../../../../docs/K230FullStackManual/images/image-179.png)

1.  **Transpose parameters:**

```text
# The input_shape is the shape of the input data, and the layout of the input_shape must be consistent with the input layout.
compile_options.input_shape = [1, 3, 640, 640]
# The new input data layout when `input_layout` is configured in string form (`"NHWC"`, `"NCHW"`)
compile_options.input_layout = "NCHW"
```

Related parameters:

1.  input&#92;_shape: The shape of the input data, the layout of input&#92;_shape must be consistent with "input&#92;_layout"; must be specified when preprocess is True.
2.  input&#92;_layout: supports strings ("NHWC", "NCHW") and index. When configured in string form ("NHWC", "NCHW"), input&#92;_layout represents the layout of the new input data; When the input&#92;_layout is configured in the index form, it means that the input data will be transposed according to the current configuration of the input&#92;_layout, i.e., input&#92;_layout is the perm parameter for transpose; **If preprocess is True, must specify**。
3.  Analytical description (example of string configuration format):

The new input layout corresponds to input&#92;_layout; the new input layout corresponds to onx input layout; therefore input&#92;_layout corresponds to onx input layout;

When input&#92;_layout matches the kmodel input layout, the new input generated after transposing the kmodel input is still consistent with the kmodel input layout;

When input&#92;_layout does not match the kmodel input layout, the kmodel input is transposed to a new input that matches input&#92;_layout.

![K230 Embedded AI Full Stack Development Guide - 180](../../../../../../docs/K230FullStackManual/images/image-180.png)

In the actual inference, face detection onx input layout: "NCHW", shape is\[1, 3, 640, 640\] So, "input&#92;_layout = "NCHW", input&#92;_shape =\[1, 3, 640, 640\]”

1.  **SwapRB parameters:**

```text
compile_options.swapRB = True
```

Related parameters:

1.  swapRB: Whether to reverse data in the channel dimension, default is False
2.  Analytical notes:

**Real inference time**, kmodel Enter: rgb, onnx input (new input): bgr, different order, so you need to reverse Channel dimension, so swapRB = True

1.  **Dequantize parameter:**

```text
# If preprocess is True, it must be specified as "uint8" or "float32"
compile_options.input_type = 'uint8'            
# input_type=‘uint8’Data range after reverse quantification
compile_options.input_range = [0, 255]
```

Related parameters:

1.  input&#92;_type: corresponds to the actual input data type of kmodel; **When preprocess is True, it must be specified as "uint8" or "float32".**
2.  input&#92;_range: Specifies the range of the input data after reverse quantification **Floating point number range**；**When preprocess is True and input&#92;_type is uint8, it must be specified.**
3.  Analytical notes:

If kmodel input&#92;_type is float32, no reverse quantification

If kmodel input&#92;_type is uint8, range is\[0,255\], when input&#92;_range\[0,255\] then the counter-quantification effect is simply a type conversion that converts uint8 data to float32

If kmodel input&#92;_type is uint8, range is\[0,255\], when input&#92;_range\[0,1\] The reverse quantification converts the constants to\[0.0,1.0\] Number of floating points

**Real inference time**, the actual human face detection kmodel input is obtained from sensor with data type uint8, so input&#92;_type= 'uint8', input&#92;_range = \[0,255\] or\[0,1\] Anything.

1.  **Normalization parameters:**

Related parameters

1.  mean: Preprocesses standardized parameter mean, default is\[0,0,0\]
2.  std: preprocess standardized parameter variance, default is\[1,1,1\]

![K230 Embedded AI Full Stack Development Guide - 181](../../../../../../docs/K230FullStackManual/images/image-181.png)

In the case of real inference, faces detect "mean =" of onx. \[104,117,123\],std = \[1, 1, 1\]"Absolutely, the left-hand setup of the top chart is simpler, and the input&#92;_range of kmodel for human face testing = \[0,255\],mean = \[104,117,123\],std = \[1, 1, 1\]。

1.  **After-treatment parameters:**

```text
# Post-processing
compile_options.output_layout = "NCHW"
```

Related parameters:

output&#92;_layout: Specifies the layout of the output data, such as 'NCHW', 'NHWC', defaulting to "", without transposing.

Similar to the input&#92;_layout of the preprocessing parameters, if the model itself outputs (oldKmodelOutput) with the same layout as output&#92;_layout, then after transposing the newKmodelOutput layout remains consistent with the oldKmodelOutput layout; If the model itself outputs (oldKmodelOutput) a different layout than output&#92;_layout, then after transposing, the new KmodelOutput layout will be changed to match output&#92;_layout.

![K230 Embedded AI Full Stack Development Guide - 182](../../../../../../docs/K230FullStackManual/images/image-182.png)

Generated face detection kmodel:

![K230 Embedded AI Full Stack Development Guide - 183](../../../../../../docs/K230FullStackManual/images/image-183.png)

**1.2 Import parameters: ImportOptions**

Class ImportOptions, which configures the nncase import options, is rarely set separately, using default parameters.

```text
# 2. Set import parameters, import_options (default is generally sufficient)
import_options = nncase.ImportOptions()
model_file = onnx_simplify(args.model, dump_dir)
model_content = read_model_file(model_file)
compiler.import_onnx(model_content, import_options)
```

**1.3 Post-training quantification parameters: PTQTensorOptions**

Post Training Quantization (PTQ), PTQ is a method of maintaining model accuracy while reducing the computing resources required for inference by mapping model weights from float32 to uint8 or uint16; when target = "k230", PTQ is a mandatory parameter, defaulting to uint8 quantification.

Using uint8 quantification can meet the facial detection accuracy requirements, so use default uint8 quantification; correction sets are 100; assuming that 100 correction sets are used to generate kmodels for a long time, the correction sets can be reduced appropriately.

```text
# 3. Set quantification parameters after training, ptq_options
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
compiler.use_ptq(ptq_options)
```

**1.4 Preparation of the correction set**

Because the kmodel is generated using post-process quantification, correction sets are needed. Using a small number of correction sets to calculate the quantification factors, a quantified model can be obtained quickly. Using the quantified model for predictions, the calculation volume, memory consumption and model size can be reduced while ensuring model accuracy.

**Correctional collection** General choice **Validation set** of **100 pictures** That's all. [Face detection model](https://github.com/biubug6/Pytorch_Retinaface) of **Validation set**“WIDER\_val”\{The 100 images of "WIDER&#92;_val" are chosen as the correction set.

**Note:**

1.  If kmodel takes too long to generate or if there are few validation sets, try with less than 100 data.
2.  The “generate&#92;_data” function, the format of the generated data, requires **As much as possible** Consistent with the data format fed to kmodel during actual inference, otherwise generating kmodel will be problematic.

```text
def generate_data(shape, batch, calib_dir):
  #Get the name of all correction set images
  img_paths = [os.path.join(calib_dir, p) for p in os.listdir(calib_dir)]
  data = []
  for i in range(batch):
      assert i < len(img_paths), "calibration images not enough."
      #Preprocessing required for the generated data ≈ onnx preprocessing - preprocessing based on the preprocessing parameters set, included in kmodel
      #Onnx preprocessing: bgr, padding, reisze, transpose, normalization, dequantize, 3D to 4D
      #Preprocessing included in kmodel: rgb->bgr, dequantize, normalization
      img_data = Image.open(img_paths[i]).convert('RGB')
      #There is no padding here.
      img_data = img_data.resize((shape[3], shape[2]), Image.BILINEAR)  
      img_data = np.asarray(img_data, dtype=np.uint8)
      img_data = np.transpose(img_data, (2, 0, 1))
      data.append([img_data[np.newaxis, ...]])
  return np.array(data)
input_shape = [1, 3, 640, 640]
......
ptq_options = nncase.PTQTensorOptions()
  ptq_options.samples_count = 100
  # Correct set data preprocessing, processing the original chart as kmodel required data
  ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
  # Quantification factor calculated using 100 calibration data
  compiler.use_ptq(ptq_options)
......
```

**1.5 Generating kmodel**

The full code example for generating kmodel face detection: K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis/ kmodel&#92;_related/kmodel\_export/face\_detection/mobile\_retinaface\_data\_100\_640.py

1.  **Kmodel Model Conversion Steps**
2.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 184](../../../../../../docs/K230FullStackManual/images/image-184.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 185](../../../../../../docs/K230FullStackManual/images/image-185.png)

1.  Enter the source directory of the kmodel converter

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_export/
```

![K230 Embedded AI Full Stack Development Guide - 186](../../../../../../docs/K230FullStackManual/images/image-186.png)

1.  Copy the converted ONNX model file to face&#92;_detection/onnx/ directory.

```text
cp ../../../Pytorch_Retinaface/FaceDetector.onnx face_detection/onnx/
```

1.  Install nncase related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

1.  Execute Model Transformation Script

```text
./build_model.sh
```

Wait for the conversion to complete, and the converted kmodel file will be saved in the directory.

1.  View the generated Kmodel model file

```text
ll k230_kmodel/face_detect_640.kmodel
```

The format of the document is as follows:

```text
-rw-r--r-- 1 root root  715216 Feb 28 16:08 face_detect_640.kmodel     #Face detection kmodel
```

**A warm welcome** The kmodel is generated by the kmodel generator, which is a program that generates a kmodel from a set of parameters. **Key** We are aware of the complexity of parameter configuration, but in order to provide the user with the correct parameter configuration, we have provided all the correct configurations at once, but for users not familiar with kmodel generation, there is still a possibility of configuration errors.

To help you better understand the process, it is recommended to try to modify the configuration parameters to different values and observe the changes in the generated kmodel and the effect on the final inference results. Through this practice, a deeper understanding of the role and interrelationship of the parameters can be gained. This will make the user more familiar with the kmodel generation process and help to more accurately configure the parameters to obtain the desired results.

## Verification with K230Runtime {#使用k230runtime进行验证}

To verify the correctness of kmodel, we need to use K230Runtime to reason for kmodel, ensuring that the read image, preprocess, run, postprocess, display results are consistent with the corresponding processes in ONNX.

![K230 Embedded AI Full Stack Development Guide - 187](../../../../../../docs/K230FullStackManual/images/image-187.png)

Because the K230 development board debugging is quite complex, so we provide some auxiliary tools and share experience to help users verify the correctness of K230 end inference. Since inference process, the main part is run, preprocessing, postprocessing, then we describe the common methods of debugging these three parts.

**run：**

Simulator: simulates the inference process of kmodel on k230 on PC side, for comparing the consistency of kmodel and onnx outputs;

main&#92; _nncase _Other Organiser K230 Educate kmodel, for comparison simulation inference kmodel With practical inference kmodel The consistency of results;

If neither is the case, then the kmodel is correctly generated.

**Pre-treatment:**

After the original image has been preprocessed, dump the preprocessed image to check whether the preprocessing is correct.

**Reprocessing:**

If the Simulator is correct, feed the Simulator output bin file as kmodel output to the postprocessor and see if the postprocessor results match the ONNX postprocessor results.

1.  **Simulator validation kmodel**

Simulator: simulates the inference process of kmodel on k230 on PC side, for comparing the consistency of kmodel and onnx outputs;

**1.1 Generating input.bin**

Before using the Simulator to validate kmodel, you need to prepare the input file. Since kmodel includes some preprocessing, you need to generate onnx&#92;_input.bin and kmodel&#92;_input.bin for the same image with different preprocessing.

![K230 Embedded AI Full Stack Development Guide - 188](../../../../../../docs/K230FullStackManual/images/image-188.png)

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

![K230 Embedded AI Full Stack Development Guide - 189](../../../../../../docs/K230FullStackManual/images/image-189.png)

![K230 Embedded AI Full Stack Development Guide - 190](../../../../../../docs/K230FullStackManual/images/image-190.png)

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

Note: If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1. Create a new terminal in Ubuntu and enter the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 191](../../../../../../docs/K230FullStackManual/images/image-191.png)

Activate Kmodel model conversion environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 192](../../../../../../docs/K230FullStackManual/images/image-192.png)

Enter the source code of the kmodel converter

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_export/
```

![K230 Embedded AI Full Stack Development Guide - 193](../../../../../../docs/K230FullStackManual/images/image-193.png)

④ Enter the face detection kmodel model verification source code directory

```text
cd face_detection/
```

![K230 Embedded AI Full Stack Development Guide - 194](../../../../../../docs/K230FullStackManual/images/image-194.png)

Copy the generated kmodel model to the onx directory

```text
cp ../k230_kmodel/face_detect_640.kmodel onnx/
```

![K230 Embedded AI Full Stack Development Guide - 195](../../../../../../docs/K230FullStackManual/images/image-195.png)

6 Installation of nncase and onnx related libraries

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0pip install onnx==1.17.0
pip install onnxruntime==1.16.3
pip install onnxsim==0.4.36
```

Environment variables

```text
export NNCASE_PLUGIN_PATH=$NNCASE_PLUGIN_PATH:/usr/local/lib/python3.8/dist-packages/
export PATH=$PATH:/usr/local/lib/python3.8/dist-packages/
source /etc/profile
```

Copy the bin generated by the onx inference when the current directory is under

```text
cp ../../../onnx_related/onnx_inference/face_detection/bin/* bin/
python mobile_retinaface_onnx_simu_640.py \
    --target k230 --model onnx/FaceDetector.onnx \
    --model_input bin/face_det_0_640x640_float32.bin \
    --kmodel onnx/face_detect_640.kmodel \
    --kmodel_input bin/face_det_0_640x640_uint8.bin
```

9. The implementation effect is as follows:

![K230 Embedded AI Full Stack Development Guide - 196](../../../../../../docs/K230FullStackManual/images/image-196.png)

The higher the similarity of the onnx and Simulator cosine, the better, generally above 0.99 is satisfied; if below 0.99 but above 0.95, further analysis can be done **Onboard verification** The kmodel is a function that determines whether the generated kmodel meets the actual needs.

1.  **Use K230 to validate kmodel**

Simulator ' s inference kmodel and the upper plate ' s inference kmodel are generally consistent, but it is not excluded that there is still some difference between Simulator and the actual plate in individual cases. To verify their consistency, the Simulator ' s inference kmodel needs to be supported by the Main&#92;_nncase tool to verify its consistency with the actual inference kmodel results; the use of this tool requires the call on KPU running APIs (C++).

**Main&#92;_nncase Validation Process**(I have a rough impression of the KPU call for K230):

1.  Loading kmodel
2.  Set kmodel input: Read kmodel&#92;_input.bin file
3.  Set the kmodel output
4.  Inference kmodel
5.  Get kmodel output
6.  Comparison of Simulator Inference kmodel and Onboard Inference kmodel results similarity

&#42;&#42;Note: &#42;&#42;main&#92;_nncase tool is suitable for all kmodel verifications, without any need for self-modification. The only thing to do is to modify the corresponding parameters of the command line.

```text
//main_nncase.cc
#include <chrono>
#include <fstream>
#include <iostream>
#include <nncase/runtime/runtime_tensor.h>
#include <nncase/runtime/interpreter.h>
#include <nncase/runtime/runtime_op_utility.h>
using namespace nncase;
using namespace nncase::runtime;
using namespace nncase::runtime::detail;
#define USE_CACHE 1
template <class T>
std::vector<T> read_binary_file(const char *file_name)
{
std::ifstream ifs(file_name, std::ios::binary);
ifs.seekg(0, ifs.end);
size_t len = ifs.tellg();
std::vector<T> vec(len / sizeof(T), 0);
ifs.seekg(0, ifs.beg);
ifs.read(reinterpret_cast<char *>(vec.data()), len);
ifs.close();
return vec;
}
void read_binary_file(const char *file_name, char *buffer)
{
std::ifstream ifs(file_name, std::ios::binary);
ifs.seekg(0, ifs.end);
size_t len = ifs.tellg();
ifs.seekg(0, ifs.beg);
ifs.read(buffer, len);
ifs.close();
}
template <typename T>
double dot(const T *v1, const T *v2, size_t size)
{
double ret = 0.f;
for (size_t i = 0; i < size; i++)
{
    ret += v1[i] * v2[i];
}
    return ret;
}
template <typename T>
double cosine(const T *v1, const T *v2, size_t size)
{
return dot(v1, v2, size) / ((sqrt(dot(v1, v1, size)) * sqrt(dot(v2, v2, size))));
}
void dump(const std::string &info, volatile float *p, size_t size)
{
std::cout << info << " dump: p = " << std::hex << (void *)p << std::dec << ", size = " << size << std::endl;
volatile unsigned int *q = reinterpret_cast<volatile unsigned int *>(p);
for (size_t i = 0; i < size; i++)
{
    if ((i != 0) && (i % 4 == 0))
    {
        std::cout << std::endl;
    }
    std::cout << std::hex << q[i] << " ";
}
std::cout << std::dec << std::endl;
}
int main(int argc, char *argv[])
{
std::cout << "case " << argv[0] << " build " << __DATE__ << " " << __TIME__ << std::endl;
if (argc < 4)
{
    std::cerr << "Usage: " << argv[0] << " <kmodel> <input_0.bin> <input_1.bin> ... <input_N.bin> <output_0.bin> <output_1.bin> ... <output_N.bin>" << std::endl;
    return -1;
}
interpreter interp;                             
// 1. load model
std::ifstream in_before_load_kmodel("/proc/media-mem");
std::string line_before_load_kmodel;
// Read file content line by line to see MMZ usage
while (std::getline(in_before_load_kmodel, line_before_load_kmodel)) { 
    std::cout << line_before_load_kmodel << std::endl;
}
std::ifstream ifs(argv[1], std::ios::binary);
interp.load_model(ifs).expect("Invalid kmodel");
std::ifstream in_after_load_kmodel("/proc/media-mem");
std::string line_after_load_kmodel;
// Read file content line by line to see MMZ usage
while (std::getline(in_after_load_kmodel, line_after_load_kmodel)) {  
    std::cout << line_after_load_kmodel << std::endl;  
}
// 2. set inputs
for (size_t i = 2, j = 0; i < 2 + interp.inputs_size(); i++, j++)
{
    auto desc = interp.input_desc(j);
    auto shape = interp.input_shape(j);
    auto tensor = host_runtime_tensor::create(desc.datatype, shape, hrt::pool_shared).expect("cannot create input tensor");
    auto mapped_buf = std::move(hrt::map(tensor, map_access_::map_write).unwrap());
#if USE_CACHE
        read_binary_file(argv[i], reinterpret_cast<char *>(mapped_buf.buffer().data()));
#else
    auto vec = read_binary_file<unsigned char>(argv[i]);
    memcpy(reinterpret_cast<void *>(mapped_buf.buffer().data()), reinterpret_cast<void *>(vec.data()), vec.size());
    // dump("app dump input vector", (volatile float *)vec.data(), 32);
#endif
    auto ret = mapped_buf.unmap();
    ret = hrt::sync(tensor, sync_op_t::sync_write_back, true);
    if (!ret.is_ok())
    {
        std::cerr << "hrt::sync failed" << std::endl;
        std::abort();
    }
    // dump("app dump input block", (volatile float *)block.virtual_address, 32);
    interp.input_tensor(j, tensor).expect("cannot set input tensor");
}
// 3. set outputs
for (size_t i = 0; i < interp.outputs_size(); i++)
{
    auto desc = interp.output_desc(i);
    auto shape = interp.output_shape(i);
    auto tensor = host_runtime_tensor::create(desc.datatype, shape, hrt::pool_shared).expect("cannot create output tensor");
    interp.output_tensor(i, tensor).expect("cannot set output tensor");
}
// 4. run
auto start = std::chrono::steady_clock::now();
interp.run().expect("error occurred in running model");
auto stop = std::chrono::steady_clock::now();
double duration = std::chrono::duration<double, std::milli>(stop - start).count();
std::cout << "interp run: " << duration << " ms, fps = " << 1000 / duration << std::endl;
// 5. get outputs
for (int i = 2 + interp.inputs_size(), j = 0; i < argc; i++, j++)
{
    auto out = interp.output_tensor(j).expect("cannot get output tensor");
    auto mapped_buf = std::move(hrt::map(out, map_access_::map_read).unwrap());
    auto expected = read_binary_file<unsigned char>(argv[i]);
    // 6. compare
    int ret = memcmp((void *)mapped_buf.buffer().data(), (void *)expected.data(), expected.size());
    if (!ret)
    {
        std::cout << "compare output " << j << " Pass!" << std::endl;
    }
    else
    {
        auto cos = cosine((const float *)mapped_buf.buffer().data(), (const float *)expected.data(), expected.size()/sizeof(float));
        std::cerr << "compare output " << j << " Fail: cosine similarity = " << cos << std::endl;
    }
}
return 0;
}
```

&#42;&#42;Note:&#42;&#42; Source code is located at

k230\_sdk/src/reference/K230\_AI\_Demo\_Development\_Process\_Analysis/kmodel\_related/kmodel\_inference/main&#92;_nncase under the directory.

1.  **Execution steps for validating Kmodel with K230**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 197](../../../../../../docs/K230FullStackManual/images/image-197.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 198](../../../../../../docs/K230FullStackManual/images/image-198.png)

1.  Enter the source code directory of kmodel

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
```

![K230 Embedded AI Full Stack Development Guide - 199](../../../../../../docs/K230FullStackManual/images/image-199.png)

1.  Install nncase and Onnx related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

1.  Execute script compiler

```text
./build_app.sh debug
```

&#42;&#42;Note: &#42;&#42; The script will automatically compile the program under the main&#92;_nncase directory.

1.  Enter the directory of executable folders and view the compiled program

```text
cd k230_bin/debug/
```

![K230 Embedded AI Full Stack Development Manual - 200](../../../../../../docs/K230FullStackManual/images/image-200.png)

Contents of the executable document:

```text
k230_bin├── debug            #I've been working on the files. I've been working on them. face_det_0_640x640_uint8.bin # Face test kmodel Enter the file <unk> face_det_0_k230_simu.bin # Human face check simulator's first output file # face_det_1_k230_simu.bin # Human Face Test simulator's 2nd output file # face_det_2_k230_simu.bin # Human Face Check 3rd output file # — face_detect_640.kmodel # Face test kmodel │   ├── face_detect.jpg # Human face detection based on the input image theory I miss # face_detect_main_nncase.sh # Face test kmodel Upboard check running scripts, I think - face_detect_main_nncase_with_aibase.sh # Face test kmodel Upboard check running scripts, I think - face_recg_0_112x112_uint8.bin │   ├── face_recg_0_k230_simu.bin │   ├── face_recognize.kmodel │   ├── face_recognize_main_nncase.sh │   ├── main_nncase.elf # Face test kmodel The top-of-the-board authentication of the executable. test_aibase.elf # test_aibase Demo creates enforceable files <unk> <unk> test_scoped_timing.elf # test_scoped_timing Demo Generate Executables
```

1.  Exit the docker environment

```text
exit
```

![K230 Embedded AI Full Stack Development Guide - 201](../../../../../../docs/K230FullStackManual/images/image-201.png)

1.  Refer to the File Transfer section, connect to the PC using two Type-C cables, and wait for the development board to boot and connect the ADB device to the Ubuntu virtual machine.
2.  Access to the executable directory

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/k230_bin/
```

1.  Using adb to transfer executables to the development board

```text
adb push debug/ /sharefs
```

![K230 Embedded AI Full Stack Development Guide - 202](../../../../../../docs/K230FullStackManual/images/image-202.png)

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.

![K230 Embedded AI Full Stack Development Guide - 203](../../../../../../docs/K230FullStackManual/images/image-203.png)

After the program is finished, press the return key several times to enter the rt-smart command line control terminal.

1.  Access to the executable directory

```text
cd /sharefs/debug/
```

1.  Implementation of enforceable procedures

```text
./main_nncase.elf face_detect_640.kmodel face_det_0_640x640_uint8.bin face_det_0_k230_simu.bin face_det_1_k230_simu.bin face_det_2_k230_simu.bin
```

You can also execute script face&#92;_detect &#92;_main &#92;_nncase.sh, which contains the entire command above

```text
./face_detect_main_nncase.sh
```

![K230 Embedded AI Full Stack Development Guide - 204](../../../../../../docs/K230FullStackManual/images/image-204.png)

The results of implementation show that:

1.  Face detection kmodel **Memory**: about 1M
2.  Face detection kmodel **Speed of inference**：26.6ms
3.  Face detection Simulator and onboard inference similarity: output 0,2 pass, byte level is completely consistent; output 1 fail, float level cosine similarity is 1. Generally above 0.99 can meet the requirements

The results of the simulator test for human faces generally meet the requirements, and the results of the main&#92;_nncase meet the requirements, so the resulting human face test kmodel is probably not problematic.

## Using K230Runtime to inference {#使用k230runtime进行推理}

![K230 Embedded AI Full Stack Development Guide - 205](../../../../../../docs/K230FullStackManual/images/image-205.png)

Code position:

K230\_AI\_Demo\_Development\_Process\_Analysis\\kmodel\_related\\kmodel\_inference\\face\_detection

```text
├── ai_base.cc                  #AI base class, install KPU (K230) runtime API, simplify kmodel related operations
├── ai_base.h
├── anchors_640.cc              #Face detection 640 resolution input corresponding anchor
├── CMakeLists.txt
├── face_detection.cc           #Face detection demo, preprocessing, kmodel inference, postprocessing
├── face_detection.h
├── main.cc                     #Face detection demo main process
├── README.md
├── scoped_timing.hpp           #Time class
├── utils.cc                    #Tool class, install common functions and AI2D runtime APIs, simplify preprocessing operations
├── utils.h
└── vi_vo.h                     #Enclosure sensor, display operation
```

The use of K230Runtime inference kmodel requires detailed knowledge of K230Runtime description documents and, in order to simplify the inference process, the interfaces of K230Runtime are sealed, with &#92;ai&#92;_base.cc, scoped&#92;_timing.hpp, utils.cc, vi&#92;_vo.h &#60;unk&#62; being a properly sealed method, without modification; for different models, users need not care about K230Runtime-related operations, but only &#92;&#92;face&#92;_detection.cc&#92;, &#60;unk&#62;main.cc&#92;&#60;unk&#62; copying a copy, with only modifications to corresponding architectural functions, pre-processing (pre&#92;_process), reprocessing (post&#92;_process).

1.  **Read an image or video frame**

1.1 Read a picture or video frame

(1) Read images

```text
cv::Mat ori_img = cv::imread(xxx);
```

（2）**Read video frames**

**Background knowledge:**

**vi&#92;_vo.h Profile** The video input and video output configuration is mainly contained in vi&#92;_vo.h. We build test&#92;_vi&#92;_vo examples based on vi&#92;_vo.h, and the examples explain how to use vi, vo parts.

vi: video input, related to sensor, see for details [K230&#92;_VICAP&#92;_API Reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_VICAP_API参考.md)、[K230&#92;_VICAP&#92;_SENSOR&#92;_Parameter Partition Reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_VICAP_SENSOR_参数分区参考.md)、[K230&#92;_Camera&#92;_Sensor Adaptation Guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md)。

1.  Sensor Startup
2.  Dump a frame of data from the sensor
3.  Save data in sensor as png
4.  Release sensor current frame
5.  Sensor stops

vo: video output, related to display, see for details [K230&#92;_Video output&#92;_API reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_视频输出_API参考.md)

1.  Draw a box or text to cv::Mat and insert it into the corresponding vo osd channel
2.  Release osd block

The following example reads a video frame: K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis/kmodel&#92;_related/kmodel\_inference/test\_demo/test\_vi\_vo

1.  **Image preprocessing**

**Background knowledge:**

1.  Uits Brief: Uits mainly encapsulated common functions, nncase AI2D associated operations, and AI2D related sections include Affin, Crop, Resize, Padding pre-processing operations, which accelerate pre-processing of images.
2.  Preprocessing example: K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis/ /kmodel&#92;_related/kmodel\_inference/test\_demo/test\_utils

**Face recognition preprocessing:**

&#42;&#42; Background knowledge: &#42;&#42; ai2d&#92;_builder&#92;_ can be called repeatedly without changing parameters; parameter changes require the creation of a new ai2d&#92;_builder&#92;_.

For image preprocessing: Because different images have different sizes, the AI2D parameters change every time for padding&#92;_resize methods, and you need to recall Utils::padding&#92;_resize&#92;_one&#92;_side to create a new ai2d&#92;_builder&#92;_ to preprocess.

![K230 Embedded AI Full Stack Development Guide - 206](../../../../../../docs/K230FullStackManual/images/image-206.png)

For video stream pre-processing: the value of paddy has not changed because the frames are the same; therefore for paddy&#92; _resize I'm not sure what I'm doing. AI2D The parameters remain the same, and the new frame is copied to ai2d &#92; _in &#92; _tensor After that, just... ai2d &#92; _builder &#92;&#92;-&#62;invoke (the human face tectonic function has been constructed) ai2d &#92; _builder ) Call.

1.  **kmodel end-side model inference**

**Background knowledge:**

1.  &#42;&#42;AIBase brief: &#42;&#42;AIBase mainly packages KPU related operations, including loading kmodel on AI devices (such as k230), setting kmodel input data, executingkpu/cpuComputing, obtaining kmodel output data, etc., the AIBase encapsulation simplifies the KPU call process.
2.  **kmodel inference example**（main&#92; _nncase Change to Based AIBase Class demo: K230 &#92; _AI &#92; _Demo &#92; _Development &#92; _Process &#92; _Analysis &#92;&#92; kmodel &#92; _related &#92;&#92; kmodel &#92; _inference &#92;&#92;test&#92; _demo &#92;&#92;test&#92; _aibase 。

Face detection kmode inference:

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
//main.cc, verify whether kmodel's inference is correct: we have verified it using simulator and main_nncase
......
FaceDetection fd;
fd.inference();
......
```

1.  **inference the results after processing**

![K230 Embedded AI Full Stack Development Guide - 207](../../../../../../docs/K230FullStackManual/images/image-207.png)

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

![K230 Embedded AI Full Stack Development Guide - 208](../../../../../../docs/K230FullStackManual/images/image-208.png)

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
    filter_landms(p_outputs_[2]);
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

&#42;&#42;Example of displaying results:&#42;&#42;K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis&#92;&#92;kmodel&#92;_related&#92;&#92;kmodel&#92;_inference&#92;&#92;test&#92;_demo&#92;&#92;test&#92;_vi&#92;_vo

1.  **Implementation steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 209](../../../../../../docs/K230FullStackManual/images/image-209.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 210](../../../../../../docs/K230FullStackManual/images/image-210.png)

1.  Enter the source code directory of kmodel

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
```

![K230 Embedded AI Full Stack Development Guide - 211](../../../../../../docs/K230FullStackManual/images/image-211.png)

1.  Execute compile script

```text
./build_app.sh
```

After compilation, the program can be run in the k230 &#92;_bin/faceThe executable and the accompanying test files are in the &#92;_detect directory.

1.  Exit the docker environment

```text
exit
```

![K230 Embedded AI Full Stack Development Guide - 212](../../../../../../docs/K230FullStackManual/images/image-212.png)

1.  Go to the executable directory and use adb to transfer the compiled programs, models, test images to the development board

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/k230_bin/
sudo adb push face_detect/ /sharefs
```

![K230 Embedded AI Full Stack Development Guide - 213](../../../../../../docs/K230FullStackManual/images/image-213.png)

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Access the directory of executable documents:

```text
cd sharefs/face_detect/
```

1.  Enforcement procedures

1) Detection of pre-treatment correctness

Run the following command on the rt-smart big core serial terminal:

```text
./face_detection.elf face_detect_640.kmodel 0.5 0.2 face_detect.jpg 2
```

![K230 Embedded AI Full Stack Development Guide - 214](../../../../../../docs/K230FullStackManual/images/image-214.png)

After the execution, the FaceDetection&#92;_input&#92;_padding.png image file can be found in the current directory, and the image can be viewed to determine whether the preprocessing is correct. If there is a problem, it is necessary to check whether the sensor original image is incorrect and whether the preprocessing parameters set are correct.

Create a new terminal in Ubuntu and use ADB to pull the preprocessing image of the development board:

![K230 Embedded AI Full Stack Development Guide - 215](../../../../../../docs/K230FullStackManual/images/image-215.png)

The image in the Ubuntu virtual machine is now accessible as shown below:

![K230 Embedded AI Full Stack Development Guide - 216](../../../../../../docs/K230FullStackManual/images/image-216.png)

2) Detection after processing whether correct

Run the following command on the rt-smart big core serial terminal:

```text
./face_detection.elf face_detect_640.kmodel 0.5 0.2 face_detect.jpg 3
```

![K230 Embedded AI Full Stack Development Guide - 217](../../../../../../docs/K230FullStackManual/images/image-217.png)

After execution, the image file face&#92;_detection&#92;_result.jpg is displayed in the current directory and can be viewed to determine whether the postprocessing code is correct. If it is not, careful check of the postprocessing code and debugging printout are required.

Create a new terminal in Ubuntu and use ADB to pull the preprocessing image of the development board:

```text
adb pull /sharefs/face_detect/face_detection_resul.jpg
```

![K230 Embedded AI Full Stack Development Guide - 218](../../../../../../docs/K230FullStackManual/images/image-218.png)

The image in the Ubuntu virtual machine is now accessible as shown below:

![K230 Embedded AI Full Stack Development Guide - 219](../../../../../../docs/K230FullStackManual/images/image-219.png)

1.  If you want to perform model inference based on video streams, i.e. get video streams from cameras and display them on the display screen, you can do this on big core serial terminal B:

```text
#On the big core
cd /sharefs/face_detect
./face_detect_isp.sh
```

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
