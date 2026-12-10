---
sidebar_position: 4
title: "Deploy a face recognition model"
description: "K230 AI - Face Recognition Model Deployment Practice"
toc_max_heading_level: 3
---

# Deploy a face recognition model

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Face recognition is a widely used face task that compares the current face with a known face identity database to determine whether the current face is recognized.

Face recognition generally involves two steps: face registration and face recognition, with face registration used to build a face database and face recognition used to identify faces in the database.

**Face Registration** Image acquisition-&#62;Face positioning-&#62;Face alignment-&#62;Feature extraction-&#62;Database saving

**Face recognition** Image acquisition-&#62;Face positioning-&#62;Face alignment-&#62;Feature extraction-&#62;Feature comparison-&#62;Gives identification results **Face Alignment** For an image, the face detection model outputs the face target frame coordinates and five face key points. Before facial recognition, the detected face frame must be aligned; that is, the face must be rotated in the 2D plane to reduce the differences caused by the rotation of the face, in order to facilitate subsequent more accurate facial recognition.

![K230 Embedded AI Full Stack Development Guide - 220](../../../../../../docs/K230FullStackManual/images/image-220.png)

## PyTorch to ONNX conversion {#pytorch到onnx转换}

1.  **Model conversion process analysis**

When choosing a face recognition model, lightweight models should be chosen, and backbone parameters are generally smaller than resnet50. Therefore, we chose MobileFaceNet based on MobileNet and higher accuracy as our face recognition model.

1.  Load pth or ckpt model to cpu
2.  Build random model input
3.  Export onnx model

&#42;&#42;Note: &#42;&#42;pth and onnx support dynamic input, but K230 model does not support dynamic input, so when exporting onnx, onnx input shape is fixed.

```text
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

![K230 Embedded AI Full Stack Development Guide - 221](../../../../../../docs/K230FullStackManual/images/image-221.png)

1.  Copy the converter to the facial recognition source directory

```text
cp ../K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_export/face_recognition_convert_to_onnx.py .
```

![K230 Embedded AI Full Stack Development Guide - 222](../../../../../../docs/K230FullStackManual/images/image-222.png)

Implementation of conversion procedures

```text
python face_recognition_convert_to_onnx.py
```

![K230 Embedded AI Full Stack Development Guide - 223](../../../../../../docs/K230FullStackManual/images/image-223.png)

1.  View the generated model file

```text
ls model/best/
```

![K230 Embedded AI Full Stack Development Guide - 224](../../../../../../docs/K230FullStackManual/images/image-224.png)

MobileFaceNet.onnx is the ONNX model file converted from 068.ckpt.

## Using ONNXRuntime to Inference {#使用onnxruntime进行推理}

1.  **Face Alignment**

Commonly used face recognition training sets are MS1MV2, MS1MV3, Glint360K, and the production of these data sets generally requires pre-processing of complete face images, i.e. first performing face detection, then aligning faces for each face, and then saving the aligned face image.

&#42;&#42;Face alignment:&#42;&#42; For an image, the face detection model outputs the face target frame coordinates and five face key points, and before facial recognition is performed, the detected face needs to be aligned; that is, the face is rotated in the 2D plane to reduce the differences caused by the rotation of the face, for subsequent more accurate facial recognition.

x.png: original image, x&#92;_affine.png: aligned face

![K230 Embedded AI Full Stack Development Guide - 225](../../../../../../docs/K230FullStackManual/images/image-225.png)

```text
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

1.  **Image preprocessing**

Preprocessing build (common methods: padding&#92;_resize, crop&#92;_resize, resize, affine, normalization): refer to train.py, test.py, predict.py, and the available onx inferrence scripts.

**Building facial recognition preprocessing code:**

![K230 Embedded AI Full Stack Development Guide - 226](../../../../../../docs/K230FullStackManual/images/image-226.png)

```text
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

![K230 Embedded AI Full Stack Development Guide - 227](../../../../../../docs/K230FullStackManual/images/image-227.png)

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
#mobile_face_net.py
def farward(self, input_data):
embedding = self.model.forward(input_data)
return embedding[0]
```

1.  Post-processing

After the model extracts the features, it is placed in the database for use in the subsequent face comparison. To simplify the code, we have for the time being left out the database preparation process and put it into the face comparison process.

**Face comparison results**

Read multiple faces, extract features for each face, and save the features after normalization to the list. Finally compare the first face in the current list with the similarity of the list.

```text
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

“img\_lists”：

![K230 Embedded AI Full Stack Development Guide - 228](../../../../../../docs/K230FullStackManual/images/image-228.png)

If the threshold value is set to 0.75, it means that 0 and 1 are the same face, and 0 and 2 are different faces.

1.  **Implementation steps**
2.  Create a new terminal in Ubuntu and activate the conda face-related environment. If it is already activated, skip this step

```text
conda activate py39_mobilenet
```

1.  Go to the ONNX Model Inference Source Code Directory

```text
cd k230_sdk/src/reference/K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_inference/face_recognition
```

Effectiveness of implementation:

![K230 Embedded AI Full Stack Development Guide - 229](../../../../../../docs/K230FullStackManual/images/image-229.png)

1.  Copy the face detection ONNX model to the inference source directory

```text
cp ../../../../Pytorch_Retinaface/FaceDetector.onnx onnx/
```

![K230 Embedded AI Full Stack Development Guide - 230](../../../../../../docs/K230FullStackManual/images/image-230.png)

1.  Copy the face recognition ONNX model to the inference source directory

```text
cp ../../../../MobileFaceNet_Pytorch/model/best/MobileFaceNet.onnx  onnx/
```

![K230 Embedded AI Full Stack Development Guide - 231](../../../../../../docs/K230FullStackManual/images/image-231.png)

1.  Execute facial recognition inference procedures

```text
python main_face_recognition.py
```

![K230 Embedded AI Full Stack Development Guide - 232](../../../../../../docs/K230FullStackManual/images/image-232.png)

After running, you will get the faces and faces in the bin directory, 1.png.2.png/3.pngThe faces in the image are compared and the similarity to 2.png is the highest.

## ONNX to kmodel conversion {#onnx到kmodel转换}

![K230 Embedded AI Full Stack Development Guide - 233](../../../../../../docs/K230FullStackManual/images/image-233.png)

1.  **Configuring kmodel generation parameters**

**CompileOptions**

```text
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

**ImportOptions**

Class ImportOptions, which configures the nncase import options, is rarely set separately, using default parameters.

```text
# 2. Set import parameters, import_options (default is generally sufficient)
import_options = nncase.ImportOptions()	
model_file = onnx_simplify(args.model, dump_dir)
model_content = read_model_file(model_file)
compiler.import_onnx(model_content, import_options)
```

**Quantization parameters after training: PTQTensorOptions**

Post Training Quantization (PTQ), PTQ is a method of maintaining model accuracy while reducing the computing resources required for inference by mapping model weights from float32 to uint8 or uint16; when target = "k230", PTQ is a mandatory parameter, defaulting to uint8 quantification.

Using uint8 quantification can meet the facial recognition accuracy requirements, so use the default uint8 quantification; correction sets are 100; assuming that 100 correction sets take a long time to generate a kmodel, the correction sets can be reduced appropriately.

```text
# 3. Set quantification parameters, ptq_options
ptq_options = nncase.PTQTensorOptions()
ptq_options.samples_count = 100
ptq_options.set_tensor_data(generate_data(input_shape, ptq_options.samples_count, args.dataset))
compiler.use_ptq(ptq_options)
```

1.  **Preparing the correction set**

The quantification factor can be calculated using a small set of corrections, which allows for a rapid quantification of the model. The use of the quantification model for predictions reduces the amount of computations, memory and model size.

**Correctional collection** The 100 images of the validation set are generally sufficient. [Face recognition model](https://github.com/Xiaoccer/MobileFaceNet_Pytorch) The validation set of the index is &#96;LFW&#96;, so 100 images of &#96;LFW&#96; are chosen as the correction set.

**Note:**

1.  If kmodel takes too long to generate or if there are few validation sets, try with less than 100 data.
2.  The "generate&#92;_data" function, which generates data in a format that needs to be roughly consistent with the data format fed to kmodel during the actual inference, otherwise it will cause problems generating kmodel.

```text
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

1.  **Implementation steps**
2.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 234](../../../../../../docs/K230FullStackManual/images/image-234.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 235](../../../../../../docs/K230FullStackManual/images/image-235.png)

1.  Enter the source directory of the kmodel converter

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_export/face_recognition
```

1.  Copy the ONNX model file to the ONNX directory

```text
cp ../../../onnx_related/onnx_inference/face_recognition/onnx/MobileFaceNet.onnx onnx/
```

![K230 Embedded AI Full Stack Development Guide - 236](../../../../../../docs/K230FullStackManual/images/image-236.png)

1.  Install nncase related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

1.  Implement model conversion procedures

```text
python mobile_face.py --target k230 --model onnx/MobileFaceNet.onnx --dataset lfw
```

The correction image set is specified in the lfw file.

![K230 Embedded AI Full Stack Development Guide - 237](../../../../../../docs/K230FullStackManual/images/image-237.png)

Wait for the model to be converted, and after that a k230&#92;_mobile&#92;_face.kmodel file is generated in the onnx directory. The model file format is as follows:

```text
-rw-r--r--+ 1 root root 1319744 Feb 29 14:56 face_recognize.kmodel
```

## Verification with K230Runtime {#使用k230runtime进行验证}

1.  **Simulator validation kmodel**

After generating the kmodel for face recognition, to verify the accuracy of the kmodel, the output of the kmodel and the output of the onnx must be compared using the Simulator, which calls the **Emulator APIs (Python)**。

**1.1 Generating input.bin**

Before using the simulator to validate kmodel, you need to prepare the input file. Since kmodel includes some preprocessing, for the same image you need to generate different onx&#92;_input.bin and kmodel&#92;_input.bin with different preprocessing.

![K230 Embedded AI Full Stack Development Guide - 238](../../../../../../docs/K230FullStackManual/images/image-238.png)

&#42;&#42;Note:&#42;&#42; The generated kmodel contains some preprocessing, generates the preprocessing needed by kmodel&#92;_input.bin ≈ generates the preprocessing needed by onx&#92;_input.bin - preprocessing contained in kmodel (transpose, dequantize, normalization preprocessing in face recognition kmodel)

1.  Dimension extensions can be omitted (bin files can be reshape when read, and omitted when generated)
2.  The transpose is also placed in kmodel, why do we still need to transpose to generate kmodel&#92;_input.bin? Since kmodel is generated, if the preprocessing switch is turned on, the relevant parameters for transpose must be set, and the actual input of kmodel for face recognition is &#92;&#96;NCHW&#92;&#96;, input&#92;_layout is set to &#92;&#96;NCHW&#92;&#96;, both are consistent, so transpose is NCHW2NCHW, there is no actual conversion.

Specific code position:

```text
k230_sdk/src/reference/K230_AI_Demo_Development_Process_Analysis/onnx_related/onnx_inference/face_recognition/main_face_recognition.py
```

![K230 Embedded AI Full Stack Development Guide - 239](../../../../../../docs/K230FullStackManual/images/image-239.png)

```text
-rw-r--r-- 1 root root 147K Feb 26 16:37 face_recg_0_112x112_float32.bin
-rw-r--r-- 1 root root  37K Feb 26 16:37 face_recg_0_112x112_uint8.bin
```

**1.2 Simulator validation**

Simulator process: (the same as face detection process, only change input&#92;_shape, input&#92;_bin&#92;_file)

1.  For the same image, generate different onnx&#92;_input.bin and kmodel&#92;_input.bin using different preprocessing;
2.  Feed onnx&#92;_input.bin to onnx, and onnx infers cpu&#92;_results;
3.  Will kmodel &#92; _input.bin Here. kmodel After Simulator's inference, nncase &#92; _results ；
4.  Calculates the cosine similarity of cpu&#92;_results and nncase &#92;_results, judging by the size of the similarity whether the simulation inference of kmodel is consistent with that of onnx.

```text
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

The above script can satisfy most of the comparison validation for onx and its kmodel, usually without much modification. Just change input&#92;_shape to the actual input size of the model.

1.  **Simulator validation kmodel execution steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 240](../../../../../../docs/K230FullStackManual/images/image-240.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 241](../../../../../../docs/K230FullStackManual/images/image-241.png)

1.  Enter the source directory of the kmodel validator

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_export/face_recognition
```

1.  Install nncase related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

1.  Add environment variables

```text
export NNCASE_PLUGIN_PATH=$NNCASE_PLUGIN_PATH:/usr/local/lib/python3.8/dist-packages/
export PATH=$PATH:/usr/local/lib/python3.8/dist-packages/
source /etc/profile
```

1.  Copy the bin file generated by the onx inference to the bin directory

```text
cp ../../../onnx_related/onnx_inference/face_recognition^Cin/* bin/
```

1.  Implementation of the certification procedure

```text
python mobile_face_onnx_simu.py --target k230 --model onnx/MobileFaceNet.onnx --model_input bin/face_recg_0_112x112_float32.bin --kmodel onnx/k230_mobile_face.kmodel --kmodel_input bin/face_recg_0_112x112_uint8.bin
```

![K230 Embedded AI Full Stack Development Guide - 242](../../../../../../docs/K230FullStackManual/images/image-242.png)

In general, the higher the similarity of the onnx and Simulator cosine, the better, usually above 0.99 is satisfied; if it is less than 0.99, but above 0.96, it can be verified by further onboard inference whether the generated kmodel meets the actual effect requirements.

1.  **Use K230 to validate kmodel**

Simulator's inference kmodel and the board's inference kmodel are generally consistent, but it is not excluded that there is a certain difference between Simulator and the actual board in individual cases. To verify the consistency of the two, it is necessary to use the Main&#92;_nncase tool to verify whether Simulator's inference kmodel is consistent with the board's actual inference kmodel results; the use of this tool requires nncase calls **KPU Runtime APIs (C++)**。

**Main&#92;_nncase Authentication Process:**

1.  Loading kmodel
2.  Set kmodel input: Read kmodel&#92;_input.bin file
3.  Set the kmodel output
4.  Inference kmodel
5.  Get kmodel output
6.  Comparison of Simulator Inference kmodel and Onboard Inference kmodel results similarity

```text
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

1.  **Execution steps for validating Kmodel with K230**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

![K230 Embedded AI Full Stack Development Guide - 243](../../../../../../docs/K230FullStackManual/images/image-243.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 244](../../../../../../docs/K230FullStackManual/images/image-244.png)

1.  Enter the source directory of the kmodel validator

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
```

1.  Install nncase related library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

1.  Compile K230 validation executables

```text
./build_app.sh debug
```

Note: This script automatically compiles the program under the main&#92;_nncase directory.

1.  Exit the docker environment

```text
exit
```

![K230 Embedded AI Full Stack Development Guide - 245](../../../../../../docs/K230FullStackManual/images/image-245.png)

1.  Refer to the File Transfer section, connect to the PC using two Type-C cables, and wait for the development board to boot and connect the ADB device to the Ubuntu virtual machine.
2.  Access to the executable directory

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/k230_bin/
```

![K230 Embedded AI Full Stack Development Guide - 246](../../../../../../docs/K230FullStackManual/images/image-246.png)

Using adb to transfer executables to the development board

```text
adb push debug/ /sharefs
```

![K230 Embedded AI Full Stack Development Guide - 247](../../../../../../docs/K230FullStackManual/images/image-247.png)

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Running programs that enter the directory of executable files in the shared folder

```text
cd /sharefs/debug/
```

![K230 Embedded AI Full Stack Development Guide - 248](../../../../../../docs/K230FullStackManual/images/image-248.png)

```text
./main_nncase.elf face_recognize.kmodel face_recg_0_112x112_uint8.bin face_recg_0_k230_simu.bin
```

Of course, you can also perform a model validation of scripts with a face&#92;_recognize &#92;_main &#92;_nncase.sh

```text
face_recognize_main_nncase.sh
```

![K230 Embedded AI Full Stack Development Guide - 249](../../../../../../docs/K230FullStackManual/images/image-249.png)

The results of implementation show that:

1.  Face recognition kmodel memory: about 2M
2.  Face recognition kmodel inference speed: 1.21ms
3.  Face recognition\*\*Simulator and onboard inference similarity: output is completely consistent (byte level consistency)

## Using K230Runtime to inference {#使用k230runtime进行推理}

**The process:**

![K230 Embedded AI Full Stack Development Guide - 250](../../../../../../docs/K230FullStackManual/images/image-250.png)

**Identification process:**

![K230 Embedded AI Full Stack Development Guide - 251](../../../../../../docs/K230FullStackManual/images/image-251.png)

Code location: K230&#92;_AI&#92;_Demo&#92;_Development&#92;_Process&#92;_Analysis&#92;&#92;kmodel&#92;_related&#92;&#92;kmodel&#92;_inference&#92;&#92;face&#92;_recognition

```text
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

Using K230Runtime inference kmodel requires detailed knowledge of the K230Runtime description document, and in order to simplify the inference process, the interface of K230Runtime is sealed, with &#92;ai&#92;_base.cc, scoped&#92;_timing.hpp, utils.cc, iv&#92;_vo.h&#92;&#96;is a properly sealed method without needing modification; &#92;face&#92;_detection.cc&#92;&#96;has been achieved in human face testing demo and can only be copied directly; &#92;face&#92;_recognition.cc&#92; &#96;required to copy only one copy of &#92;&#96;face&#92;_detection.cc ' , with modifications to the architectural function, pre-treatment (pre&#92;_process), and reprocessing (post&#92;_process).

1.  **Read a picture or video frame**
2.  **Reading the image**

```text
cv::Mat ori_img = cv::imread(xxx);
```

1.  Read video frames

Example of reading video frame:

K230\_AI\_Demo\_Development\_Process\_Analysis\\kmodel\_related\\kmodel\_inference\\test\_demo\\test\_vi\_vo

1.  **Image preprocessing**

**Background knowledge** The &#92;'ai2d&#92;_builder&#92;_' function can be called repeatedly without changing the parameters; to change the parameters, a new &#92;'ai2d&#92;_builder&#92;_' must be created.

**Face Recognition Image Preprocessing** The AI2D parameters are changed every time, so it is necessary to call Utils::affine again to create a new &#92;&#96;ai2d&#92;_builder&#92;_&#92;&#96; for preprocessing.

**Face Recognition Video Stream Preprocessing**: Similarly, because of the different positions of the human faces of different frames, it is also necessary to re-align Utils::affine to create a new &#60;unk&#62; ai2d &#92; _builder &#60;unk&#62; Come to pre-process.

```text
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
sparse_point（人脸五官点）的获取方式：先进行人脸检测，人脸检测结果中包含sparse_point。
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

1.  **kmodel model inference**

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

1.  **Post-processing**

After obtaining the kmodel face recognition inference result embedding, the current embedding needs to be compared with the embedding in the database, and if the comparison results are greater than a certain threshold, the recognition is successful, indicating that the face has been registered; otherwise, the recognition fails.

```text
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

1.  **Displaying results**

Sample procedure for displaying results:

```text
K230_AI_Demo_Development_Process_Analysis\kmodel_related\kmodel_inference\test_demo\test_vi_vo
```

1.  **Implementation steps**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 252](../../../../../../docs/K230FullStackManual/images/image-252.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 253](../../../../../../docs/K230FullStackManual/images/image-253.png)

1.  Enter the source code directory of kmodel

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
```

![K230 Embedded AI Full Stack Development Guide - 254](../../../../../../docs/K230FullStackManual/images/image-254.png)

1.  Execute compile script

```text
./build_app.sh
```

After compilation, the program can be run in the k230 &#92;_bin/faceThe executable and the accompanying test files are in the &#92;_detect directory.

1.  Exit the docker environment

```text
exit
```

![K230 Embedded AI Full Stack Development Guide - 255](../../../../../../docs/K230FullStackManual/images/image-255.png)

1.  Go to the executable directory and use adb to transfer the compiled programs, models, test images to the development board

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/k230_bin/
sudo adb push face_recognize/ /sharefs
```

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Access the directory of executable documents:

```text
cd /sharefs/face_recognize/
```

1.  Enforcement procedures

Run the following command on the rt-smart big core serial terminal:

```text
./face_recognition.elf face_detect_640.kmodel 0.6 0.2 face_recognize.kmodel 100 75 None 2 db
```

After the procedure is completed, when the camera detects a face, press the i button to enter the registration section:

![K230 Embedded AI Full Stack Development Guide - 256](../../../../../../docs/K230FullStackManual/images/image-256.png)

The user can enter any name of the face of the person with whom he is talking, so if I enter A here, the next frame will start recognizing the face of the person with whom he is talking and display the registered name A on the display screen, thus achieving the effect of facial recognition.

1) Detection of pre-treatment correctness

Because debug&#92;_mode is set to 2 when the program is executed, the preprocessed image can be saved.

Create a new terminal on Ubuntu, use ADB to preprocess images before pulling them

```text
adb pull /sharefs/face_recognize/FaceDetection_input_padding.png
```

The image is processed before the program registers the face. If there is a problem, it is necessary to check whether the sensor original image is incorrect and whether the preprocessing parameters are set correctly.

Of course you can use ADB to pull face alignment images

```text
adb pull /sharefs/face_recognize/FaceRecognition_input_affine.png
```

This image is the face image processed when registering a face.

![K230 Embedded AI Full Stack Development Guide - 257](../../../../../../docs/K230FullStackManual/images/image-257.png)

2) Whether the post-processing is correct

Face recognition post-processing is simple, and we compare the similarity of the current face and the database faces, where we do not verify separately.

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
