---
sidebar_position: 3
---
# 3. Deploy a model on the K510

### 10.1 DongshanPI-vision development board operation {#101-dongshanpi-vision开发板操作}

After the conversion is completed, copy the generated yolov5s-sim.kmodel file to the developer execution.

Copy the file to the folder `/app/ai/kmodel/kmodel_release/object_detect/yolov5s_320/` Stored under the catalog as shown below:

```
cp yolov5s-sim.kmodel /app/ai/kmodel/kmodel_release/object_detect/yolov5s_320/
```

![image-20231012151351152](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151351152.png)

③in/app/ai/shell Modify the object_detect.sh script file in the directory:

```
 vi object_detect.sh
```

Modifying the executable content of the script file:

```
cd ../exe && ./object_detect ../kmodel/kmodel_release/object_detect/yolov5s_320/yolov5s-sim.kmodel 320 240 320 0.5 0.45 ./video_object_detect_320.conf 1 0 None
```

![image-20231012151407329](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151407329.png)

Execute the object_detect.sh script after the modification is completed.

```
./object_detect.sh
```



### 10.2 Script Files {#102-脚本文件讲解}

① When running AI display tasks need to prioritize to ensure the screen display normal, that is, adjust the display related QoS to high priority.

```
devmem 0x970E00fc 32 0x0fffff00
devmem 0x970E0100 32 0x000000ff
devmem 0x970E00f4 32 0x00550000
```

The above is a direct read-write of the register values through devmem.

![image-20231016182416187](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016182416187.png)

2. Enter the executable path.

```
cd ../exe
```

③ execute target detection application and pass the corresponding parameters.

```
./object_detect ../kmodel/kmodel_release/object_detect/yolov5s_320/yolov5s_320_sigmoid_bf16_with_preprocess_output_nhwc.kmodel 320 240 320 0.5 0.45 ./video_object_detect_320.conf 1 0 None
```

| AI application parameters:                                             |
| ------------------------------------------------------------ |
| Parameter 1: Model path (kmodel)                                    |
| Parameter 2: Model size (320)                                       |
| Parameter 3: Video width (240)                                       |
| Parameter 4: Video height (320)                                       |
| Parameter 5: The detection object threshold (0.5) is used to distinguish between objects and non-objects and to detect whether a target is contained in the box. |
| Parameter 6: Non-maximum suppression (0.45) is used to find the best prediction frame.            |
| Parameter 7: Camera description file (video_object_detect_320.conf)      |
| Parameter 8: Image input format (1) where 1 is RGB and 0 is BGR              |
| Parameter 9: Whether time counting is enabled (0)                                 |
| Parameter 10: Path to intermediate image folder (None)                           |