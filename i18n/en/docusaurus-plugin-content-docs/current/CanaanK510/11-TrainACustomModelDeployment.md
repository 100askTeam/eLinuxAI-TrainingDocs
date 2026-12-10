---
sidebar_position: 4
---
# 4. Train and deploy a custom model

### 11.1 Embedded AI Model Deployment Process {#111-嵌入式ai模型部署流程}

The deployment process for the embedded AI model is shown in the following diagram:

![image-20231012151818473](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151818473.png)

### 11.2 yolov5 training custom data sets {#112-yolov5训练自定义数据集}

**1. Preparation of data sets**

You can prepare image data sets via camera equipment as shown below:

![image-20231012151902159](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151902159.png)

**2. Data pre-processing (optional)**

 **Data integration** Data integration is the process of integrating data from multiple different sources into a single unified data set through some kind of thought logic or physical logic.

**Data conversion** Data type conversion is the process of converting data from one representation form to another. This is called data type conversion/data semantic conversion, data grain conversion, etc.

**Data Cleanup** Processing is the process of processing some unusable data. Many data sets contain missing data, errors in data formatting, incorrect data or duplicate data, which need to be processed if data analysis is to be more accurate.

**Data reduction** Dimension reduction is a technique of dimension reduction, which refers to the process of reducing the number of random variables under certain limited conditions to obtain a set of "unrelated" main variables. Data reduction saves computer storage space on the one hand, and on the other hand removes noise from the data and improves the performance of machine learning algorithms. Sometimes used in neuroscience, dimension reduction is the information-richest dimension that finds the dataset's low-dimensional representation of information as much as possible while preserving the raw data.

![image-20231012151955190](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012151955190.png)

**3. Data notation**

We need to use the open source labeling software labelImg, warehouse address: https://github.com/HumanSignal/labelImg

Windows Download Address: https://github.com/tzutalin/labelImg/files/2638199/windows_v1.8.1.zip

②Ubuntu end use method:

  1.pip3 install labelImg -i https://pypi.tuna.tsinghua.edu.cn/simple/

  2.labelImg

> Note that two additional repositories will be installed:
>
> ​	sudo apt-get install libxcb-xinerama0
>
> ​	sudo apt-get install libxcb-cursor0

![image-20231012152019088](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152019088.png)

After opening the labelImg software, perform image annotation operations. As shown below:

Open the dataset folder:

![image-20231012152048093](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152048093.png)

Change the folder where labels are stored:

![image-20231012152100020](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152100020.png)

Change the label format to YOLO:

![image-20231012152225585](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152225585.png)

Draw a new box:

![image-20231012152239475](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152239475.png)

Add labels after drawing:

![image-20231012152255901](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152255901.png)

After-effect map:

![image-20231012152304116](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152304116.png)

After drawing, click Save to save the label values to the save directory we just selected.

![image-20231012152318632](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152318632.png)

Click Next to select the next image to continue marking

![image-20231012152328547](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152328547.png)

![image-20231012152342285](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152342285.png)

The completion of the annotation will result in the following label value dataset:

![image-20231012152400594](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152400594.png)

The name of the tag containing the annotation in classes.txt

![image-20231012152418935](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152418935.png)



**4. Splitting data sets**

In model training, there is a need for training sets and validation sets. It can be simply understood as the network using the training set to train, and the trained network using the validation set to validate. **Training Kit** Normally occupied **80%**，**Validation set** Occupancy **20%** So we distribute the data set we label in proportion.



Create the training folder train, which contains the images and the corresponding labels.

Create the validation folder val, which stores the images and the corresponding labels.

![image-20231012152533579](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152533579.png)

Training data set

![image-20231012152543303](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152543303.png)

Validate data sets

![image-20231012152640822](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152640822.png)

Create a new dataset folder 100ask_datasets under the yolov5 source directory to store the training dataset validation dataset.

![image-20231012152704559](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152704559.png)

**Note** The dataset folder must be placed in the yolov5-6.0 project directory with unmodified model files.



**6. Create a Dataset Profile**

New dataset profiles were created, containing training dataset paths, validation dataset paths, category numbers, label values.

![image-20231012152740199](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152740199.png)

Copy the file yolov5s.yaml to the model directory, paste it and rename it to 100ask_yolov5s.yaml

![image-20231012152757376](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152757376.png)

**7. Modifying Model Profiles**

**Note:**

Modify the number of categories in 100ask_yolov5s.yaml to the number of categories you train your model for.

![image-20231012152816187](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152816187.png)

Assume that my dataset here has only one category, and change it to 1. If yours has three or more, change it to three or more.



**8. Change the training program train.py**

Open train.py in the yolov5-6.0 project folder and modify the data profile file path as shown in the red box below:

![image-20231012152836002](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152836002.png)

Amend to read as follows: 

```python
parser.add_argument('--cfg', type=str, default='models/100ask_yolov5s.yaml', help='model.yaml path')
parser.add_argument('--data', type=str, default=ROOT / 'data/100ask-data.yaml', help='dataset.yaml path')
```



**9. Run the training program train.py**

Enter in the terminal:

```shell
python train.py  
```

After the input is complete, wait for the training to finish. The default is 300 iterations. If your computer is too low, modify the number of iterations.

![image-20231012152920257](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152920257.png)

**FAQ:**

1.RuntimeError: result type Float can't be cast to the desired output type long int

![image-20231103102409933](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231103102409933.png)

Cause: The reason is that the new version of Torch cannot perform this data type conversion automatically, while the old version can.

Solutions:

 Modificationyolov5-6.0/utils/loss.py173 lines of document, implemented under the yolov5 project directory

```shell
vi utils/loss.py +173
```

Amend the original code to read:

```python
gain = torch.ones(7, device=targets.device).long()
```

**FAQ：**

2.home/ubuntu/.local/lib/python3.8/site-packages/torch/functional.py:504: UserWarning: torch.meshgrid: in an upcoming release, it will be required to pass the indexing argument. 

![image-20231103105111883](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231103105111883.png)

Cause: The file uses the torch.meshgrid function, which requires the indexing parameter to be passed displayed for strict calls

Solutions:

 Change/home/ubuntu/.local/lib/python3.8/site-packages/torch/functional.py 504 lines of document

```
vi /home/ubuntu/.local/lib/python3.8/site-packages/torch/functional.py +504
```

Amend the original code to read:

```
 return _VF.meshgrid(tensors, **kwargs, indexing = 'ij') # type: ignore[attr-defined]
```



The time required for training depends on the iteration epoch value you set.

![image-20231012152935042](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012152935042.png)

After training, will be in yolov5-6.0 projectruns/train/exp&#42; Under the index, see corresponding training results.

![image-20231012153123740](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153123740.png)

We can see the best model files and the final trained model files in the weight directory.

![image-20231012153133233](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153133233.png)



**8. Validation of models**

Modifying the dataset profile and model file in val.py

![image-20231012153146764](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153146764.png)

The result of the revision is:

![image-20231012153209267](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153209267.png)

After completion of the modification, execute in the terminal under the yolov5-6.0 project directory:

```
python val.py
```

![image-20231012153220312](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153220312.png)

![image-20231012153227516](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153227516.png)



**9. Using new model to predict images**

In the yolov5-6.0 project directory, under data, create a new folder 100ask-images, used to store the test images, as shown in the following figure:

![image-20231012153311470](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153311470.png)

Modify the model path and test image path in the detect.py program in the yolov5-6.0 project directory

![image-20231012153320057](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153320057.png)

The result of the revision is:

![image-20231012153332849](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153332849.png)

After the modification is complete, execute in the terminal of the yolov5-6.0 project directory: python detect.py

![image-20231012153343118](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153343118.png)

Once implemented, we canruns/detect/exp&#42; See the catalog, images after testing.

![image-20231012153407354](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153407354.png)



**10. Export the model using the modified model file of the yolov5 project**

Put the best.pt we trained into the yolov5 source directory using the modified model.

![image-20231012153419199](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153419199.png)

Modify the dataset description file path and model path in export.py:

![image-20231012153549597](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153549597.png)

The result of the revision is:

![image-20231012153601242](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153601242.png)

Note: Copy the dataset description file to the data directory in the project.

Export dynamic model, input in terminal:

```
python export.py --include onnx --dynamic
```

![image-20231012153618611](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153618611.png)

Export the new model file to ONNX format:

![image-20231012153629159](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153629159.png)



Fixed model input dimensions, entered in the yolov5-6.0 project terminal:

```
python -m onnxsim best.onnx best-sim.onnx --input-shape 1,3,320,320
```

![image-20231012153659361](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153659361.png)

After the simplification is complete, we can see the generated best-sim.onnx file in the yolov5-6.0 directory.



**11. View new models**

Viewing Model Files with netron

![image-20231012153727085](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153727085.png)





**12. Converting new model to kmodel**

The model file is transferred to the yolov5s model file conversion folder, using

`gen_yolov5s_320_with_sigmoid_bf16_with_preprocess_output_nhwc.py` Model conversion procedure:

![image-20231012153750935](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153750935.png)

The yolov5s model file conversion folder, as shown below:

![image-20231012153800580](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153800580.png)

Enter in the terminal:

```shell
python gen_yolov5s_320_with_sigmoid_bf16_with_preprocess_output_nhwc.py --target k510  --dump_dir ./tmp --onnx ./best-sim.onnx --kmodel ./best-sim.kmodel
```

![image-20231012153813460](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153813460.png)

After the conversion is complete, we can see the generated model in the current model conversion directory. `best-sim.kmodel` Documents.

### 11.3 Acquiring and Compiling AI Applications {#113-获取并编译ai应用程序}

**Get AI Apps**

Enter the following command in the Ubuntu home directory:

```
git clone https://e.coding.net/weidongshan/dongsahnpi-vision/100ask_base-aiApplication-demo.git
```

You can see the name of the file in the home directory. `100ask_base-aiApplication-demo` The folder. Enter `100ask_base-aiApplication-demo` You can see the code in the folder.

```shell
ubuntu@ubuntu2004:~$ cd 100ask_base-aiApplication-demo
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo$ ls
```

![image-20231012153858369](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153858369.png)

Download the corresponding cross-compiler tool chain: https://dongshanpi.cowtransfer.com/s/55562905c0e245

Place it in the 100ask_base-aiApplication-demo directory.

![image-20231012153911138](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012153911138.png)

Cross-compilation tool chain:

```shell
 tar -xzvf riscv64-buildroot-linux-gnu_sdk-buildroot.tar.gz 
```



**Compile AI applications**

① Enter the AI application source code directory:

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo$ cd code/
```

Activate the environment variable:

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code$ source build.sh
```

After the configuration is complete, enter make in the terminal and start compiling the application.

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code$ make
```

Install the application to the tmp directory:

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code$ make install
```



### 1.1.4 Modifying the source code of the target detection application {#114-修改目标检测应用源码}

Enter the yolov5 application source folder:

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code$ cd object_detect
```

Open the folder to see the files shown below. In the highlighted area, change `object_detect.h` Documents

![image-20231012154059751](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154059751.png)

CLASS_NUM is the number of classes you use for your custom training set. It must correspond to the model description file 100ask_yolov5s.yaml that you defined.

![image-20231012154109522](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154109522.png)

The label values in your custom dataset must correspond to the class names in your custom dataset description file 100ask-data.yaml.

![image-20231012154117893](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154117893.png)

Modify the parameters used for your custom training set in the Anchor pre-checkbox. It must correspond to the model description file 100ask_yolov5s.yaml that you defined.

![image-20231012154127470](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154127470.png)

Recompile AI applications:

```shell
ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code/object_detect$ make clean

ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code/object_detect$ make

ubuntu@ubuntu2004:~/100ask_base-aiApplication-demo/code/object_detect$ make install
```

Entertmp/app/ai/exeThe compilation of the newly generated yolov5 target detection application is found in the directory `object_detect`。

![image-20231012154157970](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154157970.png)



### 11.5 Development Board Runtime Verification {#115-开发板运行验证}

Copy the generated model file `best.kmodel` and `object_detect` Executable programs run to the development board.

![image-20231012154220532](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154220532.png)

Here I use the form of TF card and can use ssh, copy the files to the development board.

The following figure shows the location of the TF card slot:

![image-20231012154246555](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154246555.png)

Before we begin, please connect the camera and screen.

See the figure below:

![image-20231012154256224](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154256224.png)



Development board operation validation:

Copy the model file to /app/ai/kmodel/kmodel_release/object_detect/yolov5s_320Under:

```shell
[root@canaan ~/sd/p1 ]$ cp best-sim.kmodel /app/ai/kmodel/kmodel_release/object_detect/yolov5s_320/
```

Copy the object_detect file to /app/ai/exe/ Folder

```shell
[root@canaan ~/sd/p1 ]$ mv object_detect object_detect_100ask
[root@canaan ~/sd/p1 ]$ ls
System Volume Information object_detect_100ask
best-sim.kmodel
[root@canaan ~/sd/p1 ]$ cp object_detect_100ask /app/ai/exe/
```

Copy the model file to `/app/ai/kmodel/kmodel_release/object_detect/yolov5s_320/`:

```shell
[root@canaan ~/sd/p1 ]$ cp best-sim.kmodel /app/ai/kmodel/kmodel_release/object_detect/yolov5s_320/
```

5. Entering/app/ai/shell/directory

```shell
[root@canaan ~/sd/p1 ]$ cd /app/ai/shell/
```

6. Modify the object_detect.sh script

```shell
[root@canaan /app/ai/shell ]$ vi object_detect.sh
```

The amendment reads as follows:

![image-20231012154520733](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012154520733.png)

Note the original enforcement procedure and add the following new enforcement procedure order:

```shell
cd ../exe && ./object_detect_100ask ../kmodel/kmodel_release/object_detect/yolov5s_320/best-sim.kmodel 320 240 320 0.5 0.45 ./video_object_detect_320.conf 1 0 None
```

Run new target detection applications and new models.

7. Execute script verification:

```shell
[root@canaan /app/ai/shell ]$ ./object_detect.sh
```

![image-20231012155036676](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155036676.png)

The validation results can be seen in the above diagram, which proves that the model file we custom-trained has been successfully deployed to the development board.