---
sidebar_position: 2
---
# 2. Convert a model with nncase

![image-20231012151211305](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151211305.png)

We have now converted the model from pytorch to onnx, and now we need to continue to convert the model to a model file in nncase.



So we need to use the Compiller section of nncase to convert the ONNX model to the kmodel file used in the DongshanPI-Vision development board (K510 chip).



We have already provided a model conversion program in Ubuntu, which is located at `/home/ubuntu/yolov5s-modelTransformation` Lower `gen_yolov5s_320_with_sigmoid_bf16_with_preprocess_output_nhwc.py`

1. Copy the ONNX file you just generated into the current directory.

![image-20231012151226736](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151226736.png)

2. Implement the process conversion model:

```shell
python gen_yolov5s_320_with_sigmoid_bf16_with_preprocess_output_nhwc.py --target k510  --dump_dir ./tmp --onnx ./yolov5s-sim.onnx --kmodel ./yolov5s-sim.kmodel
```

![image-20231012151238188](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151238188.png)

Read the nncase development manual, understand the model conversion program, gen_yolov5s_320_with_sigmoid_bf16_with_preprocess_output_nhwc.py

Compare the API provided with the actual model conversion program. Open document URL: https://canaan-docs.100ask.net/Application/AIApplicationDevelopment-Canaan/05-nncase_Developer_Guides.html

![image-20231012151254481](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151254481.png)

**Model conversion program**

![image-20231012151309507](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151309507.png)