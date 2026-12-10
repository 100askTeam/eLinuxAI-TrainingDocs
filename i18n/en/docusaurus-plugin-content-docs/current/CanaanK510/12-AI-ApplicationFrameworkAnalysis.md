---
sidebar_position: 5
---
# 5. AI application architecture

### 12.1 AI Application Data Flow Chart {#121-ai应用程序数据流框图}

![image-20231012155117172](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155117172.png)

### 12.2 Reading end-side inference model examples {#122-阅读端侧推理模型示例}

Open nncase development document address: https://canaan-docs.100ask.net/Application/AIApplicationDevelopment-Canaan/05-nncase_Developer_Guides.html

![image-20231012155157720](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155157720.png)

### 12.3 YOLOV5 Target Detection Framework Analysis {#123-yolov5目标检测程序框架解析}

![image-20231012155222724](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155222724.png)

**Note:**

1.AI works only as a drawing box and plots predictive categories.

The work is only displayed on the display screen.

### 12.4 YOLOV5 Target Detection Program Analysis - AI Work {#124-yolov5目标检测程序解析-ai工作}

**1. Create a class**

```c++
// Create a target detection class 
objectDetect od(obj_thresh, nms_thresh, net_len, {valid_width, valid_height});
```

Target detection class is a Simulator class, used to infer kmodel on PC

> Objective: Create this class to prepare memory, load the model, set the model inputs and outputs, model inference, post-processing, etc.

The following screenshots define the target detection section:

```c++
// Target detection class definition (part)
class objectDetect
{
public:
    objectDetect(float obj_thresh, float nms_thresh, int net_len, Framesize frame_size);
    void prepare_memory();
    void set_input(uint32_t index);
    void set_output();
    void load_model(char *path);
    void run();
    void get_output();
    void post_process(std::vector<BoxInfo> &result);
    ~objectDetect();
```

**2. Load Model**

```c++
od.load_model(kmodel_path);  // load kmodel（加载模型）
```

Function definition:

```c++
void objectDetect::load_model(char *path)
{
    od_model = read_binary_file<unsigned char>(path); // Read model files in the incoming address
    interp_od.load_model({ (const gsl::byte *)od_model.data(), od_model.size() }).expect("cannot load model.");
    std::cout << "============> interp_od.load_model finished!" << std::endl;
}
```

**3. Prepare memory**

```c++
Od.prepare_memory(); // memory allocation
```

Capture code from important parts of the prepare_memory definition.

```c++
virtual_addr_output = (char *)mmap(NULL, allocAlignMemOdOutput.size, PROT_READ | PROT_WRITE, MAP_SHARED, mem_map, allocAlignMemOdOutput.phyAddr);

virtual_addr_input[i] = (char *)mmap(NULL, allocAlignMemOdInput[i].size, PROT_READ | PROT_WRITE, MAP_SHARED, mem_map, allocAlignMemOdInput[i].phyAddr);
```

Code understanding: The kernel requests a piece of shared memory for use by programs, the address of which is called the virtual address. External applications that want to use this memory simply call the virtual address. The virtual address virtual_addr_input contains a pointer to shared memory.

![image-20231012155506083](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155506083.png)

**4.VideoCapture to get camera data**

```c++
mtx.lock(); //Access lock (ability to access exclusive resources)
cv::VideoCapture capture; //Create a capture class to call the camera using OpenCV
capture.open(5);//打开/dev/video5节点
// video setting
capture.set(cv::CAP_PROP_CONVERT_RGB, 0); //Do not convert captured images to RGB
capture.set(cv::CAP_PROP_FRAME_WIDTH, net_len); //Set the capture video width to model width
capture.set(cv::CAP_PROP_FRAME_HEIGHT, net_len); //Set the capture video height to model high
// RRRRRR....GGGGGGG....BBBBBB, CHW
capture.set(cv::CAP_PROP_FOURCC, V4L2_PIX_FMT_RGB24); //Get original format, convert original format to RGB24 image
mtx.unlock(); //Release lock

cv::Mat rgb24_img_for_ai(net_len, net_len, CV_8UC3, od.virtual_addr_input[0] + (net_len - valid_width) / 2 + (net_len - valid_height) / 2 * net_len);//创建Mat数据类型，用于存储图像数据，存放位置位于虚拟地址（共享内存）中
ret = capture.read(rgb24_img_for_ai); //Read video images and store image data in shared memory
```

![image-20231012155528834](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155528834.png)

**5. Finding 3 channel addresses**

```c++
//padding
uint8_t *r_addr, *g_addr, *b_addr;
g_addr = (uint8_t *)od.virtual_addr_input[0] + offset_channel;
r_addr = is_rgb ? g_addr - offset_channel : g_addr + offset_channel;
b_addr = is_rgb ? g_addr + offset_channel : g_addr - offset_channel;
```

od.virtual_addr_input&#91;0&#93; is the first address of the image data, so RGB image or BGR image, you can know the address of the middle channel G in the 3 channels

![image-20231012155551482](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155551482.png)

Knowing the address of the middle channel G in the 3-channel BGR, find the addresses of the remaining two channels, and then find the addresses of the three channels of the RGB.

![image-20231012155603431](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155603431.png)

**6. Fill in the image**

```c++
//gnne_input_width: Model width 320 gnne_valid_width: Video input width 240
if (gnne_valid_width < gnne_input_width) {	
    uint32_t padding_r = (gnne_input_width - gnne_valid_width); //Calculate the total size of the fill
    uint32_t padding_l = padding_r / 2; //Calculate the size of the left fill
    uint32_t row_offset = (gnne_input_height - gnne_valid_height) / 2; //Calculates the next offset to be filled
    padding_r -= padding_l; //Calculate the size of the right fill
    for (int row = row_offset; row < row_offset + gnne_valid_height/*30+240*/; row++) {
      uint32_t offset_l = row * gnne_input_width; //Calculate the offset value to fill the next left
      uint32_t offset_r = offset_l + gnne_valid_width + padding_l; //Calculates the offset value for the next right-hand fill
      memset(r_addr + offset_l, PADDING_R, padding_l); //Fill left R channel, fill value 114 (greyscale value), fill range
      memset(g_addr + offset_l, PADDING_G, padding_l); //Fill left G channel, fill value 114 (greyscale value), fill range
      memset(b_addr + offset_l, PADDING_B, padding_l); //Fill left B channel, fill value 114 (greyscale value), fill range
      memset(r_addr + offset_r, PADDING_R, padding_r); //Fill the right R channel, fill value 114 (greyscale value), fill range
      memset(g_addr + offset_r, PADDING_G, padding_r); //Fill the right G channel, fill value 114 (greyscale value), fill range
      memset(b_addr + offset_r, PADDING_B, padding_r); //Fill right channel B, fill value 114 (greyscale value), fill range
       }
}

```

![image-20231012155715278](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155715278.png)

The actual image is shown as follows:

![image-20231012155732820](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155732820.png)

**7.Set the input matrix**

```c++
od.set_input(0); //Set the input matrix
```

The set_input definition in the Object_detect program:

```c++
void objectDetect::set_input(uint32_t index)
{
   auto in_shape = interp_od.input_shape(0); //Set the shape of the input matrix auto input_tensor = host_runtime_tensor::create(dt_uint8, //set data type
       in_shape, //Set the shape of the tensor
	//Setting user state data (storage of input data)
       { (gsl::byte *)virtual_addr_input[index], net_len * net_len * INPUT_CHANNELS},        
	false, //Whether to copy 
       hrt::pool_shared, //Memory pool type, using shared memory pool
       allocAlignMemOdInput[index].phyAddr).expect(“cannot create input tensor”); //Physical address of shared memory
    interp_od.input_tensor(0, input_tensor).expect(“cannot set input tensor”); //Set the matrix of inputs
}

```

![image-20231012155815092](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155815092.png)

**8.Set the output matrix**

```c++
od.set_output();//设置输出矩阵
```

Set_output is defined in the Object_detect program:

```C++
void objectDetect::set_output()
{
    for (size_t i = 0; i < interp_od.outputs_size(); i++)
    {
       auto out_shape = interp_od.output_shape(i); //Set the shape of the output matrix
       auto output_tensor = host_runtime_tensor::create(dt_float32, //Set data types
           out_shape, //Set the shape of the tensor
           {(gsl::byte *)virtualAddrOdOutput[i], output_size[i]}, //Setting user state data (storage of output data)
           false, //Whether to copy 
           hrt::pool_shared, output_pa_addr[i]).expect(“cannot create output tensor”); //Physical address of shared memory
           interp_od.output_tensor(i, output_tensor).expect(“cannot set output tensor”); //Set the matrix of output
    }
}
```

![image-20231012155858016](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155858016.png)

**9. Running Model inference**

```
od.run(); //Running kmodel inference
```

Run definition in Object_detect:

```
void objectDetect::run()
{
    interp_od.run().expect("error occurred in running model"); //运行kmodel推理
}
```

![image-20231012155938420](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012155938420.png)

**Note:**

Before running the kmodel inference, we have set the storage addresses for the input matrix and output matrix, so we only need to access the storage addresses and copy them out for use.

**10. Get the inference Results**

```c++
od.get_output(); //Get the output after inference
```

Get_output is defined in the Object_detect program:

```c++
void objectDetect::get_output()
{
    output_0 = reinterpret_cast<float *>(virtualAddrOdOutput[0]);
    output_1 = reinterpret_cast<float *>(virtualAddrOdOutput[1]);
    output_2 = reinterpret_cast<float *>(virtualAddrOdOutput[2]);
}
```

**Note:** reinterpret_cast is used to convert between different types of pointers, references, and pointers and integer types that can accommodate pointers. The conversion is done by bit-by-bit copying.

![image-20231012160048382](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160048382.png)

&#42;&#42;Note:&#42;&#42; Copy the output matrix to the private member variable in the objectDetect class

**11. Post-processing**

```c++
od.post_process(result); //Post-processing
```

Get_output is defined in the Object_detect program:

```c++
void objectDetect::post_process(std::vector<BoxInfo> &result)
{
    auto boxes0 = decode_infer(output_0, net_len, 8, classes_num, frame_size, anchors_0, obj_thresh);
    result.insert(result.begin(), boxes0.begin(), boxes0.end());
    auto boxes1 = decode_infer(output_1, net_len, 16, classes_num, frame_size, anchors_1, obj_thresh);
    result.insert(result.begin(), boxes1.begin(), boxes1.end());
    auto boxes2 = decode_infer(output_2, net_len, 32, classes_num, frame_size, anchors_2, obj_thresh);
    result.insert(result.begin(), boxes2.begin(), boxes2.end());
    nms(result, nms_thresh);
}
```

The decode_infer function:

After processing, the output tensor results are converted to coordinate format and stored in a vector container.

![image-20231012160200499](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160200499.png)

```c++
std::vector<BoxInfo> decode_infer(float *data, int net_size, int stride, int num_classes, Framesize frame_size, float anchors[][2], float threshold)
{
    // Calculation of ratio and gain for scaling coordinates
    float ratiow = (float)net_size / frame_size.width;
    float ratioh = (float)net_size / frame_size.height;
    float gain = ratiow < ratioh ? ratiow : ratioh;

    // Border box after saving decoding
    std::vector<BoxInfo> result;

    // Calculating the grid size
    int grid_size = net_size / stride;
    int one_rsize = num_classes + 5;  // Each anchor has num_classes + 5 values

    // Cross-grid
    for (int shift_y = 0; shift_y < grid_size; shift_y++)
    {
        for (int shift_x = 0; shift_x < grid_size; shift_x++)
        {
            int loc = shift_x + shift_y * grid_size;

            // Cross-anchor
            for (int i = 0; i < 3; i++)
            {
                float *record = data + (loc * 3 + i) * one_rsize;
                float *cls_ptr = record + 5;

                // Cross-category
                for (int cls = 0; cls < num_classes; cls++)
                {
                    float score = (cls_ptr[cls]) * (record[4]);

                    // Checking if scores exceed threshold
                    if (score > threshold)
                    {
                        // Decode boundary box coordinates
                        cx = ((record[0]) * 2.f - 0.5f + (float)shift_x) * (float)stride;
                        cy = ((record[1]) * 2.f - 0.5f + (float)shift_y) * (float)stride;
                        w = pow((record[2]) * 2.f, 2) * anchors[i][0];
                        h = pow((record[3]) * 2.f, 2) * anchors[i][1];
                        cx -= ((net_size - frame_size.width * gain) / 2);
                        cy -= ((net_size - frame_size.height * gain) / 2);
                        cx /= gain;
                        cy /= gain;
                        w /= gain;
                        h /= gain;

                        // Create BoxInfo structure and add it to the result vector
                        BoxInfo box;
                        box.x1 = std::max(0, std::min(frame_size.width, int(cx - w / 2.f)));
                        box.y1 = std::max(0, std::min(frame_size.height, int(cy - h / 2.f)));
                        box.x2 = std::max(0, std::min(frame_size.width, int(cx + w / 2.f)));
                        box.y2 = std::max(0, std::min(frame_size.height, int(cy + h / 2.f)));
                        box.score = score;
                        box.label = cls;
                        result.push_back(box);
                    }
                }
            }
        }
    }

    // Returns the boundary box vector after decoding
    return result;
}
```

nms function:

Remove redundant forecast boxes after model projections and retain the best results.

![image-20231012160207101](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160207101.png)

**12. Category Name Cleanup**

```C++
/****fixed operation for display clear****/
/****Fixed operation of display screen cleaning ****/
cv::Mat img_argb;
uint64_t index;
{
    buf_mgt_writer_get(&buf_mgt, (void **)&index); //Ability to obtain DRM write data
    ScopedTiming st("display clear", enable_profile);
    struct drm_buffer *fbuf_argb = &drm_dev.drm_bufs_argb[index];
    img_argb = cv::Mat(screen_height, screen_width, CV_8UC4, (uint8_t *)fbuf_argb->map); //Exporting images to map

    for (uint32_t cc = 0; cc < points_to_clear[index].size(); cc++)
    {          
        cv::putText(img_argb, strs_to_clear[index][cc], points_to_clear[index][cc], cv::FONT_HERSHEY_COMPLEX, 1.5, cv::Scalar(0, 0, 0, 0), 1, 8, 0); //Category name of the forecast Cleaned for black
    }
}
```

As shown in the following figure: Clear the category name on the display screen to black

![image-20231012160248794](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160248794.png)

**13. Drawing a Rectangle Box**

```c++
  for (auto r : result){
    if (obj_cnt < 32){
	struct vo_draw_frame frame; //Create images with boxes and annotations
	frame.crtc_id = drm_dev.crtc_id; 
	frame.draw_en = 1; //Whether drawing
	frame.frame_num = obj_cnt; //Number of drawings
	int x1 = r.x2 * screen_width / valid_width;
	int x0 = r.x1 * screen_width / valid_width;
	int y0 = r.y1 * screen_height / valid_height;
	int y1 = r.y2 * screen_height / valid_height;
	x1 = std::max(0, std::min(x1, (int)screen_width)); //If x1 exceeds screen width, screen width is taken
	x0 = std::max(0, std::min(x0, (int)screen_width)); //If x0 exceeds screen width, screen width is taken
	y0 = std::max(0, std::min(y0, (int)screen_height)); //If y0 exceeds the screen width, then the screen height
	y1 = std::max(0, std::min(y1, (int)screen_height)); //If y1 exceeds the screen width, then the screen height
	frame.line_x_start = x0; //Set the start point of the x-axis
	frame.line_x_end = x1; //Set the endpoint of the x axis
	frame.line_y_start = y0; //Set the start point of the y-axis
	frame.line_y_end = y1; //draw_frame(&frame); // draw a rectangle box
	cv::Point origin;
	origin.x = (int)(r.x1 * screen_width / valid_width); //Drawing x coordinates to display label values
	origin.y = (int)(r.y1 * screen_height / valid_height + 10); //Drawing y coordinates to display label values
	//Get label values from the result container
	std::string text = od.labels[r.label] + “:” + std::to_string(round(r.score * 100) / 100.0).substr(0,4);
 	//Draw label values at specified coordinates
	cv::putText(img_argb, text, origin, cv::FONT_HERSHEY_COMPLEX, 1.5, cv::Scalar(0, 0, 255, 255), 1, 8, 0);
	points_to_clear[index].push_back(origin); //Add coordinate values to empty container
	strs_to_clear[index].push_back(text); //Add label values to empty containers
```

Drawing the forecast box and the forecast category and forecast probability and outputting them to the display screen.

![image-20231012160326697](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160326697.png)

**14. Screen Cleaning and Camera Release**

```c++
	/****Operating the display screen cleaning ****/
for (uint32_t i = obj_cnt; i < 32; i++) {
                struct vo_draw_frame frame;
                frame.crtc_id = drm_dev.crtc_id;
                frame.draw_en = 0;
                frame.frame_num = i;
                draw_frame(&frame);
            }
        }
        frame_cnt += 1;
        buf_mgt_writer_put(&buf_mgt, (void *)index);
    }

    /****fixed operation for capture release and display clear****/
    /****Fixed camera captures release and displays removal operation****/
    printf("%s ==========release \n", __func__);
    mtx.lock(); //Get Lock
    capture.release(); // Freeing up camera resources
    mtx.unlock(); //Release lock
    for(uint32_t i = 0; i < 32; i++)
    {
        struct vo_draw_frame frame;
        frame.crtc_id = drm_dev.crtc_id;
        frame.draw_en = 0;
        frame.frame_num = i;
        draw_frame(&frame);
    }
}
```

![image-20231012160455292](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160455292.png)

The flowchart of AI work is shown below:

![image-20231012160526570](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160526570.png)

### 12.5 YOLOV5 Target Detection Program Analysis - display_work {#125-yolov5目标检测程序解析--display_work}

Using V4L2, open the specified camera device node and call the DRM output display function to display the video stream buffer on the display screen

```c++
    mtx.lock(); //Get Lock
    vdev = v4l2_open(dev_info[0].video_name[1]); //Open the specified camera device node using v4l2
    if (vdev == NULL) {
        printf("error: unable to open video capture device %s\n",
            dev_info[0].video_name[1]);
        mtx.unlock();
        goto display_cleanup;
    }
    memset(&format, 0, sizeof format);
    format.pixelformat = dev_info[0].video_out_format[1] ? V4L2_PIX_FMT_NV12 : V4L2_PIX_FMT_NV16; //Set video output format
    format.width = dev_info[0].video_width[1]; //Set video width
    format.height = dev_info[0].video_height[1]; //Set the video height
    ret = v4l2_set_format(vdev, &format); //Set Frame Format
    if (ret < 0)
    {
        printf("%s:v4l2_set_format error\n",__func__);
        mtx.unlock();
        goto display_cleanup;
    }
    ret = v4l2_alloc_buffers(vdev, V4L2_MEMORY_USERPTR, DRM_BUFFERS_COUNT); //Application frame buffer
    if (ret < 0)
    {
        printf("%s:v4l2_alloc_buffers error\n",__func__);
        mtx.unlock();
        goto display_cleanup;
    }
    FD_ZERO(&fds); //Cleaning the file handles saved in memory
    FD_SET(vdev->fd, &fds); //Used to add a given file descriptor to a collection
    for (i = 0; i < vdev->nbufs; ++i) {
        buffer.index = i;
        fbuf_yuv = &drm_dev.drm_bufs[buffer.index];
        buffer.mem = fbuf_yuv->map;
        buffer.size = fbuf_yuv->size;
        ret = v4l2_queue_buffer(vdev, &buffer); //Buffer in the team
        if (ret < 0) {
            printf("error: unable to queue buffer %u\n", i);
            mtx.unlock();
            goto display_cleanup;
        }   
    }
    ret = v4l2_stream_on(vdev); //Turn on video streaming
    if (ret < 0) {
        printf("%s error: failed to start video stream: %s (%d)\n", __func__,
            strerror(-ret), ret);
        mtx.unlock();
        goto display_cleanup;
    }
    mtx.unlock();
    while(quit.load()) {
        struct timeval timeout;
        fd_set rfds;
        timeout.tv_sec = SELECT_TIMEOUT / 1000;
        timeout.tv_usec = (SELECT_TIMEOUT % 1000) * 1000;
        rfds = fds;
        ret = select(vdev->fd + 1, &rfds, NULL, NULL, &timeout); //Timer function, determining whether to obtain video timeout
        if (ret < 0) {
            if (errno == EINTR)
                continue;
            printf("error: select failed with %d\n", errno);
            goto display_cleanup;
        }
        if (ret == 0) {
            printf("error: select timeout\n");
            goto display_cleanup;
        }
        process_ds0_image(vdev, format.width, format.height); //Use DRM framework to display video device data on display screen
    }
display_cleanup:
    mtx.lock(); //Get Lock
    video_stop(vdev); //Turn off video stream
    video_cleanup(vdev); //Turn off memory blocks related to memory mapping and turn off video devices
    mtx.unlock(); //Release lock
}
```

### 12.6 YOLOV5 Target Detection Program Analysis - DRM Display Functionprocess_ds0_image {#126-yolov5目标检测程序解析--drm显示函数process_ds0_image}

```c++
static int process_ds0_image(struct v4l2_device *vdev, unsigned int width, unsigned int height)
{
	// Declare a structure used to store video buffer information
	struct v4l2_video_buffer buffer;
    int ret;
    // Declares a static structure to store the video buffer information of the previous frame
    static struct v4l2_video_buffer old_buffer;
    // Screen initialization mark, used to identify whether the screen has been initialized
    static int screen_init_flag = 0;
    mtx.lock(); //Get Lock
    ret = v4l2_dequeue_buffer(vdev, &buffer); //Puts data back into the cache queue (out of queue) and gets to the video buf
    if (ret < 0) {
        printf("error: unable to dequeue buffer: %s (%d)\n",
            strerror(-ret), ret);
        mtx.unlock(); //Release lock
        return ret;
    }
    mtx.unlock(); //Release lock
    
    // Print warning message and skip processing of current frame if video buffer error
    if (buffer.error) {
        printf("warning: error in dequeued buffer, skipping\n");
        return 0;
    }
    fbuf_yuv = &drm_dev.drm_bufs[buffer.index]; // Get video buffer information for the current frame
    
    // If the screen has been initialized
    if (screen_init_flag) {
        if (drm_dev.req)
            drm_wait_vsync(); //Waiting for display time to complete before new data can be uploaded
        uint64_t index;
        if (buf_mgt_display_get(&buf_mgt, (void **)&index) != 0) //Get DRM display capability
            index = 0;
        
        //Get information for another display buffer
        struct drm_buffer *fbuf_argb = &drm_dev.drm_bufs_argb[index];
        
        //Set up flat display
        if (drm_dmabuf_set_plane(fbuf_yuv, fbuf_argb)) //Pass video buff to DRM display buff
	{
            std::cerr << "Flush fail \n";
            return 1;
        }
    }
    // If the screen has been initialized
    if(screen_init_flag) {
        fbuf_yuv = &drm_dev.drm_bufs[old_buffer.index]; // Get video buffer information for the previous frame
        old_buffer.mem = fbuf_yuv->map; // Updates the video buffer information of the previous frame to the old_buffer structure
        old_buffer.size = fbuf_yuv->size; //Get the size of the buf displayed by drm
        //Thread security with mutual exclusion locks
        mtx.lock();
        ret = v4l2_queue_buffer(vdev, &old_buffer); //Read data from cache (inline)
        if (ret < 0) {
            printf("error: unable to requeue buffer: %s (%d)\n",
                strerror(-ret), ret);
            mtx.unlock();
            return ret;
        }
        mtx.unlock();
    }
    else {
        screen_init_flag = 1;
    }

old_buffer = buffer; //The data of the buffer is assigned to the old buffer

return 0;
}
```

![image-20231012160852281](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012160852281.png)

Note: old_buffer is a static variable that stores the previous buffer.



DRM display process is as follows:

1.Buffer gets new V4l2 data and passes it to DRM to display.

The DRM is used to store the data in the buffers, and the DRM is used to display the data in the buffers.

3.old_buffer stores the data and address of the previous buffer, and because it needs to wait for DRM to read and display, it waits for the next round before queuing to return the buffer to the drive