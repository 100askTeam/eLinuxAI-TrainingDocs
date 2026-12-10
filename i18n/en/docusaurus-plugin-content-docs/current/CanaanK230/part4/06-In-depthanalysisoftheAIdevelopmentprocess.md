---
sidebar_position: 6
---
# 6. The AI development workflow

> The video of this chapter: [Kendryte K230 development board tutorial - Deep analysis of AI development process_BeliBeli_bilibili](https://www.bilibili.com/video/BV1um411k7qd/?spm_id_from=333.999.0.0&vd_source=44017c249f4b4c572672eb7cd1c45d17)

## 6.1. Overview {#61-概述}

### 1. Common AI development process {#1常规ai开发流程}

AI development process can be divided into **Training iteration** and **Deployment on-line** Two aspects:

- **Training iteration** The methodology is based on the principle of &quot; efficient modeling &quot; , which starts with the selection of specific data sets, model structures, loss functions and evaluation indicators, and through continuous optimization of model parameters strives to achieve results as close as possible to or exceeding SOTA.
- **Deployment on-line** The process of inference for the operation of trained models in a specific environment, with greater focus on deployment scenarios, deployment modes, throughput and latency.

AI models are usually trained through deep learning frameworks such as PyTorch, TensorFlow, and Paddle, but there are two problems with using training models directly: direct inference through these models requires reliance on the training frameworks, which is complex to use; different hardware may have different bottom-level optimization of operators, and the same model may not be efficient running on different hardware, especially for online scenarios that require strict delay; thus, after years of exploration by industry and academia, there is a mainstream flowline for AI development.

![image-20240228110135631](../../../../../../docs/CanaanK230/part4/${images}/image-20240228110135631.png)

This flowline addresses two major problems in model deployment: the use of deep learning frameworks and inference engines to link the model to the data. **Intermediate notation** Developers do not have to worry about how to run complex frameworks in new environments; the model's computational efficiency is greatly improved by optimizing the network structure of the middle expression and the bottom-level optimization of the inference engine for computations.

### 2. AI development process based on K230 {#2基于k230的ai开发流程}

![image-20240228-095423](../../../../../../docs/CanaanK230/part4/${images}/20240228-095423.jpg)

The AI development process based on K230 is similar to mainstream AI development processes, also training before deployment. **Common deep learning frameworks** The network structure is defined using Python, TensorFlow, Paddle, etc. and the parameters of the network are determined by training. Afterwards, the structure and parameters of the model are converted into a model that only describes the network structure. **Intermediate notation** Finally, the intermediate expressions are converted to a specific file format (kmodel) and the K230-oriented inference engine (K230Runtime) is used to run the model efficiently on the K230 hardware platform.

We believe that everyone is familiar with the training process, so this article focuses on the deployment process. [Face detection](https://github.com/biubug6/Pytorch_Retinaface)、[Face recognition](https://github.com/Xiaoccer/MobileFaceNet_Pytorch)(The meaning of both will be explained in detail later) Both open source repositories provide trained models based on Python; therefore, this paper describes the deployment of AI models on K230 using Python models as an example.

![pytorch2onnx2kmodel](../../../../../../docs/CanaanK230/part4/${images}/pytorch2onnx2kmodel.png)

For Python models, from training to deployment on K230, there are three file formats:pth/ckpt-&#62;onnx-&#62;kmodel, every time we convert to a new file format, we need to verify the correctness of the model conversion to ensure successful deployment.

1. The Python model has been trained and we will use the pth inference script to verify its correctness;
2. Verificationpth/ckptIf no problem, move on to nnx;
3. After converting onnx, validate the correctness of the onnx model using ONNXRuntime, a process similar to Python &apos; s inference process, including loading onnx, reading image/video stream, preprocessing image/video frame, onnx run, postprocessing, displaying results;
4. Verify that onnx is not in trouble and convert it to kmodel;
5. K230Runtime is used at this time to verify the validity of kmodel, and the authentication process is similar to the ONNXRuntime inference process, including loading kmodel, reading image/video stream, image/video frame pre-processing, kmodel run, reprocessing, displaying results;
6. The kmodel inference process is correct, and our AI model can be successfully deployed.

The PyTorch model has three stages from training to deployment on the K230:pth/ckptValidation (usually validated), onnx authentication (using ONNXRuntime), and finally kmodel validation (using K230Runtime). Each stage needs to ensure that the model is correct to ensure successful deployment. The validation process includes loading models, processing input data, running inference, processing output results, and ultimately ensuring the successful deployment of AI models on K230.

## 6.2 Environment build {#62-环境搭建}

### 6.2.1 Quick start {#621-快速上手}

A quick start is provided using the Windows environment as an example.

#### 6.2.1.1 CanMV-K230 Interface Description {#6211-canmv-k230接口说明}

Note: CanMV-K230 motherboard power supply and serial port (communication with computer) share a TypeC port, as shown in Figure 5:

![canmv_board](../../../../../../docs/CanaanK230/part4/${images}/canmv_board.png)

#### 6.2.1.2 CanMV-K230 Connection Example {#6212-canmv-k230连接示例}

Please prepare the following hardware and then connect as shown in the following diagram:

- CanMV-K230
- TypeC USB cable At least 1
- One net wire (optional)
- One HDMI cable
- SD card (if PC has no SD card slot, SD card reader is required)
- Displays that support HDMI

![canmv_connect_demo.png](../../../../../../docs/CanaanK230/part4/${images}/canmv_connect_demo.png)

After connecting as shown above, you need to flash a image on the SD card, the next section will explain how to flash a image.

#### 6.2.1.3 image flash {#6213-镜像烧录}

**Linux:**

Before inserting the TF card into the host, enter:

```
ls -l /dev/sd\*
```



View the current storage device.

After inserting the TF card into the host, enter again:

```
ls -l /dev/sd\*
```



Look at the storage device at this time, the new addition is the TF card device node.

Assumptions/dev/sdcThat is TF card device node, execute the following command to flash TF card:

```
sudo dd if=sysimage-sdcard.img of=/dev/sdc bs=1M oflag=sync
```



**Windows:**

Windows can flash the TF card with the Rufus tool. [Download Address:](http://rufus.ie/downloads/)。

1) Insert the TF card into the PC, then launch the Rufus tool, click the "Select" button of the tool interface, select the firmware to be burned.

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part4/${images}/rufus_select.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part4/${images}/rufus_start.png)

![rufus-sure](../../../../../../docs/CanaanK230/part4/${images}/rufus_sure.png)

![rufus-warning](../../../../../../docs/CanaanK230/part4/${images}/rufus_warning.png)

![rufus_finish](../../../../../../docs/CanaanK230/part4/${images}/rufus_finish.png)

> Note 1: `sysimage-sdcard.img.gz` The file is best unzipped first, flash the unzipped file.

#### 6.2.1.4 Serial drive installation and power verification {#6214-串口驱动安装及上电验证}

K230 motherboard through USB provides two debugging serial ports, Windows under serial port debugging, need to install USB serial port driver, drive [Download link](https://ftdichip.com/wp-content/uploads/2021/11/CDM-v2.12.36.4.U-WHQL-Certified.zip)。

After installing the driver, how to verify whether the driver is installed successfully? First connect the CanMV-K230 development board as shown in 6.2.1.2, then connect the power supply type c cable to the PC USB port, you can find two USB serial devices, as shown in the following figure:

![image-20240131110201060](../../../../../../docs/CanaanK230/part4/${images}/image-20240131110201060.png)

At the same time, the HDMI-connected monitor displays the face detection results.

![image-20240131112814667](../../../../../../docs/CanaanK230/part4/${images}/image-20240131112814667.png)

#### 6.2.1.5 Serial port debugging {#6215-串口调试}

After installing the driver, [Download](https://mobaxterm.mobatek.net/download.html) Serial port debugging tool, after installation, creates a serial port window.

**Connect to little core**: For AI Demo, the little core is mainly responsible for network-related work.

![image-20240201141045153](../../../../../../docs/CanaanK230/part4/${images}/image-20240201141045153.png)

![image-20240201141234952](../../../../../../docs/CanaanK230/part4/${images}/image-20240201141234952.png)

Enter the root login and enter the little core

**Connect big core**: Big core mainly responsible for AI-related work

![image-20240201141139709](../../../../../../docs/CanaanK230/part4/${images}/image-20240201141139709.png)

![image-20240201140752999](../../../../../../docs/CanaanK230/part4/${images}/image-20240201140752999.png)

Press q, return to the car, and exit the current face detection demo.

**How do I restart the Face Detection demo?**

![image-20240201143138314](../../../../../../docs/CanaanK230/part4/${images}/image-20240201143138314.png)

### 6.2.2 Compiling environment {#622-编译环境搭建}

Compilation environment build involves [sdk](https://github.com/kendryte/k230_sdk)、[nncase](https://github.com/kendryte/nncase),sdk and nncase have a certain correspondence. We are speaking today about sdk v1.3.0, nncase v2.7.0, for example. For k230 sdk and nncase versions, please refer to the following links:

[**K230 SDK nncase Reciprocal - K230 Document (canaan-creative.com)**](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK_nncase版本对应关系.html)

#### 6.2.2.1 Docker Container Build {#6221-docker容器构建}

Reference: [K230_SDK_Use instructions.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/K230_SDK_使用说明.md)

```
#Build a software environment using sdk v1.3
git clone -b v1.3 https://github.com/kendryte/k230_sdk
cd k230_sdk
make prepare_sourcecode
#Build a docker image with the name v1.3_0219
docker build -f tools/docker/Dockerfile -t v1.3_0219 tools/docker
#Create a docker container named v1.3_0219_lj
docker run -u root --name v1.3_0219_lj -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) v1.3_0219 /bin/bash
```



**Note:**

（1）`make prepare_sourcecode` Linux and RT-Smart toolchain, buildroot package, AI package etc. will be downloaded automatically. Please make sure that the command is executed successfully and no error is generated. Download time and speed are based on actual network speed.

For example, the CanMV-K230 development board, manually build image (or directly from the web)[v1.3 CanMV-K230 image](https://kendryte-download.canaan-creative.com/developer/k230/k230_canmv_sdcard_v1.3_nncase_v2.7.0.img.gz)）：

```
make CONF=k230_canmv_defconfig            #Generate image sysimage-sdcard.img.gz
```



```
#ls k230_sdk/output/k230_canmv_defconfig/images/
drwxr-xr-x 4 root root       169 Feb 21 14:57 ./
drwxr-xr-x 6 root root        79 Feb 20 11:53 ../
drwxr-xr-x 5 root root       138 Feb 21 14:57 big-core/
lrwxrwxrwx 1 root root        22 Feb 21 14:57 k230_canmv_sdcard_v1.3_nncase_v2.7.0.img.gz -> sysimage-sdcard.img.gz
drwxr-xr-x 7 root root      4096 Feb 21 14:57 little-core/
-rw-rw-rw- 1 root root 486556160 Feb 21 14:57 sysimage-sdcard.img
-rw-rw-rw- 1 root root  56831464 Feb 21 14:57 sysimage-sdcard.img.gz
```



#### 6.2.2.2 nncase Installation {#6222-nncase安装}

[nncase](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The neural network compiler is designed for AI accelerators, and currently supports AI devices (targets) such asK230/k210/k510Wait. Nncase consists of four parts:

- **Compile Model APIs (Python)**: for compiling neural network models (onnx, tflite, etc.) into kmodel on PC, i.e. **Generate kmodel**。
- **Emulator APIs (Python)**: for simulation inference kmodel on PC, to verify whether the results of the nncase simulation inference are consistent with the original model (onnx, tflite), i.e. **Simulator validation**。
- **KPU Runtime APIs (C++)**: used to load kmodel on AI devices, use KPU Runtime for inference, get output data, etc., i.e. **On-board inference verification**。
- **AI2D Runtime APIs (C++)** AI2D: used to configure AI2D parameters in AI devices, generate relevant register configuration, perform AI2D calculations, etc.; common AI2D calculations include Affine, Crop, Resize, Padding, etc., which can accelerate the pre-processing of images, i.e. **Onboard pre-treatment**。

```
#Take sdk v1.3 as an example
#https://github.com/kendryte/nncase/releases
#In the docker container, see the nncase version of sdk
cat src/big/nncase/riscv64/nncase/include/nncase/version.h
#Install equivalent version nncase
pip install -i https://pypi.org/simple nncase==2.7.0
pip install nncase-kpu==2.7.0
```



## 6.3 Demo build process analysis {#63-demo构建流程解析}

In the previous chapter, we showed face detection demo, how to develop your own AI Demo based on K230. Next, we use face detection, face recognition demo as an example, to describe in detail the AI development process based on K230.

Since the two Demos I was looking for are based on Python training, the entire process is developed using Python as an example. For Python, the K230-based AI development process consists of two parts: training and deployment. Training includes Python training models, deployment includes PyTorch to ONNX conversion, inference using ONNXRuntime, ONNX to kmodel conversion, inference using K230Runtime.

1. **PyTorch training model:**
   - Use the PyTorch framework to define and train face detection and face recognition models. After training, save model parameters to a .pth file.
2. **PyTorch to ONNX conversion:**
   - Using the PyTorch tool, the trained model is converted to ONNX format. This step will optimize some of the network structure.
3. **Use ONNXRuntime to reason:**
   - The ONNX model is loaded on the PC and the inference is performed using ONNXRuntime to verify the correctness and performance of the ONNX model. The main processes of ONNXRuntime inference include preprocessing, execution, and postprocessing.
4. **ONNX to kmodel conversion:**
   - Using the K230-supported conversion tool, convert the ONNX model to the K230-available kmodel format. This step optimizes the model for K230 and generates a model that runs efficiently on K230.
5. **Using K230Runtime to reason:**
   - Load kmodel on K230 and use K230Runtime to reason. This ensures that the model runs on K230. The main processes of K230Runtime inference include preprocessing, execution, and postprocessing.

![pytorch2onnx2kmodel](https://www.kendryte.com/ai_docs/zh/main/_images/pytorch2onnx2kmodel.png)

The whole process achieved seamless deployment from PC to K230 by optimizing the PyTorch model through the intermediate ONNX format to the K230-compatible kmodel format.pth/ckpt-&#62;onnx-&#62;kmodel, model file has 3 file formats, various file formats correspond to the inference process one by one, so after conversion, we need to verify the accuracy of the conversion model under the corresponding inference process.

[Full code for demo build](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/) It has been posted on GitHub and can be downloaded by interested parties.

```
#Operating environment: normal pc environment
├── onnx_related               
    ├── onnx_export            #Export onx
    │   ├── face_detection_convert_to_onnx.py       #Corresponds to 3.1.1
    │   ├── face_recognition_convert_to_onnx.py
    │   └── readme.txt
    └── onnx_inference         #Onnx inference Process
        ├── face_detection     #Face detection onx inference process   #corresponds to 3.1.2
        └── face_recognition   #Face Recognition Onnx inference Process
# Compilation environment: k230 docker compilation environment, running environment: K230 development board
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



### 6.3.1 Face detection demo {#631-人脸检测demo}

Face detection refers to any given image, which is searched for by a certain strategy to determine whether it contains a human face and, if so, returns to the face detection box, the five-point key. Reference links: [biubug6/Pytorch_Retinaface](https://github.com/biubug6/Pytorch_Retinaface)

![face_detection_result.jpg](../../../../../../docs/CanaanK230/part4/${images}/face_detection_result.jpg)

#### 6.3.1.1 PyTorch to ONNX conversion {#6311-pytorch到onnx转换}

When choosing a face detection model, lightweight models should be chosen, and backbone parameters are generally smaller than resnet50. Therefore, we chose RetinaFace based on MobileNetV1 as a face detection model.

- Load pth or ckpt model to cpu
- Build random model input
- Export onnx model

**Notes**:pth,onnx support dynamic input, while K230 model does not support dynamic input for the time being, so onnx enters the shape fixed when exporting onnx.

![image-20240116180710999](../../../../../../docs/CanaanK230/part4/${images}/image-20240116180710999.png)

**Implementation steps:**

set [Code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/) The library is a library that is used to store the files of the user.

```
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd onnx_related/onnx_export
git clone https://github.com/biubug6/Pytorch_Retinaface
cp face_detection_convert_to_onnx.py Pytorch_Retinaface/
cd Pytorch_Retinaface
#Pre-training model for document download based on Pytorch_Retinaface
python face_detection_convert_to_onnx.py
```



#### 6.3.1.2 Using ONNXRuntime for inference {#6312-使用onnxruntime进行推理}

To verify the validity of onnx, we need to use ONNXRuntime to reason on onnx, which ensures that the image is read, preprocessed, run, postprocessed, displayed and displayed.pth/ckptThe inference process is consistent.

![pytorch2onnx.png](../../../../../../docs/CanaanK230/part4/${images}/pytorch2onnx.png)

##### 6.3.1.2.1 Reading images {#63121-读取图像}

![image-20240116182914501](../../../../../../docs/CanaanK230/part4/${images}/image-20240116182914501.png)

```
#Ori_img (1024,624,3), opencv reads pictures in the default format hwc, bgr
ori_img = cv2.imread('bin/test.jpg')
```



##### 6.3.1.2.2 Image pre-processing {#63122-图像预处理}

Preprocessing build (common methods: padding_resize, crop_resize, resize, affine, normalization): refer to train.py, test.py, predict.py, and the available onx inference scripts.

**Build facial recognition preprocessing code:**

![image-20240116181759199](../../../../../../docs/CanaanK230/part4/${images}/image-20240116181759199.png)

```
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



&#42;&#42;Reference: (consistent with pth preprocessing process)&#42;&#42;Face detection preprocessing code reference train.py (input shape of k230 model currently only supports fixed input, training is batch fixed input, so can be borrowed) call preprocessing, remove crop, distortion, mirror (data enhancement) not suitable for inferring use, only leave the pad_to_square, resize_subact_mean processing necessary for onnx inferring, ensure onnx consistent with pth preprocessing.

![image-20240116184823495](../../../../../../docs/CanaanK230/part4/${images}/image-20240116184823495.png)

##### 6.3.1.2.3 onnx run

Preprocessed data is fed to the model, and the onx inference results are obtained.

```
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



##### 6.3.1.2.4. Post-processing {#63124-后处理}

Post-processing build (common methods: softmax, loc decoding, nms, etc.): refer to test scripts such as test.py or predict.py, ready-made onx inferrence script.

**Build Face Detection Post Processing Code**: Including decoding, nms etc., because of post-processing, we only capture part of the code for description, specifically implement reference [Source code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/)。

```
#face_detector.py
def post_process(self,loc,conf,landms):
    loc, conf, landms = loc[0],conf[0],landms[0]
    boxes = decode(loc, self.priors_numpy, self.cfg['variance'])
    boxes = boxes * self.scale / 1                     #Right, bottom padding
    ......
```



&#42;&#42;Reference: &#42;&#42;Face detection repo detect.py, the model input results: loc (detection box), conf (scoring), landms (critical points) are processed afterwards, and then get face detection box, score, five-point. ![image-20240116190012087](../../../../../../docs/CanaanK230/part4/${images}/image-20240116190012087.png)

##### 6.3.1.2.5 Display of results {#63125-显示结果}

Display results: draw the results after post-processing to the original diagram, specifically implement reference [Source code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/)。

##### 6.3.1.2.6 Compiler execution {#63126-编译执行}

set [Source code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/) The clone to the PC, install the dependency library, execute the face detection inference process, if the detection effect is correct, it indicates that the process using ONNXRuntime inference face detection is correct, and converted onx is also correct.

```
#If you have downloaded the code, ignore the clone step.
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd onnx_related/onnx_inference/face_detection
python face_detector.py
```



![face_detection_result.jpg](../../../../../../docs/CanaanK230/part4/${images}/face_detection_result-1721612048481-49.jpg)

#### 6.3.1.3 ONNX to kmodel conversion {#6313-onnx到kmodel转换}

The kmodel model for human face detection of the onnx model, compiled by nncase, can be generated by the kmodel model that reasoned on k230, and the kmodel model that requires nncase call **Compile Model APIs (Python)**。

**Compile Model API** The interface is as shown in the following diagram. If you can't see it in GitHub [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240221130451008](https://www.kendryte.com/ai_docs/zh/main/_images/image-20240221130451008.png)

##### 6.3.1.3.1 Configuring the kmodel parameters {#63131-配置生成kmodel参数}

###### 1. Compile parameters: CompileOptions {#1编译参数compileoptions}

Compilation parameters include compilation target parameters, preprocessing parameters, postprocessing parameters, and compilation target parameters specify the compilation target, such as 'cpu', 'k230'; common preprocessing parameters consist of Transpose parameters, SwapRB parameters, Dequantize parameters, Normalization parameters; postprocessing parameters currently only support Transpose parameters.

| Parameter category     | Parameter name                                                     |
| ------------ | ------------------------------------------------------------ |
| Compile target parameters | target                                                       |
| Pre-treatment parameters   | input_shape, input_layout, swapRB, input_type, input_range, mean, std, etc. |
| Post-processing parameters   | output_layout                                                |

**Compilation of target parameters:**

```
# Specify the compilation target, e.g. 'cpu', 'k230'
compile_options.target = args.target
```



(1) target = “cpu”, generating a kmodel inferred on the cpu, without quantification;

(2) target = “k230”, generating a kmodel inferred on k230(kpu), at which point the model is quantified (default uint8 quantification);

**Pre-treatment parameters**: Because the pre-treatment parameters are complex, we will focus on the commonly used pre-treatment parameters.

```
# Whether to enable preprocessing, default is False
compile_options.preprocess = True
```



(1) Preprocess parameters (preprocess = False, no preprocessing, kmodel ≈ onnx)

(2) Preprocess parameters (preprocess = True, kmodel ≈ preprocess + onnx, then kmodel contains the preprocess settings, these preprocesses will be calculated in the KPU, KPU calculations are faster, so it is best to put as many preprocesses as possible on kmodel)

| Pre-treatment operation type | Related parameters                  |
| -------------- | ------------------------- |
| Transpose      | input_shape、input_layout |
| SwapRB         | swapRB                    |
| Dequantize     | input_type、input_range   |
| Normalization  | mean、std                 |

The format of &#91;onnx input data&#93; determines the format of &#91;new input&#93;;

The format of the &#91;kmodel actual input&#93; determines the format of the &#91;kmodel input&#93;;

![image-20240220135401913](../../../../../../docs/CanaanK230/part4/${images}/image-20240220135401913.png)

**Transpose parameter**：

```
# The input_shape is the shape of the input data, and the layout of the input_shape must be consistent with the input layout.
compile_options.input_shape = [1, 3, 640, 640]
# The new input data layout when `input_layout` is configured in string form (`"NHWC"`, `"NCHW"`)
compile_options.input_layout = "NCHW"
```



- Related parameters:

  - `input_shape`: input data on the shape, input_shape playout needs with `input_layout`(a) Consistency; **If preprocess is True, must specify**。
  - `input_layout`: Supported strings (`"NHWC"`、`"NCHW"` When the string (`"NHWC"`、`"NCHW"` Form configuration `input_layout` The index is a type of data that is used to display the data in a table. `input_layout` The input data will be displayed according to the current configuration. `input_layout` Data conversion, i.e. `input_layout` as `Transpose` of `perm` Parameters; **If preprocess is True, must specify**。

- Analytical description (example of string configuration format):

  - The new input layout is consistent with input_layout; the new input layout is consistent with the onnx input layout; **So input_layout is the same as the onnx input layout.**；

  - When input_layout matches the kmodel input layout, the new input generated after transposing the kmodel input is still consistent with the kmodel input layout;

  - When input_layout does not match the kmodel input layout, the kmodel input is transposed to a new input that matches input_layout.

  - ![image-20240220135401914](../../../../../../docs/CanaanK230/part4/${images}/image-20240220135401914.png)

    **Real inference time** Face detection onx input layout: `NCHW` Shape is `[1, 3, 640, 640]` So... `input_layout = "NCHW",input_shape=[1, 3, 640, 640]`

**SwapRB parameters:**

```
compile_options.swapRB = True
```



- Related parameters:
  - `swapRB`: Is it in `channel` Dimensional reversal data, default False
- Analytical notes:
  - **Real inference time** Face detection kmodel input: `rgb`,onnx input (new input): `bgr` The two are in order. **Different** So we need to reverse . `channel` Dimension, therefore `swapRB = True`

**Dequantize parameter:**

```
# If preprocess is True, it must be specified as "uint8" or "float32"
compile_options.input_type = 'uint8'            
# input_type=‘uint8’Data range after reverse quantification
compile_options.input_range = [0, 255]
```



- Related parameters:
  - `input_type`: corresponds to the actual input data type of kmodel; **If preprocess is True, it must be specified as "uint8" or "float32"**。
  - `input_range`: specified input data after reverse quantification **Floating point number range**；**when `preprocess` as `True` and `input_type` as `uint8` When the**。
- Analytical notes:
  - If kmodel `input_type` Float32, no reverse quantification
  - If kmodel `input_type` For uint8, range is &#91;0,255&#93;, when `input_range` When &#91;0,255&#93; the counterquantization only performs a type conversion, converting the data from uint8 to float32
  - If kmodel `input_type` For uint8, range is &#91;0,255&#93;, when `input_range` For &#91;0,1&#93;, reverse quantification will convert the fixed point number to a floating point number of &#91;0.0,1.0&#93;
  - **Real inference time** The data type of the face detection kmodel is: `uint8` So... `input_type = 'uint8',input_range = [0,255]或[0,1]均可`

**Normalization parameter**：

- Related parameters
  - `mean`: Pre-treat standardized parameter mean value, default &#91;0,0,0&#93;
  - `std`: Preprocess standardized parameter variance, default &#91;1,1,1&#93;
- ![image-20240220135401915](../../../../../../docs/CanaanK230/part4/${images}/image-20240220135401915.png)
- **Real inference time** Face detection, ONNX `mean = [104,117,123],std = [1, 1, 1]`; obviously the left-hand settings are simpler and the face test is kmodel. `input_range = [0,255],mean = [104,117,123],std = [1, 1, 1]`。

**Post-processing parameters**：

```
# Post-processing
compile_options.output_layout = "NCHW"
```



- Related parameters:
  - `output_layout`: Specifies the playout of output data, e.g. 'NCHW ', 'NHWC ', default " , does not transpose.

with pre-processing parameters `input_layout` Like if the model itself outputs (oldKmodeloutput) playout with `output_layout` Same, then newKmodelOutput playout remains the same after oldKmodelOutput playout; if the model itself output (oldKmodelOutput) plays with `output_layout` The newKmodelOutput layout will be changed to the same as the original layout. `output_layout` Consensus.

![image-20240304191018189](../../../../../../docs/CanaanK230/part4/${images}/image-20240304191018189.png)

**Generated face detection kmodel:**

![image-2024030135401913](../../../../../../docs/CanaanK230/part4/${images}/image-2024030135401913.png)

###### 2. Import parameters: ImportOptions {#2导入参数importoptions}

Class ImportOptions, which configures the nncase import options, is rarely set separately, using default parameters.

```
# 2. Set import parameters, import_options (default is generally sufficient)
import_options = nncase.ImportOptions()
model_file = onnx_simplify(args.model, dump_dir)
model_content = read_model_file(model_file)
compiler.import_onnx(model_content, import_options)
```



###### 3. Quantifying parameters after training: PTQTensorOptions {#3训练后量化参数ptqtensoroptions}

Post Training Quantization (PTQ), PTQ is a method of maintaining model accuracy while reducing the computing resources required for inference by mapping model weights from float32 to uint8 or uint16; when target = "k230", PTQ is a mandatory parameter, defaulting to uint8 quantification.

Using uint8 quantification can meet the facial detection accuracy requirements, so use default uint8 quantification; correction sets are 100; assuming that 100 correction sets are used to generate kmodels for a long time, the correction sets can be reduced appropriately.

```
# 3. Set quantification parameters after training, ptq_options
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
compiler.use_ptq(ptq_options)
```



##### 6.3.1.3.2 Preparation of correction sets {#63132-校正集准备}

Because the kmodel is generated using post-process quantification, correction sets are needed. Using a small number of correction sets to calculate the quantification factors, a quantified model can be obtained quickly. Using the quantified model for predictions, the calculation volume, memory consumption and model size can be reduced while ensuring model accuracy.

**Correctional collection** General choice **Validation set** of **100 pictures** That's all. [Face detection model](https://github.com/biubug6/Pytorch_Retinaface) of **Validation set**`WIDER_val` Therefore, the choice `WIDER_val` 100 images as a correction set.

**Note:**

(1) If kmodel **It takes a long time to generate** Or, if the validation set is small, try with less than 100 data

（2）`generate_data` functions, generated data formats, required **As much as possible** Consistent with the data format fed to kmodel during actual inference, otherwise generating kmodel will be problematic.

```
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



##### 6.3.1.3.3 Generating kmodel {#63133-生成kmodel}

The following is an example of a full code for generating a kmodel face detection: [mobile_retinaface_data_100_640.py](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/blob/main/kmodel_related/kmodel_export/face_detection/mobile_retinaface_data_100_640.py)

**Generation environment**:6.2.2 Build Compilation Environment

**Generation Steps**：

```
cd src/reference
#If you have downloaded the code, ignore the clone step.
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd kmodel_related/kmodel_export
./build_model.sh
```



```
-rw-r--r-- 1 root root  715216 Feb 28 16:08 face_detect_640.kmodel     #Face detection kmodel
```



**A warm welcome** The kmodel is generated by the kmodel generator, which is a program that generates a kmodel from a set of parameters. **Key** We are aware of the complexity of parameter configuration, but in order to provide the user with the correct parameter configuration, we have provided all the correct configurations at once, but for users not familiar with kmodel generation, there is still a possibility of configuration errors.

To help better understand this process, **Recommendation** Try modifying the configuration parameters to different values and observe the changes in the generated kmodel and their impact on the final inference results. Through this practice, a deeper understanding of the roles and interrelationships of the parameters can be gained. This will familiarize users with the process of generating kmodel and help them configure parameters more accurately to obtain the desired results.

#### 6.3.1.4 Using K230Runtime for inference {#6314-使用k230runtime进行推理}

To verify the correctness of kmodel, we need to use K230Runtime to reason for kmodel, ensuring that the read image, preprocess, run, postprocess, display results are consistent with the corresponding processes in ONNX.

![onnx2kmodel.png](../../../../../../docs/CanaanK230/part4/${images}/onnx2kmodel.png)

Because the K230 development board debugging is quite complex, so we provide some auxiliary tools and share experience to help users verify the correctness of K230 end inference. Since inference process, the main part is run, preprocessing, postprocessing, then we describe the common methods of debugging these three parts.

**run：**

- Simulator: simulates the inference process of kmodel on k230 on PC side, for comparing the consistency of kmodel and onnx outputs;
- Main_nncase: kmodel at the K230 end of the inference, for comparison between the analogic inference kmodel and the actual inference kmodel results;
- If neither is the case, then the kmodel is correctly generated.

**Pre-treatment:**

- After the original image has been preprocessed, dump the preprocessed image to check whether the preprocessing is correct.

**Reprocessing:**

- If the Simulator is correct, feed the Simulator output bin file as kmodel output to the postprocessor and see if the postprocessor results match the ONNX postprocessor results.

##### 6.3.1.4.1 Validating kmodel with Simulator {#63141-使用simulator验证kmodel}

Simulator: simulates the inference process of kmodel on k230 on PC side, for comparing the consistency of kmodel and onnx outputs;

###### 1. Create input.bin {#1生成inputbin}

Before using the Simulator to validate kmodel, you need to prepare the input file. Since kmodel includes some preprocessing, you need to generate different preprocessed files for the same image. `onnx_input.bin、kmodel_input.bin`。

| Name               | Onnx_input.bin build process                  | kmodel_input.bin build process              |
| ------------------ | --------------------------------------- | ------------------------------------- |
| **Source -&#62; Target**       | **（uint8,hwc,bgr->float32,nchw,bgr）** | **（uint8,hwc,bgr->uint8,nchw,rgb）** |
| Original drawing               | （1024,624,3），uint8，hwc，bgr         | （1024,624,3），uint8，hwc，bgr       |
| padding            | （1024,1024,3）, uint8，hwc，bgr        | （1024,1024,3）, uint8，hwc，bgr      |
| resize             | （640,640,3）, uint8，hwc，bgr          | （640,640,3）, uint8，hwc，bgr        |
| dequantize         | （640,640,3）, float32，hwc，bgr        | —                                     |
| normalization      | （640,640,3），float32，hwc，bgr        | —                                     |
| bgr->rgb           | —                                       | （640,640,3）, uint8，hwc，rgb        |
| transpose          | （3,640,640），float32，chw，bgr        | （3,640,640），uint8，chw，rgb        |
| Dimensional extension (optional) | （1,3,640,640），float32，chw，bgr      | （1,3,640,640），uint8，chw，rgb      |

**Notes**: Generate pre-treatment required by kmodel_input.bin as part of the pre-treatment required by kmodel to generate onnx_input.bin - pre-treatment required by kmodel (transpose, dequantize, normalization, swapRB)

(1) Dimension extension can be omitted (bin file can be reshape when reading, bin generated when it can be omitted).

(2) Why isn't kmodel_input.bin needed to dequantize and normalize?

(3) Why do you need to generate kmodel_input.bin need bgr-&#62;rgb? When generating face detection kmodel, due to the actual need, preprocessing opened swapRB switch, used for rgb-&#62;bgr, correspondingly, when generating kmodel_input.bin, it is necessary to first convert data to rgb sequence;

(4) Transpose also put in kmodel, why generate kmodel_input.bin still need transpose? Because of the generation of kmodel, if the preprocessing switch is turned on, the relevant parameters of transpose must be set, we face detection kmodel actual input is `NCHW` The input_layout is set to `NCHW` The two are consistent, so the transpose is NCHW2NCHW, and there is no actual conversion.

**The process of generating input.bin**: (placed in the preprocessing method of the onnx inference)

![image-20240219144839973](../../../../../../docs/CanaanK230/part4/${images}/image-20240219144839973.png)

![image-20240220185134172](../../../../../../docs/CanaanK230/part4/${images}/image-20240220185134172.png)

###### 2. Simulator verification {#2simulator验证}

**Emulator APIs** The interface is as shown in the following diagram. If you can't see it in GitHub [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240221140036235](../../../../../../docs/CanaanK230/part4/${images}/image-20240221140036235.png)

**Simulator process:**

For the same image, generate different onnx_input.bin and kmodel_input.bin using different preprocessing,

- Feed onnx_input.bin to onnx, and onnx infers cpu_results;
- Feeding kmodel_input.bin to kmodel and receiving nncase_results after Simulator 's inference;
- Calculates the cosine similarity of cpu_results and nncase_results, and determines whether the resulting kmodel is correct by the size of the similarity.

```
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



The above script can satisfy most of the comparison validation for onx and its kmodel, usually without much modification. `input_shape` That's it.

```
python mobile_retinaface_onnx_simu_640.py \
        --target k230 --model onnx/FaceDetector.onnx \
        --model_input bin/face_det_0_640x640_float32.bin \
        --kmodel onnx/k230_face_detection_data_100_640.kmodel \
        --kmodel_input bin/face_det_0_640x640_uint8.bin
```



```
#If you have downloaded the code, ignore the clone step.
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd kmodel_related/kmodel_export
./build_model.sh
```



The higher the similarity of the onnx and Simulator cosine, the better, generally above 0.99 is satisfied; if below 0.99 but above 0.95, further analysis can be done **Onboard verification** The kmodel is a function that determines whether the generated kmodel meets the actual needs.

![image-20240220191227828](../../../../../../docs/CanaanK230/part4/${images}/image-20240220191227828.png)

&#42;&#42;Note:&#42;&#42; When running the simulator, the following environment variables must be added first (contained in the build_model.sh file):

```
export NNCASE_PLUGIN_PATH=$NNCASE_PLUGIN_PATH:/usr/local/lib/python3.8/dist-packages/
export PATH=$PATH:/usr/local/lib/python3.8/dist-packages/
source /etc/profile
```



##### 6.3.1.4.2 Validate kmodel with main_nncase {#63142-使用main_nncase验证kmodel}

Simulator's inference kmodel and the upper-board inference kmodel are generally consistent, but do not rule out that there is a certain difference between Simulator and the actual board in individual cases. To verify the consistency of the two, the main_nncase tool is needed to verify whether Simulator's inference kmodel is consistent with the results of the actual inference kmodel; the use of this tool requires the call nncase **KPU Runtime APIs (C++)**。

KPU runs with APIs providing various interfaces for kmodel 's inference, as shown in the figure below. If github is not visible [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240221141307953](../../../../../../docs/CanaanK230/part4/${images}/image-20240221141307953.png)

**main_nncase Validation Process**(I have a rough impression of the KPU call for K230):

- Loading kmodel
- Set kmodel input: Read kmodel_input.bin file
- Set the kmodel output
- Inference kmodel
- Get kmodel output
- Comparison of Simulator Inference kmodel and Onboard Inference kmodel results similarity

**Notes**: The main_nncase tool is suitable for all kmodel verifications, and does not need to be modified by itself. The corresponding parameters of the command line can only be modified when executed.

```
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



Compile the above C++ code, and it will `k230_bin` Under the index `debug` Copy the directory to the k230 development board.

```
#In the docker container, if you have downloaded code, ignore the clone step
docker exec -it v1.3_0219_lj /bin/bash
cd src/reference
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis.git
cd K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
./build_app.sh debug
```



```
# On the little core:
# The little core shared/sharefs/
cd /sharefs/
#Example: When executing, replace the source directory with your own directory
scp liujie@10.10.1.22:/xxx/k230_bin/debug /sharefs/ 

# Big core on
cd /sharefs/k230_bin/debug
#./face_detect_main_nncase.sh
./main_nncase.elf face_detect_640.kmodel face_det_0_640x640_uint8.bin face_det_0_k230_simu.bin face_det_1_k230_simu.bin face_det_2_k230_simu.bin
```



![image-20240221112222263](../../../../../../docs/CanaanK230/part4/${images}/image-20240221112222263.png)

The results of implementation show that:

- Face detection kmodel **Memory**: about 1M
- Face detection kmodel **Speed of inference**：26.6ms
- Face detection **Simulator and Onboard inference Similarities**: output 0,2 pass, byte level is completely consistent; output 1 fail, float level cosine similarity is 1. Generally above 0.99 can meet the requirements

The results of the metamorphator test generally met the requirements, and the results of main_nncase met the requirements, so the resulting profile test kmodel is probably not problematic.

##### 6.3.1.4.3 Using K230Runtime for inference {#63143-使用k230runtime进行推理}

![image-20240223100614823](../../../../../../docs/CanaanK230/part4/${images}/image-20240223100614823.png)

[face_detection code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/face_detection)

```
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



Using K230Runtime inference kmodel requires detailed knowledge of K230Runtime's description document, and to simplify the inference process, the interface K230Runtime is sealed, where `ai_base.cc、scoped_timing.hpp、utils.cc、vi_vo.h` The K230Runtime is a built-in method that does not require modification; for different models, users do not have to worry about K230Runtime-related operations, just install the K230Runtime. `face_detection.cc`、`main.cc` Copy one, and only modify the corresponding constructor function, pre_process, and post_process.

###### 1. Read a picture or video frame {#1读取图片或视频帧}

（1）**Reading the image**

```
cv::Mat ori_img = cv::imread(xxx);
```



（2）**Read video frames**

**Background knowledge**：

（1）**vi_vo.h Profile**：`vi_vo.h` Mainly enclosed video input, video output related configuration. We according to `vi_vo.h` It's built. `test_vi_vo` Example, example shows how to use vi, vo part.

vi: video input, related to sensor, see for details [K230_VICAP_API Reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_VICAP_API参考.md)、[K230_VICAP_SENSOR_Parameter Partition Reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_VICAP_SENSOR_参数分区参考.md)、[K230_Camera_Sensor Adaptation Guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md)。

- Sensor Startup
- Dump a frame of data from the sensor
- Save data in sensor as png
- Release sensor current frame
- Sensor stops

vo: video output, related to display, see for details [K230_Video output_API reference.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_视频输出_API参考.md)

- Draw a box or text to cv::Mat and insert it into the corresponding vo osd channel
- Release osd block

（2）**Example of reading video frames**：[test_vi_vo demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_vi_vo)

###### 2. Pre-treatment {#2预处理}

**Background knowledge**：

（1）**About the Author**: Uitls mainly encapsulates common functions, nncase AI2D associated operations, and AI2D related sections include Affin, Crop, Resize, Padding pre-processing operations, which accelerate pre-processing of images.

（2）**Pre-treatment examples**：[test_utils demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_utils)

If **Runtime APIs for AI2D** Interested, please see for details `K230_nncase_开发指南.md` If you can't see it, you can't see it. [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240222134841039](../../../../../../docs/CanaanK230/part4/${images}/image-20240222134841039.png)

**Face detection preprocessing**：

**Background knowledge**: Parameters remain unchanged, `ai2d_builder_` can be called repeatedly; parameter changes require the creation of new `ai2d_builder_`。

For image preprocessing: because different images have different sizes, the AI2D parameters change every time for the padding_resize method, and you need to recall Utils::padding_resize_one_side to create a new one. `ai2d_builder_` to pre-treatment.

![padding_resize.png](../../../../../../docs/CanaanK230/part4/${images}/padding_resize.png)

For video stream preprocessing: because different frames have the same size, the padding value is not changed; therefore for `padding_resize` The method is that the parameters of AI2D remain unchanged, and the image of the new frame is copied to the `ai2d_in_tensor_` After that, just `ai2d_builder_->invoke`(The face construction function has already been constructed)`ai2d_builder_`(Call)

```
//face_detection.cc
// ai2d for image
void FaceDetection::pre_process(cv::Mat ori_img)
{
    ScopedTiming st(model_name_ + " pre_process image", debug_mode_);
    std::vector<uint8_t> chw_vec;
    Utils::bgr2rgb_and_hwc2chw(ori_img, chw_vec);
    Utils::padding_resize_one_side({ori_img.channels(), ori_img.rows, ori_img.cols}, chw_vec, {input_shapes_[0][3], input_shapes_[0][2]}, ai2d_out_tensor_, cv::Scalar(123, 117, 104));
    if (debug_mode_ > 1)  //Verify that the preprocessing is correct, and check that the current preprocessing matches the onnx preprocessing: dump image after preprocessing
    {
        auto vaddr_out_buf = ai2d_out_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
        unsigned char *output = reinterpret_cast<unsigned char *>(vaddr_out_buf.data());
        Utils::dump_color_image("FaceDetection_input_padding.png",{input_shapes_[0][3],input_shapes_[0][2]},output);
    }
}

// ai2d for video
void FaceDetection::pre_process()
{
    ScopedTiming st(model_name_ + " pre_process video", debug_mode_);
    size_t isp_size = isp_shape_.channel * isp_shape_.height * isp_shape_.width;
    auto buf = ai2d_in_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();
    memcpy(reinterpret_cast<char *>(buf.data()), (void *)vaddr_, isp_size);
    hrt::sync(ai2d_in_tensor_, sync_op_t::sync_write_back, true).expect("sync write_back failed");
    ai2d_builder_->invoke(ai2d_in_tensor_, ai2d_out_tensor_).expect("error occurred in ai2d running");

    if (debug_mode_ > 1)  //Verify that the preprocessing is correct, and check that the current preprocessing matches the onnx preprocessing: dump image after preprocessing
    {
        auto vaddr_out_buf = ai2d_out_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
        unsigned char *output = reinterpret_cast<unsigned char *>(vaddr_out_buf.data());
        Utils::dump_color_image("FaceDetection_input_padding.png",{input_shapes_[0][3],input_shapes_[0][2]},output);
    }
}
```



###### 3.kmodel run

**Background knowledge**：

（1）**About the AIBase** AIBase mainly encapsulates KPU-related operations, including loading kmodel on AI devices (such as k230), setting kmodel input data, and executingkpu/cpuComputing, obtaining kmodel output data, etc., the AIBase encapsulation simplifies the KPU call process.

（2）**kmodel inference example**(main_nncase modified to demo based on AIBase): [test_aibase demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_aibase)。

&#42;&#42;KPU Runtime APIs (KPU Runtime AIPS)&#42;&#42; interface is shown in the following diagram. See for details `K230_nncase_开发指南.md` If you can't see it, you can't see it. [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240223100614822](../../../../../../docs/CanaanK230/part4/${images}/image-20240223100614822.png)

**Face detection kmode inference**：

```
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



###### 4. Post-processing {#4后处理}

**Post-onnx processing:**

![image-20240223153101754.png](../../../../../../docs/CanaanK230/part4/${images}/image-20240223153101754.png)

**c++ postprocessing (see code for details)**：

```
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



| Onnx post processing process                        | kmodel post-processing process                                      |
| ------------------------------------- | ----------------------------------------------------- |
| 1. Decode loc, landms                     | 1. Filtering Conf, Loc, Landms (number order: 16800-&#62; hundreds)        |
| 2. Filtering config, loc, landms               | 2. Sort by config for config, loc, landms (reduce sorting time) |
| 3. Sort by config, loc, landms | 3.nms + decoding loci, landms                               |
| 4.nms                                 | 4. Convert the face detection results to the original image size                        |
| 5.top_k                               |                                                       |

The kmodel inference process after the ordering is more suitable for C++ code.

**Face detection post-processing code**：

```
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

- **retinaface**：[Face detection post_process](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/face_detection/face_detection.cc)
- **yolov5**：[post_process = 1](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/falldown_detect/falldown_detect.cc)
- **yolov8**：[post_process :](https://github.com/kendryte/k230_sdk/blob/main/src/reference/ai_poc/head_detection/head_detection.cc)

###### 5. Displaying results {#5显示结果}

**Examples of displaying results**：[test_vi_vo demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_vi_vo)

###### 6. Compilation, implementation {#6编译执行}

Clone code to a started docker container `src/reference/` Contents, implementation `build_app.sh`。

```
docker exec -it v1.3_0219_lj /bin/bash
cd src/reference
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis.git
cd K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
./build_app.sh debug         #build_app.sh
```



set `k230_bin` Under the index `face_detect` Copy the directory to the k230 little core `/sharefs` Contents.

```
k230_bin
├── debug            #Files used for debugging
│   ├── face_det_0_640x640_uint8.bin    #Face detection kmodel input file
│   ├── face_det_0_k230_simu.bin        #Face detection simulator 1st output file
│   ├── face_det_1_k230_simu.bin        #Face detection simulator 2nd output file
│   ├── face_det_2_k230_simu.bin        #Face detection simulator 3rd output file
│   ├── face_detect_640.kmodel          #Face detection kmodel
│   ├── face_detect.jpg                 #Face detection based on input image when image inference
│   ├── face_detect_main_nncase.sh      #Face detection kmodel onboard verification run script
│   ├── face_detect_main_nncase_with_aibase.sh #Face detection kmodel onboard verification run script
│   ├── face_recg_0_112x112_uint8.bin
│   ├── face_recg_0_k230_simu.bin
│   ├── face_recognize.kmodel
│   ├── face_recognize_main_nncase.sh
│   ├── main_nncase.elf                 #Face detection kmodel onboard verification executable file
│   ├── test_aibase.elf                 #test_aibase demo generates executable file
│   ├── test_scoped_timing.elf          #test_scoped_timing demo generates executable file
│   ├── test_utils.elf                  #test_utils demo generates executable file
│   └── test_vi_vo.elf                  #test_vi_vo demo generates executable file
├── face_detect     #Face detection
│   ├── face_detect_640.kmodel
│   ├── face_detect_image.sh
│   ├── face_detection.elf
│   ├── face_detect_isp.sh
│   └── face_detect.jpg
└── face_recognize   #Face recognition, face detection can be ignored
    ├── db
    ├── face_detect_640.kmodel
    ├── face_recognition.elf
    ├── face_recognize_isp.sh
    └── face_recognize.kmodel
```



- (1) Pre-treatment is correct

Set debug_mode to 2 to save the preprocessed image.

```
# The little core shared/sharefs/
# On the little core
cd /sharefs/
#Example: When executing, replace the source directory with your own directory
scp liujie@10.10.1.22:/xxx/k230_bin /sharefs/ 

#On big core (if just booted, press q+Enter to exit the boot program)
cd /sharefs/k230_bin/face_detect
./face_detection.elf face_detect_640.kmodel 0.5 0.2 face_detect.jpg 2
#On the little core
cd  /sharefs/k230_bin/face_detect
scp FaceDetection_input_padding.png username@ip:dir
```



To be generated `FaceDetection_input_padding.png` If there is a problem, it is necessary to see the sensor original diagram is not a problem, the pre-processing parameters set correctly.

![FaceDetection_input_padding](../../../../../../docs/CanaanK230/part4/${images}/FaceDetection_input_padding.png)

- (2) The post-processing is correct

Set debug_mode to 3 to verify that the process is correct.

```
# The little core shared/sharefs/
# On the little core
cd /sharefs/
#Example: When executing, replace the source directory with your own directory
scp liujie@10.10.1.22:/xxx/k230_bin /sharefs/ 

#On big core (press q+Enter to exit the bootloader)
cd /sharefs/k230_bin/face_detect
./face_detection.elf face_detect_640.kmodel 0.5 0.2 face_detect.jpg 3
#On the little core
cd  /sharefs/k230_bin/face_detect
scp face_detection_result.jpg username@ip:dir
```



To be generated `face_detection_result.jpg` If the code is not correct, it is necessary to carefully check the post-processing part of the code, print debugging.

![face_detection_result.jpg](../../../../../../docs/CanaanK230/part4/${images}/face_detection_result-1721612140878-88.jpg)

- (3) Execute on big core `face_detect_isp.sh` You can then perform a inference process based on the video stream.

```
#On the big core
cd /sharefs/k230_bin/face_detect
./face_detect_isp.sh
```



### 6.3.2 Face Recognition Demo {#632-人脸识别demo}

Face recognition is a widely used face task that compares the current face with a known face identity database to determine whether to recognize the current face. Face recognition generally involves two steps: face registration and face recognition, with face registration being used to build a face database, and face recognition being used to identify faces in the database. **Face Registration** Image acquisition-&#62;Face positioning-&#62;Face alignment-&#62;Feature extraction-&#62;Database saving **Face recognition** Image acquisition-&#62;Face positioning-&#62;Face alignment-&#62;Feature extraction-&#62;Feature comparison-&#62;Gives identification results **Face Alignment** For an image, the face detection model outputs the face target frame coordinates and five face key points. Before facial recognition, the detected face frame must be aligned; that is, the face must be rotated in the 2D plane to reduce the differences caused by the rotation of the face, in order to facilitate subsequent more accurate facial recognition.

![image-20240227110308196](../../../../../../docs/CanaanK230/part4/${images}/image-20240227110308196.png)

#### 6.3.2.1 PyTorch to ONNX conversion {#6321-pytorch到onnx转换}

When choosing a face recognition model, it is generally recommended to choose a lightweight model, and the backbone parameters are generally smaller than resnet50. Therefore, we chose MobileFaceNet based on MobileNet and higher accuracy as our face recognition model. [Xiaoccer/MobileFaceNet_Pytorch](https://github.com/Xiaoccer/MobileFaceNet_Pytorch)

- Load pth or ckpt model to cpu
- Build random model input
- Export onnx model

**Notes**:pth,onnx support dynamic input, while K230 model does not support dynamic input for the time being, so onnx enters the shape fixed when exporting onnx.

```
#convert_to_onnx.py
import numpy as np
import torch
from core import model               #Varies by model

def convert_onnx(net, path_module, output, opset=11):
    assert isinstance(net, torch.nn.Module)
    img = np.random.randint(0, 255, size=(112, 112, 3), dtype=np.int32)
    img = img.astype(np.float)
    img = (img / 255. - 0.5) / 0.5  # torch style norm
    img = img.transpose((2, 0, 1))
    img = torch.from_numpy(img).unsqueeze(0).float()

    ckpt = torch.load(path_module,map_location='cpu')
    net.load_state_dict(ckpt['net_state_dict'],strict=True)
    net.eval()
    torch.onnx.export(net, img, output, input_names=["data"], keep_initializers_as_inputs=False, verbose=False,
                      opset_version=opset)

if __name__ == '__main__':
    net = model.MobileFacenet()
    input_file = 'model/best/068.ckpt'
    output_file = 'model/best/MobileFaceNet.onnx'
    convert_onnx(net, input_file, output_file)
```



**Implementation steps:**

set [Code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/) The library is a library that is used to store the files of the user.

```
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd onnx_related/onnx_export
git clone https://github.com/Xiaoccer/MobileFaceNet_Pytorch
cp face_recognition_convert_to_onnx.py MobileFaceNet_Pytorch/
cd MobileFaceNet_Pytorch
#Install Dependencies Library
python face_recognition_convert_to_onnx.py
```



#### 6.3.2.2 Using ONNXRuntime for Inference {#6322-使用onnxruntime进行推理}

##### 6.3.2.2.1 Face alignment {#63221-人脸对齐}

Commonly used face recognition training sets are MS1MV2, MS1MV3, Glint360K, and the production of these data sets generally requires pre-processing of complete face images, i.e. first performing face detection, then aligning faces for each face, and then saving the aligned face image.

**Face Alignment**: For an image, the face detection model outputs the face target frame coordinates and five face key points, and before facial recognition is performed, the detected face needs to be aligned; that is, the face is rotated in the 2D plane to reduce the differences caused by the rotation of the face, in order to facilitate subsequent more accurate facial recognition.

x.png: original image, x_affine.png: aligned face

![image-20240226154210101](../../../../../../docs/CanaanK230/part4/${images}/image-20240226154210101.png)

```
def st_image(ori_image, landmarks):
    #Standard face-to-face five-point position (112x112 resolution)
    le_g = [38.2946, 51.6963]
    re_g = [73.5318, 51.5014]
    nose_g = [56.0252, 71.7366]
    l_mouth_g = [41.5493, 92.3655]
    r_mouth_g = [70.7299, 92.2041]
    #The real face five positions
    le = landmarks[0, :]
    re = landmarks[1, :]
    nose = landmarks[2, :]
    l_mouth = landmarks[3, :]
    r_mouth = landmarks[4, :]
    landmark_get = np.float32([le, re, nose, l_mouth, r_mouth])
    landmark_golden = np.float32([le_g, re_g, nose_g, l_mouth_g, r_mouth_g])
    #Calculate the conversion from real face to standard face
    tform = trans.SimilarityTransform()
    tform.estimate(np.array(landmark_get), landmark_golden)
    M = tform.params[0:2, :]
    #The face of the man after transformation
    affine_output = cv2.warpAffine(ori_image, M, (112, 112), borderValue=0.0)
    return affine_output
```



##### 6.3.2.2.2 Image pre-processing {#63222-图像预处理}

Preprocessing build (common methods: padding_resize, crop_resize, resize, affine, normalization): refer to train.py, test.py, predict.py, and the available onx inference scripts.

**Building facial recognition preprocessing code:**

![image-20240226160055218](../../../../../../docs/CanaanK230/part4/${images}/image-20240226160055218.png)

```
#mobile_face_net.py：MobileFaceNet
def pre_process(self,img,to_bin = True):
    # bgr->rgb,uint8,(112,112,3)
    img = img[..., ::-1]
    # Dequantize,float32,(112,112,3)
    img = np.array(img, dtype='float32')
    #Normalization ，float32,(112,112,3)
    for i in range(3):
        img[:, :, i] -= self.normalize_mean
        img[:, :, i] /= self.normalize_std
    # transpose，hcw->chw,float32,(3,112,112)
    img = np.transpose(img, [2, 0, 1])
    # 3D expanded to 4D, input_data, float32, (1,3,112,112)
    input_data = np.expand_dims(img, 0)
    return input_data
```



&#42;&#42;Reference:&#42;&#42; Face recognition preprocessing code reference train.py dataloader, remove flip not suitable for inference use (data enhancement), only leave the necessary onx inference bgr-&#62;rgb ([scipy](https://so.csdn.net/so/search?q=scipy&spm=1001.2101.3001.7020).misc.imread reads image data in RGB format), Normalization (minus mean minus std), hwc-&#62;chw (transpose).

![image-20240226160816525](../../../../../../docs/CanaanK230/part4/${images}/image-20240226160816525.png)

##### 6.3.1.2.3 onnx run

Preprocessed data is fed to the model, and the onx inference results are obtained.

```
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

#mobile_face_net.py
def farward(self, input_data):
    embedding = self.model.forward(input_data)
    return embedding[0]
```



##### 6.3.1.2.4. Post-processing {#63124-后处理-1}

After the model extracts the features, it is placed in the database for use in the subsequent face comparison. To simplify the code, we have for the time being left out the database preparation process and put it into the face comparison process.

##### 6.3.1.2.5 Face comparison results {#63125-人脸对比结果}

Read multiple faces, extract features for each face, and save the features after normalization to the list. Finally compare the first face in the current list with the similarity of the list.

```
face_recg = MobileFaceNet()

embeddings = []
for i,img_file in enumerate(img_lists):
    ori_img = cv2.imread(img_file)
    input_data = face_recg.pre_process(ori_img)
    embedding = face_recg.farward(input_data)
    # Normalization of model attributes and subsequently placement in database
    embedding_norm = preprocessing.normalize(embedding)
    embeddings.append(embedding_norm)       #Simulate the database build process

# Obtaining the first facial characteristic and comparing it with other facial characteristics   
embedding_one = embeddings[0]
scores = np.array([np.sum(embedding_one * emb_database) / 2 + 0.5 for emb_database in embeddings])
print("scores:",scores)
```



`img_lists`：

![image-20240304105854986](../../../../../../docs/CanaanK230/part4/${images}/image-20240304105854986.png)

If the threshold value is set to 0.75, it means that 0 and 1 are the same face, and 0 and 2 are different faces.

![image-20240227130213074](../../../../../../docs/CanaanK230/part4/${images}/image-20240227130213074.png)

#### 6.3.2.3 ONNX to kmodel conversion {#6323-onnx到kmodel转换}

![image-20240226162226960.png](../../../../../../docs/CanaanK230/part4/${images}/image-20240226162226960.png)

##### 6.3.2.3.1 Configuring kmodel generation parameters {#63231-配置kmodel生成参数}

###### 1. Compile parameters: CompileOptions {#1编译参数compileoptions-1}

For the specific reasons for this setting, refer to the compilation parameter setting method in 6.3.1.3.1.

```
# 1. Set compile parameters, compile_options
compile_options = nncase.CompileOptions()
# Specify the compilation target, such as 'cpu', 'k230', cpu generates kmodel that is inferred on the CPU, k230 generates kmodel that is inferred on k230 (kpu)
compile_options.target = args.target
# Preprocessing
compile_options.preprocess = True
# (1) Preprocessing---Transpose related parameters
# If preprocess is True, must specify
input_shape = [1, 3, 112, 112]
compile_options.input_shape = input_shape
# The default is "%1"
# compile_options.input_layout = "NCHW"
compile_options.input_layout = "0,1,2,3"

# (2) Preprocessing---SwapRB related parameters
compile_options.swapRB = False

# (3) Pre-processing---Dequantize related parameters
# Specifies the type of input data when preprocessing, default "float"; when preprocess is True, must be specified as "uint8" or "float32"
compile_options.input_type = 'uint8'            
# input_type=‘uint8’Data range after reverse quantification
compile_options.input_range = [0, 255]

# (4) Preprocessing---Normalization related parameters
compile_options.mean = [ 127.5,127.5,127.5]
compile_options.std = [128.0, 128.0, 128.0]

# Post-processing
# compile_options.output_layout = "NCHW"
#Compiler class, configures the compiler according to the compilation parameters, for compiling neural network models
compiler = nncase.Compiler(compile_options)
```



###### 2. Import parameters: ImportOptions {#2导入参数importoptions-1}

Class ImportOptions, which configures the nncase import options, is rarely set separately, using default parameters.

```
# 2. Set import parameters, import_options (default is generally sufficient)
import_options = nncase.ImportOptions()
model_file = onnx_simplify(args.model, dump_dir)
model_content = read_model_file(model_file)
compiler.import_onnx(model_content, import_options)
```



###### 3. Quantifying parameters after training: PTQTensorOptions {#3训练后量化参数ptqtensoroptions-1}

Post Training Quantization (PTQ), PTQ is a method of maintaining model accuracy while reducing the computing resources required for inference by mapping model weights from float32 to uint8 or uint16; when target = "k230", PTQ is a mandatory parameter, defaulting to uint8 quantification.

Using uint8 quantification can meet the facial recognition accuracy requirements, so use the default uint8 quantification; correction sets are 100; assuming that 100 correction sets take a long time to generate a kmodel, the correction sets can be reduced appropriately.

```
# 3. Set quantification parameters, ptq_options
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
compiler.use_ptq(ptq_options)
```



##### 6.3.2.3.2 Preparation of correction sets {#63232-校正集准备}

The quantification factor can be calculated using a small set of corrections, which allows for a rapid quantification of the model. The use of the quantification model for predictions reduces the amount of computations, memory and model size.

**Correctional collection** General choice **Validation set** of **100 pictures** The crew was very friendly. [Face recognition model](https://github.com/Xiaoccer/MobileFaceNet_Pytorch) The validation set is `LFW` Therefore, the choice `LFW` 100 images as a correction set.

**Note:**

(1) If kmodel **It takes a long time to generate** Or, if the validation set is small, try with less than 100 data

（2）`generate_data` functions, generated data formats, required **General guarantee** Consistent with the data format fed to kmodel during actual inference, otherwise generating kmodel will be problematic.

```
def generate_data(shape, batch, calib_dir):
    # The generated data is consistent with the actual kmodel input data, because when generating kmodel, only the preprocessing set in the parameters is done
    # Preprocessing required for the generated correction set data ≈ onnx preprocessing - preprocessing based on preprocessing parameters set, included in kmodel
    # Onnx preprocessing: bgr->rgb, transpose, normalization, dequantize, 3D to 4D
    # Preprocessing included in kmodel: dequantize, normalization
    img_paths = [os.path.join(calib_dir, p) for p in os.listdir(calib_dir)]
    data = []
    for i in range(batch):
        assert i < len(img_paths), "calibration images not enough."
        # Reads the image and converts it to RGB
        img_data = Image.open(img_paths[i]).convert('RGB')
        # transpose 
        img_data = np.transpose(img_data, (2, 0, 1))
        data.append([img_data[np.newaxis, ...]])
    return np.array(data)

input_shape = [1, 3, 112, 112]
......
ptq_options = nncase.PTQTensorOptions()
    ptq_options.samples_count = 100
    # Correct set data preprocessing, processing the original chart as kmodel required data
    ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
    # Calculate the quantification factor using samples_count calibration data
    compiler.use_ptq(ptq_options)
......
```



##### 6.3.2.3.3 Generating kmodel {#63233-生成kmodel}

**Generation environment**:6.2.2 Build Compilation Environment

**Generation Steps**：

```
cd k230_sdk/src/reference
#If you have downloaded the code, ignore the clone step.
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd kmodel_related/kmodel_export
#python mobile_face.py --target k230 --model onnx/MobileFaceNet.onnx --dataset lfw
./build_model.sh
```



```
-rw-r--r--+ 1 root root 1319744 Feb 29 14:56 face_recognize.kmodel
```



#### 6.3.2.4 Using K230Runtime for inference {#6324-使用k230runtime进行推理}

##### 6.3.2.4.1 Simulator validation kmodel {#63241-simulator验证kmodel}

After generating the kmodel for face recognition, to verify the accuracy of the kmodel, the output of the kmodel and the output of the onnx must be compared using the Simulator, which calls the **Emulator APIs (Python)**。

###### 1. Create input.bin {#1生成inputbin-1}

Before using simulator to validate kmodel, you need to be prepared to enter the file. Since kmodel includes partial pre-processing, different onnx_input.bin, kmodel_input.bin is needed for the same picture.

| Name               | Onnx_input.bin build process                  | kmodel_input.bin build process              |
| ------------------ | --------------------------------------- | ------------------------------------- |
| **Source -&#62; Target**       | **（uint8,hwc,bgr->float32,nchw,bgr）** | **（uint8,hwc,bgr->uint8,nchw,rgb）** |
| Original drawing               | (112,112,3) ,uint8, hwc,bgr             | (112,112,3) ,uint8,hwc,bgr            |
| bgr->rgb           | （112,112,3），uint8，hwc，rgb          | （112,112,3），uint8，hwc，rgb        |
| dequantize         | （112,112,3），float32，hwc，rgb        | —                                     |
| normalization      | （112,112,3），float32，hwc，rgb        | —                                     |
| transpose          | （3,112,112），float32，chw，rgb        | （3,112,112），uint8，chw，rgb        |
| Dimensional extension (optional) | （1,3,112,112），uint8，chw，rgb        | （1,3,112,112），uint8，chw，rgb      |

**Notes**: generated kmodel contains partial pre-treatment to generate kmodel_input.bin pre-treatment to produce onnx_input.bin pre-treatment to be required - kmodel contains pre-treatment (transpose, dequantize, normariation)

(1) Dimension extension can be omitted (bin file can be reshape when reading, bin generated when omitted)

(2) Transpose is also put into kmodel, why generate kmodel_input.bin still need transpose? Because of the generation of kmodel, if the preprocessing switch is turned on, the relevant parameters of transpose must be set, we face recognition kmodel actual input is `NCHW` The input_layout is set to `NCHW` The two are consistent, so the transpose is NCHW2NCHW, and there is no actual conversion.

![image-20240226174214155](../../../../../../docs/CanaanK230/part4/${images}/image-20240226174214155.png)

```
-rw-r--r-- 1 root root 147K Feb 26 16:37 face_recg_0_112x112_float32.bin
-rw-r--r-- 1 root root  37K Feb 26 16:37 face_recg_0_112x112_uint8.bin
```



###### 2. Simulator verification {#2simulator验证-1}

The interface of the emulator APIs is shown in the following diagram. [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240221140036235](../../../../../../docs/CanaanK230/part4/${images}/image-20240221140036235-1721612171285-107.png)

**Simulator process**: (The process is basically the same as face detection, only change input_shape, input_bin_file)

- For the same image, generate different onnx_input.bin and kmodel_input.bin using different preprocessing;
- Feed onnx_input.bin to onnx, and onnx infers cpu_results;
- Feeding kmodel_input.bin to kmodel and receiving nncase_results after Simulator 's inference;
- Calculates the cosine similarity of cpu_results and nncase_results, judging by the size of the similarity the consistency of kmodel ' s simulation inference and that ofonnx.

```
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
    input_shape = [1, 3, 112, 112]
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
        input_bin_file = 'bin/face_recg_{}_{}_simu.bin'.format(i,args.target)
        nncase_result.tofile(input_bin_file)
        nncase_results.append(copy.deepcopy(nncase_result))

    # 3. Calculate the similarity of onnx and simulator
    for i in range(sim.outputs_size):
        cos = cosine(np.reshape(nncase_results[i], (-1)), np.reshape(cpu_results[i], (-1)))
        print('output {0} cosine similarity : {1}'.format(i, cos))

if __name__ == '__main__':
    main()
```



The above script can satisfy most of the comparison validation for onx and its kmodel, usually without much modification. `input_shape` That's it.

```
python mobile_face_onnx_simu.py --target k230 --model onnx/MobileFaceNet.onnx --model_input bin/face_recg_0_112x112_float32.bin --kmodel onnx/k230_mobile_face.kmodel --kmodel_input bin/face_recg_0_112x112_uint8.bin
```



```
#If you have downloaded the code, ignore the clone step.
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/ 
cd K230_AI_Demo_Development_Process_Analysis
cd kmodel_related/kmodel_export
#The above command line has been placed in build_model.sh 
./build_model.sh            
```



Generally, the higher the similarity of the onnx and Simulator cosine, the better, usually above 0.99 is satisfied; if it is less than 0.99, but above 0.96, it can be achieved by further **On-board inference verification** Whether the generated kmodel meets the actual effect requirements.

![image-20240226175528723](../../../../../../docs/CanaanK230/part4/${images}/image-20240226175528723.png)

&#42;&#42;Note:&#42;&#42; When running the Simulator, the following environment variables must be added first (contained in the build_model.sh file):

```
export NNCASE_PLUGIN_PATH=$NNCASE_PLUGIN_PATH:/usr/local/lib/python3.8/dist-packages/
export PATH=$PATH:/usr/local/lib/python3.8/dist-packages/
source /etc/profile
```



##### 6.3.2.4.2 Validate kmodel with main_nncase {#63242-使用main_nncase验证kmodel}

Simulator's inference kmodel and the board's inference kmodel are generally consistent, but it is not excluded that there is still a certain difference between Simulator and the actual board in individual cases. To verify the consistency of the two, it is necessary to use the main_nncase tool to verify whether Simulator's inference kmodel is consistent with the board's actual inference kmodel results; this tool needs to be called nncase **KPU Runtime APIs (C++)**。

KPU runs with APIs providing various interfaces for kmodel 's inference, as shown in the figure below. If github is not visible [K230_nncase_development guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/ai/K230_nncase_开发指南.md) The directory structure of the document can be downloaded locally and opened using the Typora tool.

![image-20240221141307953](../../../../../../docs/CanaanK230/part4/${images}/image-20240221141307953-1721612179148-112.png)

**main_nncase Validation Process:**

- Loading kmodel
- Set kmodel input: Read kmodel_input.bin file
- Set the kmodel output
- Inference kmodel
- Get kmodel output
- Comparison of Simulator Inference kmodel and Onboard Inference kmodel results similarity

```
//main_nncase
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



Compile the above C++ code and copy the generated k230_bin directory to the CanMV-K230 development board.

```
#In the docker container, if you have downloaded code, ignore the clone step
docker exec -it v1.3_0219_lj /bin/bash
cd src/reference
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis.git
cd K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
./build_app.sh debug
```



```
# On the little core:
# The little core shared/sharefs/
cd /sharefs/
#Example: When executing, replace the source directory with your own directory
scp liujie@10.10.1.22:/xxx/k230_bin/debug /sharefs/ 

# Big core on
cd /sharefs/k230_bin/debug
# face_recognize_main_nncase.sh
./main_nncase.elf face_recognize.kmodel face_recg_0_112x112_uint8.bin face_recg_0_k230_simu.bin
```



![image-20240226185940457](../../../../../../docs/CanaanK230/part4/${images}/image-20240226185940457.png)

The results of implementation show that:

- Face recognition kmodel **Memory**: about 2M
- Face recognition kmodel **Speed of inference**：1.21ms
- Face recognition **Simulator and Onboard inference Similarities**: output is fully consistent (byte level consistency)

##### 6.3.2.4.3 Using K230Runtime for inference {#63243-使用k230runtime进行推理}

**The process:**

![image-20240226185940459.png](../../../../../../docs/CanaanK230/part4/${images}/image-20240226185940459.png)

**Identification process:**

![image-20240226185940458.png](../../../../../../docs/CanaanK230/part4/${images}/image-20240226185940458.png)

[face_recognition code](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/face_recognition)

```
├── ai_base.cc                  #AI base classes, install KPU runtime API, simplify kmodel related operations
├── ai_base.h
├── anchors_640.cc              #Face detection 640 resolution input corresponding anchor
├── CMakeLists.txt
├── face_detection.cc           #Face detection, preprocessing, kmodel inference, postprocessing
├── face_detection.h
├── face_recognition.cc         #Face recognition, preprocessing, kmodel inference, database matching
├── face_recognition.h
├── main.cc                     #Face Recognition Demo Main Process
├── README.md
├── scoped_timing.hpp           #Time class
├── utils.cc                    #Tool class, install common functions and AI2D runtime APIs, simplify preprocessing operations
├── utils.h
└── vi_vo.h                     #Enclosure sensor, display operation
```



Using K230Runtime inference kmodel requires detailed knowledge of K230Runtime's description document, and to simplify the inference process, the interface K230Runtime is sealed, where `ai_base.cc、scoped_timing.hpp、utils.cc、vi_vo.h`(a) Is a packaged method and does not require modification; `face_detection.cc` It has been implemented in the face detection demo, and can be copied directly; `face_recognition.cc` Just take it. `face_detection.cc` Copy one, modify the corresponding construct function, pre_process, post_process.

###### 1. Read a picture or video frame {#1读取图片或视频帧-1}

（1）**Reading the image**

```
cv::Mat ori_img = cv::imread(xxx);
```



（2）**Read video frames**

**Example of reading video frames**：[test_vi_vo demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_vi_vo)

###### 2. Pre-treatment {#2预处理-1}

**Background knowledge**: Parameters remain unchanged, `ai2d_builder_` can be called repeatedly; parameter changes require the creation of new `ai2d_builder_`。

**Face Recognition Image Preprocessing** The alignment of the faces is done by using the AI2D parameters, which are changed every time the face is aligned. `ai2d_builder_` to pre-treatment.

**Face Recognition Video Stream Preprocessing** The index of the image is the same as the index of the image. `ai2d_builder_` to pre-treatment.

```
// ai2d for image
void FaceRecognition::pre_process(cv::Mat ori_img, float *sparse_points)
{
    ScopedTiming st(model_name_ + " pre_process image", debug_mode_);
    get_affine_matrix(sparse_points);

    std::vector<uint8_t> chw_vec;
    Utils::bgr2rgb_and_hwc2chw(ori_img, chw_vec);
    Utils::affine({ori_img.channels(), ori_img.rows, ori_img.cols}, chw_vec, matrix_dst_, ai2d_out_tensor_);

    if (debug_mode_ > 1)
    {
        auto vaddr_out_buf = ai2d_out_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
        unsigned char *output = reinterpret_cast<unsigned char *>(vaddr_out_buf.data());
        Utils::dump_color_image("FaceRecognition_input_affine.png",{input_shapes_[0][3],input_shapes_[0][2]},output);
    }
}

// ai2d for video
void FaceRecognition::pre_process(float *sparse_points)
{
    ScopedTiming st(model_name_ + " pre_process_video", debug_mode_);
    get_affine_matrix(sparse_points);
    size_t isp_size = isp_shape_.channel * isp_shape_.height * isp_shape_.width;
    auto buf = ai2d_in_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();
    memcpy(reinterpret_cast<char *>(buf.data()), (void *)vaddr_, isp_size);
    hrt::sync(ai2d_in_tensor_, sync_op_t::sync_write_back, true).expect("sync write_back failed");
    Utils::affine(matrix_dst_, ai2d_builder_, ai2d_in_tensor_, ai2d_out_tensor_);

    if (debug_mode_ > 1)
    {
        auto vaddr_out_buf = ai2d_out_tensor_.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();
        unsigned char *output = reinterpret_cast<unsigned char *>(vaddr_out_buf.data());
        Utils::dump_color_image("FaceRecognition_input_affine.png",{input_shapes_[0][3],input_shapes_[0][2]},output);
    }
}
```



The sparse_point is obtained by: First, a face detection is performed, and the result of the face detection includes the sparse_point.

```
//main.cc
......
//Face detection and facial recognition examples share the same block of addresses when createdvaddr
FaceDetection face_det(argv[1], atof(argv[2]),atof(argv[3]), {SENSOR_CHANNEL, SENSOR_HEIGHT, SENSOR_WIDTH}, reinterpret_cast<uintptr_t>(vaddr), reinterpret_cast<uintptr_t>(paddr), atoi(argv[8]));

FaceRecognition face_recg(argv[4],atoi(argv[5]),recg_thres, {SENSOR_CHANNEL, SENSOR_HEIGHT, SENSOR_WIDTH}, reinterpret_cast<uintptr_t>(vaddr), reinterpret_cast<uintptr_t>(paddr), atoi(argv[8]));

//Every time a frame is read from the sensor, data is copied to vaddr
while (!isp_stop)
{
    ScopedTiming st("total time", 1);
    {
        // Reads one frame of image per sensor
        ScopedTiming st("read capture", atoi(argv[8]));
        memset(&dump_info, 0, sizeof(k_video_frame_info));
        ret = kd_mpi_vicap_dump_frame(vicap_dev, VICAP_CHN_ID_1, VICAP_DUMP_YUV, &dump_info, 1000);
        if (ret)
        {
            printf("sample_vicap...kd_mpi_vicap_dump_frame failed.\n");
            continue;
        }
    }

    {
        // Copy data read from sensor to vaddr
        ScopedTiming st("isp copy", atoi(argv[8]));
        auto vbvaddr = kd_mpi_sys_mmap_cached(dump_info.v_frame.phys_addr[0], size);
        memcpy(vaddr, (void *)vbvaddr, SENSOR_HEIGHT * SENSOR_WIDTH * 3);  // You can delete this later, no copying.
        kd_mpi_sys_munmap(vbvaddr, size);
    }

    det_results.clear();

    // Copy the vaddr data to human face detection aid2d input, pre-processing results will be placed in the ai2d output after pre-processing; the ai2d output, which is actually kmodel-testing of human face
    face_det.pre_process();
    face_det.inference();
    face_det.post_process({SENSOR_WIDTH, SENSOR_HEIGHT}, det_results);

    cv::Mat osd_frame(osd_height, osd_width, CV_8UC4, cv::Scalar(0, 0, 0, 0));
    for (int i = 0; i < det_results.size(); ++i)
    {
        //***for face recg***
        // Copy the vaddr data to the face recognition ai2d input, preprocess it, and put the preprocessed data to the ai2d output; ai2d output is actually the face recognition kmodel input
        face_recg.pre_process(det_results[i].sparse_kps.points);
        face_recg.inference();

        FaceRecognitionInfo recg_result;
        face_recg.database_search(recg_result); 
        face_recg.draw_result(osd_frame,det_results[i].bbox,recg_result,false);
    }

    {
        ScopedTiming st("osd copy", atoi(argv[8]));
        memcpy(pic_vaddr, osd_frame.data, osd_width * osd_height * 4);
        // Displays the channel insertion frame
        kd_mpi_vo_chn_insert_frame(osd_id + 3, &vf_info); // K_VO_OSD0
        ret = kd_mpi_vicap_dump_release(vicap_dev, VICAP_CHN_ID_1, &dump_info);
        if (ret)
        {
            printf("sample_vicap...kd_mpi_vicap_dump_release failed.\n");
        }
    }
}
......
```



###### 3.kmodel run

```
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
//face_recognition.cc
void FaceRecognition::inference()
{
    this->run();
    this->get_output();
}
//main.cc, verify whether kmodel's inference is correct: we have verified it using simulator and main_nncase
......
FaceRecognition face_recg;
face_recg.inference();
......
```



###### 4. Post-processing {#4后处理-1}

After obtaining the kmodel face recognition inference result embedding, the current embedding needs to be compared with the embedding in the database, and if the comparison results are greater than a certain threshold, the recognition is successful, indicating that the face has been registered; otherwise, the recognition fails.

```
//face_recognition.cc
void FaceRecognition::l2_normalize(float *src, float *dst, int len)
{
    float sum = 0;
    for (int i = 0; i < len; ++i)
    {
        sum += src[i] * src[i];
    }
    sum = sqrtf(sum);
    for (int i = 0; i < len; ++i)
    {
        dst[i] = src[i] / sum;
    }
}

float FaceRecognition::cal_cosine_distance(float *feature_0, float *feature_1, int feature_len)
{
    float cosine_distance = 0;
    // calculate the sum square
    for (int i = 0; i < feature_len; ++i)
    {
        float p0 = *(feature_0 + i);
        float p1 = *(feature_1 + i);
        cosine_distance += p0 * p1;
    }
    // cosine distance
    return (0.5 + 0.5 * cosine_distance) * 100;
}

void FaceRecognition::database_search(FaceRecognitionInfo &result)
{
    int i;
    int v_id = -1;
    float v_score;
    float v_score_max = 0.0;
    float basef[feature_num_], testf[feature_num_];

    // current frame
    l2_normalize(p_outputs_[0], testf, feature_num_);

    for (i = 0; i < valid_register_face_; i++)
    {
        l2_normalize(feature_database_ + i * feature_num_, basef, feature_num_);
        v_score = cal_cosine_distance(testf, basef, feature_num_);
        if (v_score > v_score_max)
        {
            v_score_max = v_score;
            v_id = i;
        }
    }
    if (v_id == -1)
    {
        result.id = v_id;
        result.name = "unknown";
        result.score = 0;
    }
    else
    {
        result.id = v_id;
        result.name = names_[v_id];
        result.score = v_score_max;
    }
}
```



###### 5. Displaying results {#5显示结果-1}

**Examples of displaying results**：[test_vi_vo demo](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/tree/main/kmodel_related/kmodel_inference/test_demo/test_vi_vo)

###### 6. Compilation, implementation {#6编译执行-1}

Clone code to a started docker container `src/reference/` Contents, implementation `build_app.sh`- I'm gonna be there. `k230_bin` Copy the directory to the k230 little core.

```
docker exec -it v1.3_0219_lj /bin/bash
cd src/reference
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis.git
cd K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
./build_app.sh debug         #build_app.sh
```



set `k230_bin` Copy the directory to the k230 development board /sharefs/.

- (1) Pre-treatment is correct

Set debug_mode to 2 to save the preprocessed image.

```
# The little core shared/sharefs/
# On the little core
cd /sharefs/
#Example: When executing, replace the source directory with your own directory
scp liujie@10.10.1.22:/xxx/k230_bin /sharefs/ 

#On big core (press q+Enter to exit the bootloader)
cd /sharefs/k230_bin/face_recognize
./face_recognition.elf face_detect_640.kmodel 0.6 0.2 face_recognize.kmodel 100 75 None 2 db
#On the little core
cd  /sharefs/k230_bin/face_recognize
scp FaceRecognition_input_affine.png username@ip:dir
```



To be generated `FaceDetection_input_padding.png` If there is a problem, it is necessary to see the sensor original diagram is not a problem, the pre-processing parameters set correctly.

![FaceRecognition_input_affine.png](../../../../../../docs/CanaanK230/part4/${images}/FaceRecognition_input_affine.png)

- (2) The post-processing is correct

Face recognition post-processing is simple, and we compare the similarity of the current face and the database faces, where we do not verify separately.

- (3) Implementation

Running on big core `face_recognize_isp.sh` You can then perform a inference process based on the video stream.

```
# The little core shared/sharefs/
#Big core on
cd /sharefs/k230_bin/face_recognize
./face_recognize_isp.sh
#Pressing the 'i' key starts the registration of the current frame's largest face, and enters the registered face name: eg:aaa
#The next frame starts with the recognition of registered faces
#Esc to induce the current program
```



## 6.4 Common debugging techniques {#64-常用调试技巧}

### 6.4.1 Trick One: Target = ‘cpu’ {#641-技巧一target--cpu}

when `target = 'k230'` When we're in kmodel, we'll verify that the kmodel inference is wrong.

```
compile_options.target = 'k230'
...
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
compiler.use_ptq(ptq_options)
```



Modifying the target setting, `target = 'cpu'` If the cpu_xxx.kmodel inference is correct, and k230_xxx.kmodel inference is wrong, it means that the analysis of kmodel is not a problem, related to quantification, you can check the number of correction sets (less?), correction set content (`generate_data` whether the format is consistent with the actual kmodel input, modify the quantitative method, and modify the quantitative type.

### 6.4.2 Technique II: Quantifying int16 {#642-技巧二int16量化}

when `target = 'k230'`, Generate kmodel,use K230Runtime In the inference, it was found to be effective, but the precision still needs to be improved. What should we do?

When the correction set probability is effective but accuracy needs to be improved, it indicates that there is no problem and can be optimized by modifying the quantifying method and the quantifying type.

```
# int16 quantification (quantification parameter configuration)
import nncase
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100                #Quantified quantity is usually 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
# Four options can be selected according to the needs, not supported w_quant_type, quant_type [at the same time] int16 quantification
# option 1: use 'Noclip' for int16 quantification, weight: float32->int16
ptq_options.calibrate_method = 'NoClip'      #量化方法，及变换方法，比较典型的是最大最小值量化
ptq_options.w_quant_type = 'int16'           #指定权重（Weights）量化类型，'int16'或'uint8'
 
# option 2: use 'Noclip' for int16 quantification, data: float32->int16
ptq_options.calibrate_method = 'NoClip'
ptq_options.quant_type = 'int16'               #指定数据（data）量化类型，'int16'或'uint8'
 
# option 3: use the int16 quantization of 'Kld', weight: float32->int16
ptq_options.w_quant_type = 'int16'
 
# option 4: use the int16 quantization of 'Kld', data: float32->int16
ptq_options.quant_type = 'int16'
compiler.use_ptq(ptq_options)
```



**Quantification example of option 1 for face detection**：[mobile_retinaface_data_100_640_uint16_option_1.py](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/blob/main/kmodel_related/kmodel_export/face_detection/mobile_retinaface_data_100_640_uint16_option_1.py)

**Quantified example of face detection option 2**：[mobile_retinaface_data_100_640_uint16_option_2.py](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/blob/main/kmodel_related/kmodel_export/face_detection/mobile_retinaface_data_100_640_uint16_option_2.py)

**Quantification example of Face Detection option 3**：[mobile_retinaface_data_100_640_uint16_option_3.py](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/blob/main/kmodel_related/kmodel_export/face_detection/mobile_retinaface_data_100_640_uint16_option_3.py)

**Quantified example of Face Detection option 4**：[mobile_retinaface_data_100_640_uint16_option_4.py](https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis/blob/main/kmodel_related/kmodel_export/face_detection/mobile_retinaface_data_100_640_uint16_option_4.py)

```
#Generating environment: the compilation environment built in 6.2.2
git clone https://github.com/JayL323/K230_AI_Demo_Development_Process_Analysis.git
cd K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_export
./build_model_int16.sh
```



```
-rw-r--r--  1 root root 1.2M Mar  1 11:48 face_detect_int16_opt1.kmodel
-rw-r--r--  1 root root 960K Mar  1 11:50 face_detect_int16_opt2.kmodel
-rw-r--r--  1 root root 1.7M Mar  1 11:52 face_detect_int16_opt3.kmodel
-rw-r--r--  1 root root 960K Mar  1 11:54 face_detect_int16_opt4.kmodel
```



`./build_model_int16.sh` After that, four models are generated; at the same time as kmodel is generated, the validation is performed using the Simulator, outputting the similarity of the verification, and selecting the model according to the similarity of the high or low.

### 6.4.3 Tip Three: Generating input.bin {#643-技巧三inputbin生成}

When generating kmodel, the preprocessing parameter is set to True, and it can simply be assumed that:

kmodel ≈ configured kmodel preprocessing + onnx;

For the same image, kmodel input preprocessing needs ≈ onnx input preprocessing needs - configured kmodel preprocessing ; i.e. kmodel_input.bin ≈ onnx_input.bin - configured kmodel preprocessing.