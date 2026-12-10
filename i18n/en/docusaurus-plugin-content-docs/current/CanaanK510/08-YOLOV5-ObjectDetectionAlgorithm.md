---
sidebar_position: 1
---
# 1. YOLOv5 object detection

The YOLOV5 object detection algorithm is the fifth iteration of the YOLO algorithm, which is known as You Only Look Once, and YOLO proposed object detection as a return problem solution in 2015. [https://arxiv.org/pdf/1506.02640.](https://arxiv.org/pdf/1506.02640.pdf)[pdf](https://arxiv.org/pdf/1506.02640.pdf)。

The introduction to this paper is a brief introduction to the YOLO idea: The YOLO algorithm is derived mainly from everyday behaviour in human life. **When a person looks at an image, he knows what is in the image.** Human vision is so developed and fast and accurate that it is very compatible with the various scenarios that we encounter in our practical applications.

For example, in autonomous driving, we rarely think consciously – that is, we make thoughtful decisions – while the vehicle is driving, but rather we react consciously when it should. Such fast and accurate object-detection algorithms would satisfy computers and embedded devices driving cars without dedicated sensors, and would allow assistive devices to communicate real-time scene information to humans, hopefully leading to the design of general-purpose, responsive robotic systems.

![image-20231012145950075](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145950075.png)

Ultralytics released [YOLOv5](https://github.com/ultralytics/yolov5) in 2020. It is a single-stage detector in the YOLO family. Compared with YOLOv4, the changes described here target speed and accuracy. Its PyTorch implementation makes the model easy to use and extend.

![image-20231012145959744](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145959744.png)

### 8.1 Deploying yolov5 source code {#81-部署yolov5源码}

Source Code: Git clone https://github.com/ultralytics/yolov5

Here is a recommended direct download source package: https://github.com/ultralytics/yolov5/archive/refs/tags/v6.0.tar.gz

After downloading, unzip the source package yolov5-6.0.tar.gz in Ubuntu: `tar –xzvf yolov5-6.0.tar.gz`

After unzipping, the following directory is obtained:

![image-20231012150038899](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150038899.png)

Download the model file: https://github.com/ultralytics/yolov5/releases/download/v6.0/yolov5s.pt

4. Install the package in the yolov5-6.0 directory

![image-20231012150057889](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150057889.png)



Testing YOLOV5-6.0:

```shell
python detect.py
```

![image-20231012150131428](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150131428.png)

### 8.2 Modifying the model file and exporting the model {#82-修改模型文件并导出模型}

We will then modify the model file, export the model for end-side deployment of the K510, and move it to the model directory. `yolo.py`

![image-20231012150217301](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150217301.png)



![image-20231101150423012](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231101150423012.png)

After completing the modifications, export the yolov5s.pt model file to ONNX format and enter:

```shell
python export.py --weights yolov5s.pt --include onnx --dynamic
```

Export the official yolov5s python model as an onx model file with dynamic input.

![image-20231012150326647](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150326647.png)



Since we exported the model file as dynamic input before, we need to fix the input size, so we need to simplify the model:

```shell
python -m onnxsim yolov5s.onnx yolov5s-sim.onnx --input-shape 1,3,320,320
```

![image-20231012150426374](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150426374.png)

The simplified yolov5s-sim.onnx model file can be viewed in the yolov5-6.0 directory.

![image-20231012150438152](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150438152.png)

**Pytorch Model and ONNX Model**

Model.pt model file is **pytorch** A format used in the framework to save and load weights and network structures.

![image-20231012150543515](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150543515.png)

**ONNX** Open Neural Network Exchange is a networking platform for machine learning. **Open file formats**. It allows different artificial intelligence frames (e.g., Pytoch, MXNet) to store model data in the same format and interact. ONNX norms and codes are mainly used for [Microsoft](https://zh.wikipedia.org/wiki/微软)，[Amazon](https://zh.wikipedia.org/wiki/亞馬遜公司)，[Facebook](https://zh.wikipedia.org/wiki/Facebook) and [IBM](https://zh.wikipedia.org/wiki/IBM) The system is hosted on the Internet and is open source. [Github](https://zh.wikipedia.org/wiki/Github) Up.

![image-20231012150600065](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150600065.png)



**View the ONNX Model**

Upload the generated onnx model to the netron website and view the model structure: https://netron.app/

![image-20231012150642906](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012150642906.png)
