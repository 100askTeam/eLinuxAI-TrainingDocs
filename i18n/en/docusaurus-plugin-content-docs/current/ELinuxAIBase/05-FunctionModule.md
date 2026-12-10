---
sidebar_position: 11
---
#  11. Functional modules

### 3.1 inference results analysis {#31-推理结果分析}

#### 3.1.1 Decoding predictions {#311-解码预测结果}

Model decoding of predictions refers to the analysis and conversion of the predictions output from the neural network model to obtain the final predictions.

Specifically, the decoding of model predictions includes the following steps:

1. **Obtaining forecast results**: Neural network models output predictive results during inference, which are usually expressed in the form of probabilities or scores.
2. **Decoding Classification Prediction** For a classification task, the neural network model outputs probabilities for each category. We need to decode these probabilities into specific category labels. Typically, the method of decoding is to use the most likely category as a predictive result.
3. **Decode location information** For return tasks, the neural network model outputs predicted location information, such as the coordinates and size of the boundary box. We need to decode this location information into specific numerical values.



In the following example, we use the anchor-frame-based yolo algorithm to look at the input and output of its model.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240117163536142.png)

The input node of the QA model receives a tensor of &#91;1,3,640,640&#93; representing &#91;batchsize, channel, height, weight&#93;, which means batch size is 1, meaning one image is read at a time; channel is 3, meaning the number of channels, 3 channels are color images; height and width are the size of the single image, 320×320 pixels.

The output node of the IQ model, with the output tensor &#91;1,25200,85&#93;, where 1 represents the batch size of 1, outputting data of one image at a time; 25200 represents the number of anchors with 25k; 85 indicates a confidence level of 80 classes/4 box coordinates/1 category for the dataset. Let's look at this dataset of 85 with 80 classes/4 box coordinates/1 class confidence. Due to the coco dataset used by yolov5, the number of categories of images in it is 80. Four box coordinates represent: central coordinate x, central coordinate y, width w, height y. The confidence level of one category is expressed as the probability value of detection for all anchor boxes corresponding to the category.



#### 3.1.2 Non-maximum suppression {#312-非极大值抑制}

**Non-maximum suppression**(NMS) is a post-processing technique commonly used in target detection. Its main purpose is to remove redundant detection frames and retain optimal detection results.

In target detection, a sliding window or similar method is usually used to generate candidate boxes, and then these candidate boxes are categorized and positioned for accuracy. However, since this method produces a large number of candidate boxes, many of which may be overlapping, post-processing is required to remove redundant and low-quality candidate boxes in order to obtain the final target detection result.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/graphic4-1705370295354-3.jpg)

The basic idea of NMS is to retain the candidate box with the highest classification score, and compare it with the surrounding candidate boxes, removing candidates that overlap with it in excess of the threshold area. This process is repeated until all candidate boxes are processed. NMS can effectively remove redundant and low-quality candidate boxes, increasing the accuracy and efficiency of target detection.

In NMS, a threshold is set to determine which candidate boxes need to be removed. The choice of this threshold is determined by the specific application scenario and dataset. If the threshold is set too high, it may lead to omissions; if the threshold is set too low, it may lead to errors.

Common NMS algorithms include: the most basic greedy NMS algorithm, improved NMS algorithms such as Soft-NMS1, Matrix NMS2, Adaptive NMS3, DIoU-NMS4, IoU-guided NMS5, etc.

Before we start learning NMS we need to understand Intersection Over Union or abbreviated as IOU. **IOU**。 The usual method used to quantify the true value of BBox (border box) and to predict the percentage overlap between BBox. Since many of the current target detection algorithms are based on anchor frames, images are divided into multiple grids, which can be either dense or rule grids in the area of interest. The central point for each grid is the location of the anchor frame. The anchor frame is the predefined frame, so we can divide the image into a grid and make predictions based on each grid.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116115213146.png)

Now we need to consider the IOU problem, which is to consider the percentage of overlap between the real box and the forecast box, which is mathematically formulated as:
$$
IOU= \frac{Target \cap Prediction}{Target \cup Prediction}
$$
The intersection and merger areas can be shown as follows:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116141331061.png)

The intersection of the true box and the forecast box is the blue part, and the combination area is the purple part, and the value of IOU can be obtained by dividing the blue part by the purple part. IOU measures the similarity between the true box and the forecast box. Its value range is &#91;0,1&#93;, where 0 means no overlap and 1 means all overlap.

The following is a simple IOU calculation in C++, where we calculate the intersection of two Boxes, assuming that the bottom left corner of box A has coordinates (10,10), and the top right corner has coordinates (100,100). The bottom left corner of box B has coordinates (30,30), and the top right corner has coordinates (150,150).

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116164453695.png)
The following is a C++ program source code:

```c++
#include <iostream>
#include <algorithm>
using namespace std;

// Define a structure of a rectangular box, containing the coordinates of the upper left and lower right corners, and confidence levels
struct Bbox {
    int x1;
    int y1;
    int x2;
    int y2;
    float score;
};

// Calculating the IOU of two rectangles
float iou(const Bbox& a, const Bbox& b) {
    // Calculate the coordinates of the upper left and lower right corners of the intersection of two rectangles
    int inter_x1 = max(a.x1, b.x1);
    int inter_y1 = max(a.y1, b.y1);
    int inter_x2 = min(a.x2, b.x2);
    int inter_y2 = min(a.y2, b.y2);
    // Determines whether there is an intersection, if not returns 0
    if (inter_x1 >= inter_x2 || inter_y1 >= inter_y2) {
        return 0;
    }
    // Calculate the area of the intersection
    int inter_area = (inter_x2 - inter_x1) * (inter_y2 - inter_y1);
    // Calculate the area of two rectangles
    int area_a = (a.x2 - a.x1) * (a.y2 - a.y1);
    int area_b = (b.x2 - b.x1) * (b.y2 - b.y1);
    // Calculate the area of a set
    int union_area = area_a + area_b - inter_area;
    // Calculation of IOU
    return inter_area * 1.0 / union_area;
}

//Main function
int main() {
    // Create two rectangular boxes
    Bbox a = {10, 10, 100, 100, 0.9};
    Bbox b = {30, 30, 150, 150, 0.8};
    // Calculation of IOU
    float iou_value = iou(a, b);
    // Output results
    cout << "IOU = " << iou_value << endl;
    return 0;
}
```

> Passing the parameters of matrices A and B to the iou function for computation of intersection, calculating the area of the intersection and the area of the composition in the iouh function respectively, and finally calculating and returning the value of IOU.



We're using the Yolov5 target detection algorithm. [Open Source NMS Examples](https://github.com/developer0hye/Modern-Cpp-NMS) Let's talk about NMS. We learned about IOU cross-comparison earlier, and nms is based on sorting rectangles by the predicted confidence fraction, then selecting the rectangle with the highest confidence in turn, and deleting other rectangles that overlap with it more than a certain threshold. This effectively reduces duplicate or redundant prediction boxes and improves the efficiency and accuracy of detection. We need to define ahead of time the nms threshold, which is used to determine whether to delete a rectangle box, usually between 0.3 and 0.5. If a rectangle box with the iou of the rectangle box with the highest confidence that has been selected exceeds the threshold, then it is considered redundant and needs to be deleted.

The following is a sample of the nms core code:

```c++
#include "nms.hpp"
#include <algorithm>

float iou(const std::vector<float>& boxA, const std::vector<float>& boxB)
{
    // The format of box is [top_left_x, top_left_y, bottom_right_x, bottom_right_y]
    const float eps = 1e-6;
    float iou = 0.f;
    float areaA = (boxA[2] - boxA[0]) * (boxA[3] - boxA[1]);
    float areaB = (boxB[2] - boxB[0]) * (boxB[3] - boxB[1]);
    float x1 = std::max(boxA[0], boxB[0]);
    float y1 = std::max(boxA[1], boxB[1]);
    float x2 = std::min(boxA[2], boxB[2]);
    float y2 = std::min(boxA[3], boxB[3]);
    float w = std::max(0.f, x2 - x1);
    float h = std::max(0.f, y2 - y1);
    float inter = w * h;
    iou = inter / (areaA + areaB - inter + eps);
    return iou;
}

void nms(std::vector<std::vector<float>>& boxes, const float iou_threshold)
{
    // The format of boxes is [[top_left_x, top_left_y, bottom_right_x, bottom_right_y, score, class_id], ...]
    //The "fraction+class_id" sort is to ensure that boxes with the same class_id are grouped together and sorted by fraction
    std::sort(boxes.begin(), boxes.end(), [](const std::vector<float>& boxA, const std::vector<float>& boxB) { return boxA[4] + boxA[5] > boxB[4] + boxB[5];});
    for (int i = 0; i < boxes.size(); ++i)
    {
        if (boxes[i][4] == 0.f)
        {
            continue;
        }
        for (int j = i + 1; j < boxes.size(); ++j)
        {
            if (boxes[i][5] != boxes[j][5])
            {
                break;
            }
            if (iou(boxes[i], boxes[j]) > iou_threshold)
            {
                boxes[j][4] = 0.f;
            }
        }
    }
    std::erase_if(boxes, [](const std::vector<float>& box) { return box[4] == 0.f; });
}
```

> Running all the code requires additional installation of the fmt library, type: sudo apt install libfmt-dev

Creates a new bild directory under Modern-Cpp-NMS, using cmake to compile the file, as follows:

```shell
ubuntu@ubuntu2004:~/Modern-Cpp-NMS$ mkdir build
ubuntu@ubuntu2004:~/Modern-Cpp-NMS$ cd build/
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ cmake ..
-- The CXX compiler identification is GNU 9.4.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
-- Generating done
-- Build files have been written to: /home/ubuntu/work/Modern-Cpp-NMS/build
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ make
[ 33%] Building CXX object CMakeFiles/example.dir/example.cpp.o
[ 66%] Building CXX object CMakeFiles/example.dir/nms.cpp.o
[100%] Linking CXX executable example
[100%] Built target example
```

We can do this in the following ways: `build` See the catalog below. `example` Executable, executing the executable will generate under the current directory `boxes_nms.txt` Text files.

```shell
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ls
boxes.txt  CMakeCache.txt  CMakeFiles  cmake_install.cmake  example  Makefile
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ./example 
ubuntu@ubuntu2004:~/Modern-Cpp-NMS/build$ ls
boxes_nms.txt  CMakeCache.txt  cmake_install.cmake  Makefile
boxes.txt      CMakeFiles      example、
```

We can compare `boxes.txt` and `boxes_nms.txt` Both files can be found that we have reduced the forecast box through nms. `boxes_nms.txt` Copy Files to `Modern-Cpp-NMS` Under the directory, we use a mapping program to view `plot.py` The image before and after the nms.

```shell
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS/build$ cp boxes_nms.txt ../
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS/build$ cd ../
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS$ ls
boxes_nms.txt  CMakeLists.txt  img_with_boxes.jpg      nms.cpp  README.md
boxes.txt      example.cpp     img_with_boxes_nms.jpg  nms.hpp
build          img.jpg         LICENSE                 plot.py
ubuntu@ubuntu2004:~/work/Modern-Cpp-NMS$ python plot.py 
```

After execution, two windows will automatically pop up showing the image before and after nms, as shown in the following figure:

![image-20240116194429752](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240116194429752.png)

The image after NMS shows only one or a few border boxes around the target, rather than a large number of overlapping boxes. The left picture is the image before NMS, and the right picture is the image after NMS, showing that NMS effectively reduces redundant border boxes and increases detection efficiency.

### 3.2 DRM display {#32-drm显示}

In the visual AI task, we obtained the target detection frame, and generally we also need to display the detection frame to the user to see the detection results, so if we want to display on the display, we need to know the DMR display frame, how to overlay the detection frame and the camera image obtained on the display screen.

The Direct Rendering Manager (QDRM) is a Linux-based graphical display framework that supports multilayer synthesis and provides a unified API (libdrm) for user layers to access the GPU for unified management. In the DRM display framework, KMS (Kernel Mode Setting) is responsible for setting relevant parameters (including resolution, refresh rate, power status, etc.) and display switching (switching display buffers, how multilayers are composed, and the display location of each layer). Specifically, DRM display frameworks handle the interaction of underlying hardware and software, and by providing a common API interface, make software architecture more uniform and easier to manage and maintain. In addition, the DRM framework can support a variety of display hardware, including LCD monitors, projectors, etc.

The DRM display process involves the following steps:

- Opening the DRM device file: After the DRM framework is successfully loaded, a device file/dev/dri/cardXThe upper-level user application can access various operations of the video card through the file node.

- Get the resource handle of the video card: by the drmModeGetResources function, get the resource handle of the video card, and then perform the operation of the video card resources, such as obtaining information about CRTC, Encoder, Connector objects, etc.

- Allocating and mapping display buffers: A display buffer (Framebuffer) is allocated by the drmModeAddFB2 function and mapped to user space for storage of image data.

- Set Display Mode: Set the display mode of the display controller (CRTC) such as resolution, refresh rate, time sequence, etc., and associated display buffer and output converter (Encoder) by the drmModeSetCrtc function.
- Set Output Connector: Set the state of the connector, such as connected or disconnected, and associated output converter (Encoder) by the drmModeSetConnector function.

- Drawing an image: by using the drmModeMapDumb function, map the display buffer to user space, and then copy the image data to the display buffer by memcpy or otherwise.

- Switching display buffer: by the drmModePageFlip function, switching the display buffer allows the drawn image to be displayed on the screen, while registering a callback function for receiving notification of switching complete.

- Waiting for the arrival of the vertical shadow zone: Waiting for the arrival of the vertical shadow zone (VBLANK) is a mechanism for synchronizing the software and hardware of a display device, usually based on the hardware VSYNC signal, through the drmWaitVBlank function.

- Release display buffer: by using the drmModeRmFB function, release display buffer to recover memory resources.