---
sidebar_position: 9
---
# 9. Data acquisition

### 1.1 Video Data Acquisition - V4L2 {#11-视频数据采集-v4l2}

#### 1.1.1 Data acquisition process {#111-数据采集流程}

These documents may be referred to:

* mjpg-streamer\mjpg-streamer-experimental\plugins\input_control\input_uvc.c
* video2lcd\video\v4l2.c

Video for Linux two (Video4Linux2) is an improved version of V4L. V4L2 supports three ways to capture images: memory mapping (mmap), direct read (read) and user pointer. Memory mapping is faster, and is generally used for continuous video data acquisition, and is more likely to be used in real-life applications; direct read is slower, and is often used for still image data acquisition; user pointer is less used, and can be studied by users who are interested.

#### 1.1.2 Management of buffers {#112-buffer的管理}

When using a camera, the core is "gaining data". So let's talk about how to get data first, that is, how to get buffer.

When the camera acquires data, it acquires it frame by frame. Therefore, several buffers are required, the driver puts the data into the buffer, and the APP gets data from the buffer.

The driver does the following things in a cycle:

* From hardware acquisition to data
* Removes the "empty linked table" from the buffer and stores the data in the buffer
* Put the buffer containing the data in the "complete linked table"

APP will also, in a cyclical manner,:

* Monitoring the completed chain table, waiting for it to contain buffers
* Remove buffer from the complete linked table
* Processing data
* Put the buffer in the "empty link table"

The chain table operation diagram is as follows:

![image-20230617171816630](http://photos.100ask.net/eLinuxAI-TrainingDocs/05_buffers-1700192997818-3.png)

#### 1.1.2 Complete use process {#112-完整的使用流程}

The following is a summary of the camera usage process, based on mjpg-streamer and video2lcd:

* open: open device node/dev/videoX
* ioctl VIDIOC_QUERYCAP: Query Capability, e.g.
  * Confirm that it is a "capture device" because some nodes are output devices
  * Confirm whether it supports mmap operations or only supportsread/writeOperations
* ioctl VIDIOC_ENUM_FMT: Lists the formats it supports
* ioctl VIDIOC_S_FMT: Select one of the formats listed above to set the format
* ioctl VIDIOC_REQBUFS: request buffer, the app can request many buffers, but the driver may not be able to request them
* ioctl VIDIOC_QUERYBUF and mmap: query buffer information, map
  * If the buffer is requested N times, the ioctl should be executed N times.
  * After executing the mmap, the app can read and write to these buffers directly.
* OCtl VIDIOC_QBUF: Put the buffer in the "free list"
  * If the buffer is requested N times, the ioctl should be executed N times.
* ioctl VIDIOC_STREAMON: Starts the camera
* Here's a loop: usepoll/selectMonitor buffer, then remove buffer from completed chain table and process before putting in empty chain table
  * poll/select
  * ioctl VIDIOC_DQBUF: Remove buffer from the complete link list
  * The address of the buffer is mapped to the address of the library, and the address of the buffer is used to access the library.
  * ioclt VIDIOC_QBUF: Put the buffer in the "free list"
* ioctl VIDIOC_STREAMOFF: Stops the camera





### 1.2 Control process {#12-控制流程}

When using the camera, we can adjust many parameters, such as:

* For the video stream itself:
  * Settings format: for example V4L2_PIX_FMT_YUYV, V4L2_PIX_FMT_MJPEG, V4L2_PIX_FMT_RGB565
  * Resolution: 1024&#42;768

* For controls:
  * Adjust brightness
  * Adjust contrast
  * Adjust color

#### 1.2.1 APP interface {#121-app接口}

In the case of APP, there are three interfaces for these parameters: query or enumerate (see Table 1).Query/Enum), get (Get), and set (Set).

##### 1.2.1.1 Data format {#1211-数据格式}

As an example of setting data formats, the following can be listed:

##### 1.2.1.1 Data format {#1211-数据格式-1}

As an example of setting data formats, the following can be listed:

```c
struct v4l2_fmtdesc fmtdesc;
fmtdesc.index = 0;  // Starting from zero, for example.
fmtdesc.type  = V4L2_BUF_TYPE_VIDEO_CAPTURE;  // Specify type as "Capture"
ioctl(vd->fd, VIDIOC_ENUM_FMT, &fmtdesc);

#if 0
/*
 *	F O R M A T   E N U M E R A T I O N
 */
struct v4l2_fmtdesc {
	__u32		    index;             /* Format number      */
	__u32		    type;              /* enum v4l2_buf_type */
	__u32               flags;
	__u8		    description[32];   /* Description string */
	__u32		    pixelformat;       /* Format fourcc      */
	__u32		    reserved[4];
};
#endif
```

The current format is also available:

```c
struct v4l2_format currentFormat;
memset(&currentFormat, 0, sizeof(struct v4l2_format));
currentFormat.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
ioctl(vd->fd, VIDIOC_G_FMT, &currentFormat);

#if 0
struct v4l2_format {
	__u32	 type;
	union {
		struct v4l2_pix_format		pix;     /* V4L2_BUF_TYPE_VIDEO_CAPTURE */
		struct v4l2_pix_format_mplane	pix_mp;  /* V4L2_BUF_TYPE_VIDEO_CAPTURE_MPLANE */
		struct v4l2_window		win;     /* V4L2_BUF_TYPE_VIDEO_OVERLAY */
		struct v4l2_vbi_format		vbi;     /* V4L2_BUF_TYPE_VBI_CAPTURE */
		struct v4l2_sliced_vbi_format	sliced;  /* V4L2_BUF_TYPE_SLICED_VBI_CAPTURE */
		struct v4l2_sdr_format		sdr;     /* V4L2_BUF_TYPE_SDR_CAPTURE */
		__u8	raw_data[200];                   /* user-defined */
	} fmt;
};

/*
 *	V I D E O   I M A G E   F O R M A T
 */
struct v4l2_pix_format {v4l2_format
	__u32         		width;
	__u32			height;
	__u32			pixelformat;
	__u32			field;		/* enum v4l2_field */
	__u32            	bytesperline;	/* for padding, zero if unused */
	__u32          		sizeimage;
	__u32			colorspace;	/* enum v4l2_colorspace */
	__u32			priv;		/* private data, depends on pixelformat */
	__u32			flags;		/* format flags (V4L2_PIX_FMT_FLAG_*) */
	__u32			ycbcr_enc;	/* enum v4l2_ycbcr_encoding */
	__u32			quantization;	/* enum v4l2_quantization */
	__u32			xfer_func;	/* enum v4l2_xfer_func */
};
#endif
```

You can also set the current format:

```c
struct v4l2_format fmt;
memset(&fmt, 0, sizeof(struct v4l2_format));
fmt.type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
fmt.fmt.pix.width = 1024;
fmt.fmt.pix.height = 768;
fmt.fmt.pix.pixelformat = V4L2_PIX_FMT_MJPEG;
fmt.fmt.pix.field = V4L2_FIELD_ANY;
int ret = ioctl(vd->fd, VIDIOC_S_FMT, &fmt);
```



##### 1.2.1.2 Selecting the input source {#1212-选择输入源}

You can get the current input source, set the current input source:

```c
int value;
ioctl(h->fd,VIDIOC_G_INPUT,&value);  // The value read starts at 0, 0 represents the first input source

int value = 0;  // 0 represents the first input source
ioctl(h->fd,VIDIOC_S_INPUT,&value)
```

##### 1.2.1.3 Other parameters {#1213-其他参数}

If each parameter provides a series of ioctl cmd, it is uncomfortable to use.

For these parameters, the APP uses the corresponding ID to select it, and then uses the VIDIOC_QUERYCTRL, VIDIOC_G_CTRL, and VIDIOC_S_CTRL to operate it.

Different parameters have different ID values.

For example, the following call method is available:

* Query:

```c
struct v4l2_queryctrl   qctrl;
memset(&qctrl, 0, sizeof(qctrl));
qctrl.id = V4L2_CID_BRIGHTNESS; // V4L2_CID_BASE+0;
ioctl(fd, VIDIOC_QUERYCTRL, &qctrl);

/*  Used in the VIDIOC_QUERYCTRL ioctl for querying controls */
struct v4l2_queryctrl {
	__u32		     id;
	__u32		     type;	/* enum v4l2_ctrl_type */
	__u8		     name[32];	/* Whatever */
	__s32		     minimum;	/* Note signedness */
	__s32		     maximum;
	__s32		     step;
	__s32		     default_value;
	__u32                flags;
	__u32		     reserved[2];
};

```

* Get current value

```c
struct v4l2_control c;
c.id = V4L2_CID_BRIGHTNESS; // V4L2_CID_BASE+0;
ioctl(h->fd, VIDIOC_G_CTRL, &c);


/*
 *	C O N T R O L S
 */
struct v4l2_control {
	__u32		     id;
	__s32		     value;
};
```

* Setting

```c
struct v4l2_control c;
c.id = V4L2_CID_BRIGHTNESS; // V4L2_CID_BASE+0;
c.value = 99;
ioctl(h->fd, VIDIOC_S_CTRL, &c);
```



#### 1.2.2 Understanding the interface {#122-理解接口}

##### 1.2.2.1 Concept {#1221-概念}

Taking the USB camera as an example, its internal structure is as follows:

![image-20230725082453370](http://photos.100ask.net/eLinuxAI-TrainingDocs/07_uvc_topology.png)

A USB camera must have a VideoControl interface for control. There are 0 or more VideoStreaming interfaces for transferring video.

Within VideoControl, there are multiple Units or Terminals, data from the previous Unit or Terminal flows to the next Unit or Terminal, and multiple Units or Terminals form a complete UVC functional device.

* Only one output pin
  ![image-20230725083717206](http://photos.100ask.net/eLinuxAI-TrainingDocs/11_unit_example.png)

* Fan-out, not fan-in.
  ![image-20230725084117149](http://photos.100ask.net/eLinuxAI-TrainingDocs/12_fanout_fanin.png)

* Terminal: located at the border, used to connect to the external world. There are: IT (Input Terminal), OT (Output Terminal), CT (Camera Terminal). Models as follows, with one output pin:

  ![image-20230725082942680](http://photos.100ask.net/eLinuxAI-TrainingDocs/08_itot.png)

* Unit: located inside VideoControl, used for various controls

  * SU: Selector Unit, selects one of multiple inputs, for example, the device supports multiple input sources, can be switched through the SU. Models as follows
    ![image-20230725083123895](http://photos.100ask.net/eLinuxAI-TrainingDocs/09_su.png)
  * PU: Porocessing Unit, for adjusting brightness, contrast, color etc., with the following control functions:
    * User Controls
      * Brightness Backlight
      * Hue
      * Saturation
      * Sharpness
      * Gamma
      * Digital Multiplier (Zoom)
    * Auto Controls
      * White Balance Temperature
      * White Balance Component
      * Backlight Compensation
      * Contrast
    * Other
      * Gain
      * Power Line Frequency
      * Analog Video Standard
      * Analog Video Lock Status
    * The model is as follows:
      ![image-20230725083301071](http://photos.100ask.net/eLinuxAI-TrainingDocs/10_pu.png)
  * EU: Encoding Unit, function of individual processing of the data obtained from capture. The encoding unit controls the properties of the encoder, which encodes the video streamed through it. It has the following functions:
    ![image-20230725084636672](http://photos.100ask.net/eLinuxAI-TrainingDocs/13_eu_functions.png)
  * The model is as follows:
    ![image-20230725084743426](http://photos.100ask.net/eLinuxAI-TrainingDocs/14_eu.png)

* XU: Extension Unit, which allows the manufacturer to provide customised operations on the XU, model as follows:
  ![image-20230725084952604](http://photos.100ask.net/eLinuxAI-TrainingDocs/15_xu.png)



##### 1.2.2.2 Operational methods {#1222-操作方法}

We use ioctl to operate device nodes"/dev/video0When ", the different ioctls may be operating the VideoControl interface or the VideoStreaming interface.

The video stream-related operations, such as VIDIOC_ENUM_FMT, VIDIOC_G_FMT, VIDIOC_S_FMT, VIDIOC_STREAMON, and VIDIOC_STREAMOFF, are the operations of the VideoStreaming interface.



Other ioctls, mostly operating the VideoControl interface.

From the driver and hardware perspective, to operate the VideoControl interface, the following must be specified:

* entity: which Terminal or Unit you want to operate, e.g. PU
* Control Selector: Which controls do you want to operate in entity? Like brightness PU_BRIGHTNESS_CONTROL
* The CT_PANTILT_RELATIVE_CONTROL control in the CT (Camera Terminal) corresponds to 32 bits of data, the first 16 bits corresponding to PAN control (left and right rotation), the last 16 bits corresponding to TILE control (up and down rotation).

The APP does not care about these details, but uses an ID to specify the entity, the control selector, and which bits:

```c
/*
 *	C O N T R O L S
 */
struct v4l2_control {
	__u32		     id;
	__s32		     value;
};
```

In the driver, the ID of the APP is analyzed, and the entity, control selector, and those bits are found.



But with the above knowledge, we can understand the following code of mjpg-streamer:

* XU: When using older UVC drivers, the APP must enter the manufacturer's XU information; new drivers can read XU information without the APP
  ![image-20230725091551391](http://photos.100ask.net/eLinuxAI-TrainingDocs/16_logitech_xu.png)

* mapping: both new and old UVC drivers need to provide more detailed mapping information

  ![image-20230725092210341](http://photos.100ask.net/eLinuxAI-TrainingDocs/17_logitech_mapping.png)

* Code

* As follows:
  ![image-20230725092349892](http://photos.100ask.net/eLinuxAI-TrainingDocs/18_add_control_mapping.png)



### 1.3 Preparing the APP {#13-编写app}

Reference: mjpg-streamer, https://github.com/jacksonliam/mjpg-streamer

#### 1.3.1 Listing frame details {#131-列出帧细节}

Calling ioctl VIDIOC_ENUM_FMT can list the formats supported by the camera, but cannot get more details (e.g. which resolutions are supported),

Calling the ioctl VIDIOC_G_FMT can get "current format" details, including resolution and so on, but cannot get details for other formats.

These details need to be obtained in conjunction with the two ioctl of VIDIOC_ENUM_FMT, VIDIOC_ENUM_FRAMESIZES:

* VIDIOC_ENUM_FMT: Enumeration format
* VIDIOC_ENUM_FRAMESIZES: Enumerates the frame sizes (i.e. resolutions) of the specified format

The example code is as follows:

```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <sys/ioctl.h>
#include <unistd.h>
#include <stdio.h>
#include <string.h>
#include <linux/types.h>          /* for videodev2.h */
#include <linux/videodev2.h>

/* ./video_test </dev/video0> */

int main(int argc, char **argv)
{
    int fd;
    struct v4l2_fmtdesc fmtdesc;
    struct v4l2_frmsizeenum fsenum;
    int fmt_index = 0;
    int frame_index = 0;

    if (argc != 2)
    {
        printf("Usage: %s </dev/videoX>, print format detail for video device\n", argv[0]);
        return -1;
    }

    /* open */
    fd = open(argv[1], O_RDWR);
    if (fd < 0)
    {
        printf("can not open %s\n", argv[1]);
        return -1;
    }

    while (1)
    {
        /* Enumeration format */
        fmtdesc.index = fmt_index;  // Starting from zero, for example.
        fmtdesc.type  = V4L2_BUF_TYPE_VIDEO_CAPTURE;  // Specify type as "Capture"
        if (0 != ioctl(fd, VIDIOC_ENUM_FMT, &fmtdesc))
            break;

        frame_index = 0;
        while (1)
        {
            /* Lists the frame sizes supported by this format */
            memset(&fsenum, 0, sizeof(struct v4l2_frmsizeenum));
            fsenum.pixel_format = fmtdesc.pixelformat;
            fsenum.index = frame_index;

            if (ioctl(fd, VIDIOC_ENUM_FRAMESIZES, &fsenum) == 0)
            {
                printf("format %s,%d, framesize %d: %d x %d\n", fmtdesc.description, fmtdesc.pixelformat, frame_index, fsenum.discrete.width, fsenum.discrete.height);
            }
            else
            {
                break;
            }

            frame_index++;
        }

        fmt_index++;
    }

    return 0;
}
```

#### 1.3.2 Data acquisition {#132-获取数据}

The procedures are developed according to 1.2 Complete User Flow, with the following steps:

* Open the device
* ioctl VIDIOC_QUERYCAP: Query Capability
* Enumeration format, set format
* ioctl VIDIOC_REQBUFS: Request buffer
* ioctl VIDIOC_QUERYBUF and mmap: query buffer information, map
* OCtl VIDIOC_QBUF: Put the buffer in the "free list"
* ioctl VIDIOC_STREAMON: Starts the camera
* Here's a loop: usepoll/selectMonitor buffer, then remove buffer from completed chain table and process before putting in empty chain table
  * poll/select
  * ioctl VIDIOC_DQBUF: Remove buffer from the complete link list
  * Processing: The addresses of each buffer are mapped using mmap and the data of this buffer is saved as a file.
  * ioclt VIDIOC_QBUF: Put the buffer in the "free list"
* ioctl VIDIOC_STREAMOFF: Stops the camera

![image-20230726162003001](http://photos.100ask.net/eLinuxAI-TrainingDocs/19_get_data.png)





#### 1.3.3 Controlling brightness {#133-控制亮度}

![image-20230726170548040](http://photos.100ask.net/eLinuxAI-TrainingDocs/20_brightness.png)

## 2. Data layer - data preprocessing {#2-数据层-数据预处理}

After we capture image data from the camera, we need to manipulate images, such as format conversion or scaling, and in the field of image processing, the OpenCV library provides many common image preprocessing methods to prepare image data for use in computer vision and deep learning tasks.

### 1.1 OpenCV Computer Visual Library {#11-opencv计算机视觉库}

OpenCV (Open Source Computer Vision Library) is a computer vision and machine learning software library based on the Apache2.0 license (open source).OpenCV aims to provide a public infrastructure for computer vision applications and accelerate the application of machine perception in commercial products.

The OpenCV library has more than 2500 optimization algorithms, including a comprehensive set of classic and state-of-the-art computer visual and machine learning algorithms. These algorithms can be used to detect and identify human faces, identify objects, classify human actions in video, track camera movements, track motion objects, extract objects ' 3D model, generate 3D clouds from stereo cameras, collage images to produce high resolution images of the whole scene, find similar images from image databases, remove red eyes from images taken with flashlights, follow eyeball movements, identify landscapes and create markers to enhance reality coverage.

It is lightweight and efficient — consisting of a series of C functions and a small number of [C++](https://baike.baidu.com/item/C%2B%2B/99272?fromModule=lemma_inlink) The library is available in Python, C#, Java, and Perl. [Ruby](https://baike.baidu.com/item/Ruby/11419?fromModule=lemma_inlink)、[MATLAB](https://baike.baidu.com/item/MATLAB/263035?fromModule=lemma_inlink) The interfaces are available in the following languages: [Image processing](https://baike.baidu.com/item/图像处理/294902?fromModule=lemma_inlink) It has C++, Python, Java and MATLAB interfaces and supports Windows, Linux, Mac OS X, Android, iOS, and Windows Phone. [Android](https://opencv.org/opencv//android/) and Mac OS. OpenCV is mainly oriented towards real-time visual applications, using the MMX and SSE commands when available. [CUDA](https://opencv.org/opencv//cuda/) and [OpenCL](https://opencv.org/opencv//opencl/) There are more than 500 algorithms and about 10 times more functions that compose or support these algorithms. OpenCV is written in C++ natively, and it has a templated interface that works seamlessly with STL containers.

OpenCV official website: [https://opencv.org/](https://opencv.org/)

OpenCV open source repository: [https://github.com/opencv/opencv](https://github.com/opencv/opencv)

OpenCV official documentation site: [https://docs.opencv.org/](https://docs.opencv.org/)

### 1.2 OpenCV Introduction {#12-opencv入门}

#### 1.2.1 OpenCV development environment {#121-opencv开发环境搭建}

​Q When you start learning OpenCV, you will encounter a problem, it is how to build OpenCV C++ and Python development environment, so we prepared an Ubuntu virtual machine, which can unify your environment, so that you can learn to build the environment quickly. If you want to directly view the official documentation OpenCV installation accessible: [https://opencv.org/get-started/](https://opencv.org/get-started/)

The C++ version of OpenCV is installed on the virtual machine.

```shell
sudo apt install libopencv-dev -y
```

Wait for the installation to complete.

If you're using the CD we prepared on the data `2_DongshanPI-Vision_配套工具/【VMware】Ubuntu-20.04虚拟机系统镜像-AI应用开发` The virtual image in is installed by default on the python version of OpenCV, which can be used directly. If you use your own virtual machine to enter

```shell
pip3 install opencv-python
```

> Note: Pip will be used to install opencv after execution, and you need to install the pip!

#### 1.2.2 The first OpenCV developer {#122-第一个opencv开发程序}

This chapter uses a simple OpenCV demonstration on Linux to illustrate several commonly used functions in OpenCV by reading image data.

**Python version:**

Create a new Python program file hello-opencv.py, with the following content:

```python
#Importing OpenCV Modules
import cv2 as cv

#Reads images from the current directory, supporting common formats such as bmp, jpg, png, tiff
img = cv.imread("test.jpg")

#Create a hello-opencv window to display the image
cv.namedWindow("hello-opencv")

#Displaying the input image in the hello-opencv window
cv.imshow("hello-opencv",img)

#Convert RGB color images to grayscale maps
img_gray = cv.cvtColor(img,cv.COLOR_RGB2GRAY)

#Create an Img_gray window to display the image
cv.namedWindow("Img_gray")

#Displaying the input image in the Img_gray window
cv.imshow("Img_gray",img_gray)

#Save grayscale image as jpg file under current directory
cv.imwrite("test_gray.jpg",img_gray)

#The created window remains displayed until any key on the keyboard is pressed
cv.waitKey(0) 

#Release window
cv.destroyAllWindows();
```

**C++ version:**

Create a new C++ program file hello-opencv.cpp, with the following content:

```c++
#include<opencv2/opencv.hpp> //包含opencv库

int main()
{
    std::string image_path = "/home/ubuntu/work/hello-opencv-c++/test.jpg"; //获得图片路径
    //Reads images from the current directory, supporting common formats such as bmp, jpg, png, tiff
    cv::Mat img = cv::imread(image_path);
    
    //Create a hello-opencv window to display the image
    cv::namedWindow("hello-opencv");
    
    //Displaying the input image in the hello-opencv window
    cv::imshow("hello-opencv", img);
    
    //Create Mat object to store grayscale images
    cv::Mat img_gray;
    
    //Convert RGB color images to grayscale maps
    cv::cvtColor(img,img_gray,cv::COLOR_RGB2GRAY);
    
    //Create an Img_gray window to display the image
    cv::namedWindow("Img_gray");
    
    //Displaying the input image in the Img_gray window
    cv::imshow("Img_gray",img_gray);
    
    //Save grayscale image as jpg file under current directory
    cv::imwrite("test_gray.jpg",img_gray);
    
    //The created window remains displayed until any key on the keyboard is pressed
    cv::waitKey(0);
    
    //Release window
    cv::destroyAllWindows();
    return 0;
}
```

After we've written the completed procedure, we need to transfer the test image `test.jpg` We'll see how to do this.

**Python program compilation run:**

Open the terminal interface, enter

```python
python hello-opencv.py
```

**C++ compilation runs:**

Create a new CMakeLists.txt file, fill in the following

```
cmake_minimum_required(VERSION 2.8)
project( hello-opencv )
find_package( OpenCV REQUIRED )
include_directories( ${OpenCV_INCLUDE_DIRS} )
add_executable( hello-opencv hello-opencv.cpp )
target_link_libraries( hello-opencv ${OpenCV_LIBS} )
```

Open the terminal interface and create a new build directory to store the compiled cache and executables:

```
mkdir build
```

After the new build is complete, go to the build directory and use cmake to generate the compilation rules.

```
cd build/
cmake..
```

Generate a complete compilation rule to start the compilation process

```
make
```

You can see the following in the index of the file: `hello-opencv` Executable documents, as shown below, execute the executable documents.

```
./hello-opencv
```





After the above code is executed, two windows will pop up displaying the image. The hello-opencv window for inputting the image and the Img_gray window for grayscale processing of the image, as shown below:

![image-20231212105301905](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231212105301905.png)

If you want to close both windows, you can press any key to close them. We can see that after the program runs, the grayscale image file is displayed in the current directory. `test_gray.jpg` The following is shown:

![image-20231212112828696](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231212112828696.png)

The following is a brief description of each function:

- imread: Reads image data from image file and returns image data, which is stored as a Mat object. Input parameters are: path to image file
- namedWindow: Creates a window, passing the name of the window. Input parameters are: Window Name
- imshow: displays the image in a window that is adjusted to the original size of the window and the image. Input parameters are: window name, input image
- cvtColor: Converts the input image from one color space to another color space. Input parameters are: Input image, Convert format
- If the image is not in the file, it is not visible.
- waitKey: A function used to wait for user key input, waiting for a given time to trigger a user key, and continuing to wait if the user does not press a key. Setting waitKey(0) means that the program will wait for the user key input for an unlimited time.
- destroyAllWindows: This function is used to delete windows, if () does not specify any parameters, then delete all windows, delete a specific window, and enter a specific window value into ().

#### 1.2.3 Read camera and save images {#123-读取摄像头并保存图像}

OpenCV provides the interface class VideoCapture for video operations, which can read video from files or camera devices. VideoCapture provides three common constructor functions:

```
VideoCapture::VideoCapture()

VideoCapture::VideoCapture(int device)

VideoCapture::VideoCapture(const string& filename);
```

Note:

- The first is the default nonce constructor function.

- The second parameter device specifies the camera device to open

- The filename in the third constructor function is the path and name of the video file to be opened;

VideoCapture also provides a read method and uses the heavy operator &#62;&#62; to get each frame of the video.

The OpenCV interface is used to access USB cameras and display the camera data in real time. `t` Take a picture.

```c++
#include <opencv2/opencv.hpp>
using namespace cv;
using namespace std;
 
int main()
{
	//Read video or camera
	VideoCapture capture;
	
    //capture.open("/dev/video0");
    capture.open(0);

    if (!capture.isOpened())//判断摄像头是否可以正常打开
        return -1;
    cout<<"open video0 success!!"<<endl;
    
    int cap_width = capture.get(CAP_PROP_FRAME_WIDTH);//获取摄像头参数-宽度 
    int cap_height = capture.get(CAP_PROP_FRAME_HEIGHT);//获得摄像头参数-高度
    cout<<"capture width:"<<cap_width<<"capture height:"<<cap_height<<endl;
    
    capture.set(CAP_PROP_FRAME_WIDTH, cap_width); //Set the width of the camera to acquire the image
    capture.set(CAP_PROP_FRAME_HEIGHT, cap_height); //Set the height of the camera to acquire images
    capture.set(CAP_PROP_FOURCC, VideoWriter::fourcc('M', 'J', 'P', 'G'));//视频的编码格式

    namedWindow("capture"); //创建capture窗口
    string Path = "./take_pictures"; //设置照片保存路径
    string Imgname;

    int i = 0;
	while (true)
	{
		Mat frame;
		int ret = capture.read(frame);//读取摄像头资源存入frame对象中
        if (!ret)
            return 0;

        if ('t' == waitKey(20)) //如果按下`t`键，就进入拍照
        {
            Imgname = Path + to_string(i)+".jpg"; //图像路径
            i++;
            imwrite(Imgname, frame);//将frame图像存在Imgname图像路径中
            cout << Imgname << endl;
        }
		imshow("capture", frame);
	}
    capture.release();//释放摄像头资源
    cv::destroyAllWindows();//释放窗口
	return 0;
}
```

After executing the program, a capture window will pop up, which will preview the USB camera data in real time.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231218193633189.png)

Press. `t` The image can be photographed and the image file is saved in the current path.

![image-20231218194200942](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231218194200942.png)

#### 1.2.4 Mat data structure {#124-mat数据结构}

This section focuses on Mat data structure, and our previous subsection has read an image through imread and stored in Mat data type. OpenCV describes Mat data type: [Mat - Basic Image Container](https://docs.opencv.org/4.8.0/de/d7a/tutorial_table_of_content_core.html)。

The official documentation describes the purpose of the Mat object as follows.

- Image container class (can store images)
- General matrix classes (create and operate multidimensional matrices)

So why can images be stored and why can matrices be stored? Let us look at the official documentation. We obtain digital images from the real world through electronic devices, and what we record through the devices is the image of the numerical values of each point.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/MatBasicImageForComputer-1702374941737-5.jpg)

The camera records data sets like the one shown above, which is a matrix of data, recording data in each pixel point, while Mat stores image data as pixel values for each channel in the image, i.e. Mat stores image data in a row-by-row order in a data matrix. As shown in the following figure:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231212180206015.png)

The structure of the data type is divided into two parts: the header and the matrix pointer pointing to pixel data.

The header includes the matrix size (row, column) of the digital image, the storage method, and the storage address.

Pointer to the matrix that stores all pixel values.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231213142235194.png)

We can find that if we change the pixel values in an image, usually the amount of data changed is so large that we need to modify each value in the image pixel data matrix. Therefore, if we need to pass an image in a program and copy it, it will take a lot of memory, because we know that we need to pass an image in many functions when processing an image, so we need to use headers, so that each Mat object passed has its own header, but using matrix pointers pointing to the same address so that they share an image matrix, so that only the header and matrix pointers are copied when passed, not the pixel pointers.



The following is the official example code for learning about Mat objects.

```c++
    Mat A;                                 // Create Message Headers Only
    A = imread("test.jpg"); // 这里为矩阵开辟内存
	/*Mat's member attribute data: a pointer of the uchar type, pointing to the first address of the Mat data array*/
    float* A_ptr = (float*)A.data;  
    imshow("A",A);
    Mat B(A);                                 // Using the Copy Builder
	float* B_ptr = (float*)B.data;
    imshow("B",B);
    
	Mat C;
	C = A;                                    // Valuation operator
	float* C_ptr = (float*)C.data;
	cout<<"Mat A 矩阵指针:"<<A_ptr<<endl;
	cout<<"Mat B 矩阵指针:"<<B_ptr<<endl;
	cout<<"Mat C 矩阵指针:"<<C_ptr<<endl;
```

When we initialize a Mat object, we only create a header, which is a small piece of memory that is used to store data such as the matrix size, storage method, storage address, etc. Until the image file is read using the imread function, memory is opened for the matrix, and the image file is stored in the opened memory as matrix data.A/B/CThe matrix pointer (pointer to image matrix data) can be found that we use the copy constructor function or the attribute operator just create a new header, the header pointing to the image matrix data is the same, this shows that the transfer of images can reduce memory consumption, but because it isA/B/CAll objects share an image matrix, so any modification of the image data by any object affects the other objects.

If you want to read an image and only get a part of the image in another object, you can create a header that refers to part of the data.

```c++
    Mat D (A, Rect(10, 10, 100, 100) ); // using a rectangle
	float* D_ptr = (float*)D.data;
    imshow("D",D);
    cout<<"Mat D 矩阵指针:"<<D_ptr<<endl;
```

The function is used to draw a rectangle. Use of the function: Rect(int x, int y, int width, int height), where the first parameter is the x coordinate of the matrix to be drawn, the second parameter is the y coordinate of the matrix to be drawn, the third parameter is the width of the matrix to be drawn, and the third parameter is the height of the matrix to be drawn.

Rect(10, 10, 100, 100)

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231214164353116.png)

The first two parameters x y determine the position of the matrix (green dots) and the width and height determine the size of the rectangle. By calling the function in the Mat object, an area of interest (ROI) can be created, which extracts an image of a certain area of the picture.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231214170824529.png)

```c++
    Mat E = A(Range::all(), Range(1,30)); // using row and column boundaries
	float* E_ptr = (float*)E.data;
    imshow("E",E);
    cout<<"Mat E 矩阵指针:"<<E_ptr<<endl;
```

The Range object can be used to represent multiple consecutive rows or multiple consecutive columns of a matrix, where `Range::all(), Range(1,30)` The first to 30 columns (not including 30) of the image matrix can be extracted. The extracted results are shown as follows:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231214172332824.png)

The last object to use it is achieved by a reference counter, which increases the number of references to the matrix whenever someone copies the Mat object header, and decreases one when a header is released, and clears the image matrix when the value is zero.

If you need to copy the image matrix itself instead of the header and matrix pointers, you can use the function `clone()` and `copyTo()`。

```c++
    Mat F = A.clone();
    float* F_ptr = (float*)F.data;
    cout<<"Mat F 矩阵指针:"<<F_ptr<<endl;
    imshow("F",F);
    
    Mat G;
    A.copyTo(G);
    float* G_ptr = (float*)G.data;
    cout<<"Mat G 矩阵指针:"<<G_ptr<<endl;
    imshow("G",G);
```

We can see from the printed information that through the function `clone()` and `copyTo()` The image matrix is copied using the new matrix pointer to the new memory space. So, we change F object or G object does not affect the image data matrix that the original A object header pointed to.



Summary:

- Memory allocation for output images in OpenCV functions is done automatically (unless specifically specified).
- There is no need to consider memory release issues when using OpenCV's C++ interface.
- Assign operators and copy constructors ( *ctor* Copy the message header only.
- Use functions [clone()](http://opencv.itseez.com/modules/core/doc/basic_structures.html#mat-clone) or [copyTo()](http://opencv.itseez.com/modules/core/doc/basic_structures.html#mat-copyto) Copy a matrix of an image.

#### 1.2.5 Mat image channels and bit depth {#125-mat图像通道和位深}

In the previous section we discussed that Mat objects can be used as general matrix classes and image containers, so when using Mat objects to store images, the elements in the container store pixel values, and OpenCV has a special data format to describe these pixel value parameters, such as channel number, integer, character type, etc.

```c++
Mat Img(640, 640, CV_8UC3);
```

In the above code, we created a Mat object as an image container, storing the image height (row) 640, image width (column) 640, and the stored data type is CV_8UC3.

The data format for the data type CV_8UC3 here is: basic data type + number of channels.

```
CV_8UC3数据格式：
CV_:数据前缀
8：比特数
U：数据类型
C3：通道数
```

Bit depth indicates how many bits each value is stored in, and is a matter of accuracy, as a typical image is 8bit (bits) and the depth is 8.

 **Bit_depth:** The size of memory space occupied by the pixels in the image. Parameters are 8bits, 16bites, 32bites, 64bites.

| Data type | Description                    |
| -------- | ----------------------- |
| S        | signed int with symbolic integer   |
| U        | unsigned int |
| F        | float Single precision float type      |

Channels indicate how many numbers each point can store, similar to the three values per pixel point in an RGB color map, i.e. three-channel.

| Canal | Description                             |
| ---- | -------------------------------- |
| 1    | Grayscale image (single channel image)           |
| 2    | Dual channel image                       |
| 3    | RGB image (3-channel image)             |
| 4    | RGB image with Alpha channel (4-channel image) |

CV_8UC3 here indicates that the unsigned int (unsigned integer) data of 8bit per pixel store the pixel value of RGB(3 channel).

Here are some common data formats:

| Data format | Description                                                         |
| -------- | ------------------------------------------------------------ |
| CV_8UC1  | The pixel value of the unsigned int (unsigned integer) data storage unit channel for each pixel 8bit (bit). |
| CV_8UC2  | pixel values of unsigned int (unsigned integer) data stored in two channels per pixel 8bit (bit). |
| CV_8UC3  | pixel values of unsigned int (unsigned integer) data stored in three channels per pixel 8bit (bit). |

#### 1.2.6 Image channel operation {#126-图像通道操作}

The images obtained on our devices are usually 3-channel RGB images, but OpenCV uses BGR instead of RGB by default to represent the color channels of the image.

For multichannel images, we may store the image segments in the image processing operation, which involves channel separation and merger.For example, we need to split the image into different channels and fill each channel to the model input size.

​	**Channel split function**

```c++
void cv::split(InputArray m, OutputArrayOfArrays mv);
```

Parameter description:

- InputArray m: For multichannel data that requires separation, Mat objects are usually filled.
- OutputArrayOfArrays mv: The array of function output, usually filled in the Vector container.

Sample procedure:

```c++
cv::split(Mat Img,Vecotr<Mat> Ori);
```

​	**Channel Merge Function - merge**

```c++
void cv::merge(const vector& mv, OutputArray dst );
```

Parameter description:

- const vector& mv: Container for image matrix vectors.
- OutputArray dst: output image Mat object.

Sample procedure:

```c++
cv::merge(Vecotr<Mat> Ori, Mat dstImg );
```



After the image is acquired through the camera, the image is split before being combined, and the channel separation and combination functions are learned as shown below:

```c++
#include<opencv2/opencv.hpp> //包含opencv库

using namespace cv;
using namespace std;
int main()
{
    Mat img = imread("test.jpg");
    Mat res;
    resize(img, res, Size(640, 480));

    vector<Mat> ori_img;
    split(res,ori_img);

    cout<<"OpenCV Version:"<<CV_VERSION<<endl;
    //Read video or camera
	VideoCapture capture;

    capture.open("/dev/video0");
    //capture.open(0);

    if (!capture.isOpened())
        return -1;
    cout<<"open video0 success!!"<<endl;

    int cap_width = capture.get(CAP_PROP_FRAME_WIDTH);
    int cap_height = capture.get(CAP_PROP_FRAME_HEIGHT);
    cout<<"capture width:"<<cap_width<<"capture height:"<<cap_height<<endl;
    
    capture.set(CAP_PROP_FRAME_WIDTH, cap_width);
    capture.set(CAP_PROP_FRAME_HEIGHT, cap_height);
    capture.set(CAP_PROP_FOURCC, VideoWriter::fourcc('M', 'J', 'P', 'G'));

    namedWindow("capture");

	while (true)
	{
		Mat frame;
		capture >> frame;
        if (frame.empty())
            return 0;
        imshow("capture", frame);
        
        vector<Mat> ori_cam;
        split(frame,ori_cam);
        imshow("blue channel",ori_cam[0]);
        //imshow("green channel",ori_cam[1]);
        //imshow("red channel",ori_cam[2]);
        
        ori_cam.erase(ori_cam.begin() + 1);
        ori_cam.insert(ori_cam.begin() + 1,ori_img[1]);

        Mat dstFrame;
        merge(ori_cam,dstFrame);
        imshow("dstFrame",dstFrame);
        
        if ('q' == waitKey(10)) {			//'q'退出
            break;
        }
	}

    //Release window
    cv::destroyAllWindows();

    capture.release();
	return 0;
}
```

The program first divides the local image into three color channels and stores them in a Vector container. Then it reads the camera data, which is also divided into three channels, and replaces the G channel of the camera data with the G channel of the local image, and finally displays it. The specific process of the program is shown as follows:

- Read local images and modify resolution
- Use the split function to split the original image and store the channel data in the Vector container
- Read video or camera and set camera parameters
- Read camera data and store image data split channel data in Vector container
- Delete G-channel data from the video channel data Vector container and fill the G-channel data from the local image into the Vector container
- Use the merge function to merge data in the Vector container and display it.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240118193521005.png)

#### 1.2.7 Common Image Processing Functions - Geometry Transformations {#127-图像处理常用函数-几何变换}

OpenCV geometry transformation refers to basic spatial transformations of an image, such as scaling, panning, rotation, projection and perspective. These transformations can be represented by matrix operations, and OpenCV provides some functions to easily implement these transformations. For example:

- `cv::resize` The image can be scaled, the size of the output image can be specified or the scale ratio, and the insertion method.
- `cv::warpAffine` The image can be transformed by emulation, specifying a 2×3 transform matrix and the size of the output image.
- `cv::getRotationMatrix2D` A rotation transformation matrix can be generated, requiring the specification of the center of rotation, angle of rotation and scale ratio.
- `cv::flip` It is possible to flip the image horizontally or vertically.

We will show how OpenCV can transform the geometry of an image by means of a program, as shown below:

```c++
#include <opencv2/opencv.hpp>
using namespace cv;
int main()
{
    Mat img = imread("test.jpg"); // 读取图像
    imshow("Original", img); // 显示原图
    
    //Scale
    Mat res;
    resize(img, res, Size(300, 300)); // Scale the image to 300x300
    imshow("Resized", res); // 显示缩放后的图像

    //Rotation
    // Create a radial transform matrix
    Mat M_rev = getRotationMatrix2D(Point2f(img.cols/2, img.rows/2), 45, 0.8);
    // Application of radial transforms
    Mat rev_dst;
    warpAffine(img, rev_dst, M_rev, img.size());
    imshow("Affine", rev_dst);

    //Transition
    // Get the height and width of the image
    int rows = img.rows;
    int cols = img.cols;

    // Generate a shift matrix
    Mat M_ts = getRotationMatrix2D(Point2f(0, 0), 0, 1);
    M_ts.at<double>(0, 2) = 50; // x axis offset
    M_ts.at<double>(1, 2) = 100; // y-axis offset

    // Applying Transition Transformations
    Mat ts_dst;
    warpAffine(img, ts_dst, M_ts, cv::Size(cols, rows));

    //Display moves the image 50 pixels along the x axis and 100 pixels along the y axis
    imshow("Translate", ts_dst);


    //Flip
    Mat flip_dst;

    // Horizontal flip
    flip(img, flip_dst, 1);
    imshow("flip", flip_dst);

    waitKey(0); // Wait key
    destroyAllWindows(); // Close the window
    return 0;
}

```

After the program runs, the original image/zoom image/rotate image/pan image/flip image is displayed as shown in the following figure:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240118193854748.png)

Here we look at how scaling/rotation/diversion/turning in the process is achieved. The zooming of images by program is done through the reesize function. It is a function of OpenCV to zoom or resize images. It can change the size of the image by giving the width and height, or by applying the scaling factor. It can also guarantee the quality and effectiveness of images based on different interpolation methods. cv: Prototype of function: resize as follows:

```c++
void cv::resize(InputArray src, OutputArray dst, Size dsize, double fx = 0, double fy = 0, int interpolation = INTER_LINEAR)
```

Parameter description:

- src: input image, can be a Mat object of any type and number of channels
- dst: output image, of the same type as the input image, but the size is specified by the dsize parameter or calculated by the fx and fy parameters
- dsize: the size of the output image, if zero, determined by the values of the parameters fx and fy
- fx: horizontal scale factor, if zero, determined by the value of the dsize parameter
- fy: vertical scale factor, if zero, determined by the value of dsize
- interpolation: interpolation methods, commonly used are the following:
  - INTER_NEAREST: The nearest neighbor interpolation, fastest but worst
  - INTER_LINEAR: Bilinear interpolation, faster and more efficient, is the default interpolation method
  - INTER_AREA: Area interpolation value, used for image reduction to avoid ripples
  - INTER_CUBIC: Double-triple interpolation, best for image magnification, slowest
  - INTER_LANCZOS4: Lanczos interpolation, an advanced interpolation method that produces better image quality but slower speed

We have a resize function that reduces the original image to 300×300 pixels, and the resize function can not only reduce the image, but also enlarge it, as long as the appropriate dsize parameter or fx and fy parameters are specified. The resize function can be used to ensure the quality and effect of the image by using different interpolation methods, for example, if you want to enlarge the image, you can use INTER_CUBIC or INTER_LANCZOS4 for better results. The resize function can handle images of any type and number of channels, for example, you can scale or resize color images, grayscale images, binary images, etc.

□ For both rotation and transition, it can be achieved by a projective transformation, so let's first see what is a projective transformation? A projective transformation is, in geometry, a linear transformation of a vector space and a subsequent transition to another vector space. Simply put, it is a "linear transformation" + "transition". A projective transformation preserves the parallelism and proportion of a straight line, but not necessarily the angles and distances.

The radial transform can be represented by matrices and vectors, for example:
$$
vec {y}=Avec {x}+vec {b}
$$
Where A is a linear transformation matrix, vecb is a shift vector, and vecx and vecy are vectors before and after the transformation.

In general, the image is rotated and scaled using the original image matrix multiplied by a matrix. OpenCV Official documents: [OpenCV 2.3.2 documentation](https://www.opencv.org.cn/opencvdoc/2.3.2/html/doc/tutorials/imgproc/imgtrans/warp_affine/warp_affine.html)

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240118152845662.png)



`getRotationMatrix2D` The function is used to generate a 2x3 matrix of radial transforms that can be used to rotate and scale the image. The syntax of the function is as follows:

```cpp
Mat cv::getRotationMatrix2D(Point2f center, double angle, double scale)
```

Parameter description:

- center: center of the rotation, which can be the center of the image or any point
- angle: angle of rotation, in degrees, positive values indicate counterclockwise rotation, negative values indicate clockwise rotation
- scale: scale ratio, greater than 1 means enlarged, smaller than 1 means reduced, equal to 1 means unchanged



`warpAffine` It is a function of OpenCV, which is used to imitate images. The imitation transformation is a geometrical transformation of images, which can rotate, zoom, smooth, flip, mistangulate images, etc., but must maintain the parallelity of images. The syntax of the warpAffine function is as follows:

```cpp
void cv::warpAffine(InputArray src, OutputArray dst, InputArray M, Size dsize, int flags = INTER_LINEAR, int borderMode = BORDER_CONSTANT, const Scalar & borderValue = Scalar())
```

Parameter description:

- src: input image, can be a Mat object of any type and number of channels
- dst: output image, of the same type as the input image, but sized by the dsize parameter
- M: 2x3 transformation matrices, which can be generated with cv::getAffineTransform or cv::getRotationMatrix2D, or constructed by yourself
- dsize: output image size, if zero, calculated from the size of src and the value of M
- flags: interpolation methods, commonly used are cv::INTER_LINEAR (bilinear interpolation) and cv::INTER_NEAREST (nearest neighbor interpolation)
- borderMode: border handling mode, commonly used are cv::BORDER_CONSTANT (filled with constants) and cv::BORDER_REPLICATE (duplicated with border pixels)
- borderValue: The constant value used to fill when borderMode is cv::BORDER_CONSTANT, default 0

For image rotation, we use the GetRotationMatrix2D function, which is the centre of the image (created by Point2f), to create an anti-clockwise 45 degrees, with a scaling of 0.7. Then we use the warpAffine function to bring this matrix in with input images and get a converted output image.

For the image transfer, we achieve the image transfer by changing the x-axis and y-axis of the transformation matrix, without changing its rotation and scaling. The image shift is done by adjusting the deviation of the transformation matrix on the x-axis and y-axis, not involving changes in rotation and scaling. To smooth the image, we simply modify the x-axis and y-axis deviation of the transformation matrix, without altering its rotation and scaling.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240118162002185.png)



The cv::flip() method is used to flip a 2D array. This function can flip the image vertically, horizontally or on two axes depending on the parameters.

```c++
cv::flip(src, dst, flipCode)
```

Parameter description:

- src: Input array, either image or matrix.
- dst: Output array, same size and type as src.
- flipCode: A flag that specifies how to flip the array; 0 means flip along the x axis, positive values (e.g. 1) mean flip along the y axis. Negative values (e.g. -1) mean flip along both axis.

Return value:

- It returns an array of flip images.

We use the flip function mainly to pass the input image, output image and flip along the x axis or y axis, after execution is completed to get the output image.



This section mainly introduces OpenCV's geometry transformation method, to let everyone feel the development process of opencv, learn the basic operation of image transformation. OpenCV provides a variety of geometric transformation methods, including image flip, pan, rotation, projection and perspective transformation. The geometric transformation of an image is the operation of mapping a set of image data into another set of image data by some mathematical operation, the key to which is determining the spatial mapping relationships, usually represented by transformation matrices. OpenCv provides two functions for geometric transformation, cv2.warpAffine for emulation and cv2.warpPerspective for perspective transformation, which both specify the transformation matrix, output image size, and interpolation method. Interpolation methods refer to how to fill or delete some pixel values when scaling or rotating an image, opencv provides several interpolation methods, such as nearest neighbor interpolation, bilinear interpolation, double-triple interpolation, regional interpolation, etc., which have different effects on image quality and speed.