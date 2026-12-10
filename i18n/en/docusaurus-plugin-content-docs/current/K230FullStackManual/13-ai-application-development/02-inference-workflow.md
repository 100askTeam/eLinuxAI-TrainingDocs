---
sidebar_position: 2
title: "How embedded AI inference works"
description: "K230 AI - inference Process Theory for Embedded AI"
toc_max_heading_level: 3
---

# How embedded AI inference works

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

## Typical AI development process {#常规ai开发流程}

The AI development process can be divided into two aspects: training iterations and deployment on-line:

1.  Training iteration, starting with the selection of specific data sets, model structures, loss functions and evaluation indicators, through continuous optimization of model parameters, aims to achieve results as close as possible to or exceeding SOTA.
2.  Deployment on-line, the process of inference trained models to operate in a specific environment, focuses more on deployment scenarios, deployment methods, throughput and latency.

AI models are usually trained through deep learning frameworks such as PyTorch, TensorFlow, and Paddle, but there are two problems with using training models directly: direct inference through these models requires reliance on the training frameworks, which is complex to use; different hardware may have different bottom-level optimization of operators, and the same model may not be efficient running on different hardware, especially for online scenarios that require strict delay; thus, after years of exploration by industry and academia, there is a mainstream flowline for AI development.

![K230 Embedded AI Full Stack Development Guide - 157](../../../../../../docs/K230FullStackManual/images/image-157.png)

This flowline addresses two major problems in model deployment: by using intermediate representations that link deep learning frameworks and inference engines, developers do not have to worry about how to run each complex framework in a new environment; and by optimizing the network structure of the intermediate representations and the inference engines' bottom-level optimization of the computations, the model's computational efficiency is significantly increased.

## AI development process based on K230 {#基于k230的ai开发流程}

**![K230 Embedded AI Full Stack Development Guide - 158](../../../../../../docs/K230FullStackManual/images/image-158.png)**

The AI development process based on K230 is similar to mainstream AI development processes, also training before deployment. During training, developers can use common deep learning frameworks such as Python, TensorFlow, and Paddle to define network structures and train to determine parameters in the network. Afterwards, the structure and parameters of the model are converted into an intermediate representation that only describes the network structure, such as onx or tflite, and some network-specific optimization is done on the intermediate representation. Finally, the intermediate expressions are converted to a specific file format (kmodel) and the model is run efficiently on the K230 hardware platform using the K230-oriented inference engine (K230Runtime).

We believe that everyone is familiar with the training process, so this article focuses on the deployment process. [Face detection](https://github.com/biubug6/Pytorch_Retinaface)、[Face recognition](https://github.com/Xiaoccer/MobileFaceNet_Pytorch)(The meaning of both will be explained in detail later) Both open source repositories provide trained models based on Python; therefore, this paper describes the deployment of AI models on K230 using Python models as an example.

![K230 Embedded AI Full Stack Development Guide - 159](../../../../../../docs/K230FullStackManual/images/image-159.png)

For Python models, from training to deployment on K230, there are three file formats:pth/ckpt-&#62;onnx-&#62;kmodel, every time we convert to a new file format, we need to verify the correctness of the model conversion to ensure successful deployment.

1.  The Python model has been trained and we will use the pth inference script to verify its correctness;
2.  Verificationpth/ckptIf no problem, move on to nnx;
3.  After converting onnx, validate the correctness of the onnx model using ONNXRuntime, a process similar to Python &apos; s inference process, including loading onnx, reading image/video stream, preprocessing image/video frame, onnx run, postprocessing, displaying results;
4.  Verify that onnx is not in trouble and convert it to kmodel;
5.  K230Runtime is used at this time to verify the validity of kmodel, and the authentication process is similar to the ONNXRuntime inference process, including loading kmodel, reading image/video stream, image/video frame pre-processing, kmodel run, reprocessing, displaying results;
6.  The kmodel inference process is correct, and our AI model can be successfully deployed.
7.  The PyTorch model has three stages from training to deployment on the K230:pth/ckptAuthentication (usually validated), onx authentication (using ONNXRuntime), and finally kmodel authentication (using K230Runtime).

Each stage requires ensuring the model's correctness to ensure successful deployment. The validation process includes loading the model, processing input data, running inference, processing output results, and finally ensuring successful deployment of the AI model on the K230.

## AI inference Processes Based on k230 {#基于k230的ai推理流程}

1.  **Full process analysis of AI inference**

This chapter introduces the complete process of K230 AI inference, and gives you a general impression of the AI inference process based on K230, which includes video acquisition, image preprocessing, model inference, postprocessing, display, etc.

Video input: VI (Video Input), video capture

Video output: VO (Video Output), display

K230 AI inference based on OpenCV(C++) is briefly introduced, video capture, image preprocessing (OpenCV), model inference, postprocessing, display, etc. processes implemented using C++ language.

**1.1 Video capture**

Video capture: (video input, VI) is related to the camera, this subsection briefly describes the entire process of camera setup, camera start-up, frame data from camera, camera stop based on C++.

1.  **Set Camera Properties**：

Set sensor two-way output;

One-way output for display, output size set to 1080p, image format PIXEL&#92;_FORMAT&#92;_YVU&#92;_PLANAR&#92;_420, directly linked to vo;

The other output is for AI computations, output size 720p, image format PIXEL&#92;_FORMAT&#92;_BGR&#92;_888&#92;_PLANAR (actually rgb, chw, uint8);

&#42;&#42; Note: &#42;&#42; The output size of the display screen is based on actual use.

**Create sensor output cache (VB)**: for storage of camera dual output

```text
//vi_vo.h/***************************unfixed: Different AI Demo may need to be modified***********************/#define SENSOR_CHANNEL (3)     // 通道数#define SENSOR_HEIGHT (720)    // sensor ch1输出高度，AI输入#define SENSOR_WIDTH (1280)    // sensor ch1输出宽度，AI输入#define ISP_CHN0_WIDTH  (1920) // sensor ch0输出宽度，vo#define ISP_CHN0_HEIGHT (1080) // sensor ch0输出高度，vo/*****************************************************************************/​/***************************fixed：无需修改***********************************/memset(&config, 0, sizeof(config));config.max_pool_cnt = 64;//VB for YUV420SP outputconfig.comm_pool[0].blk_cnt = 5;config.comm_pool[0].mode = VB_REMAP_MODE_NOCACHE;config.comm_pool[0].blk_size = VICAP_ALIGN_UP((ISP_CHN0_WIDTH * ISP_CHN0_HEIGHT * 3 / 2), VICAP_ALIGN_1K);​//VB for RGB888 outputconfig.comm_pool[1].blk_cnt = 5;config.comm_pool[1].mode = VB_REMAP_MODE_NOCACHE;config.comm_pool[1].blk_size = VICAP_ALIGN_UP((SENSOR_HEIGHT * SENSOR_WIDTH * 3 ), VICAP_ALIGN_1K);​ret = kd_mpi_vb_set_config(&config);if (ret) {    printf("vb_set_config failed ret:%d\n", ret);    return ret;}/*****************************************************************************/
```

**Set Camera Properties**: Set sensor&#92;_type; usually no camera change, no modification.

```text
//vi_vo.h/***************************fixed: no modification required*****************************/vicap_dev = VICAP_DEV_ID_0;ret = kd_mpi_vicap_get_sensor_info(sensor_type, &sensor_info);if (ret) {    printf("sample_vicap, the sensor type not supported!\n");    return ret;}......dev_attr.cpature_frame = 0;memcpy(&dev_attr.sensor_info, &sensor_info, sizeof(k_vicap_sensor_info));ret = kd_mpi_vicap_set_dev_attr(vicap_dev, dev_attr);if (ret) {    printf("sample_vicap, kd_mpi_vicap_set_dev_attr failed.\n");    return ret;}/*****************************************************************************/
```

&#42;&#42;Set camera channel 0 property:&#42;&#42; Set camera channel 0 resolution to 1080p, format as PIXEL&#92;_FORMAT&#92;_YVU&#92;_PLANAR&#92;_420; and bind camera channel 0 to display; usually only need to pay attention to chn&#92;_attr.out&#92;_win.width, chn&#92;_attr.out&#92;_win.height, chn&#92;_attr.pix&#92;_format, no other modifications.

```text
//vi_vo.h/***************************unfixed: Different AI Demo may need to be modified***********************/#define ISP_CHN0_WIDTH  (1920) // sensor ch0输出宽度，vo#define ISP_CHN0_HEIGHT (1080) // sensor ch0输出高度，vo/*****************************************************************************//***************************unfixed：不同AI Demo可能需要修改******************///set chn0 output yuv420sp......chn_attr.out_win.width = ISP_CHN0_WIDTH;chn_attr.out_win.height = ISP_CHN0_HEIGHT;......chn_attr.chn_enable = K_TRUE;chn_attr.pix_format = PIXEL_FORMAT_YVU_PLANAR_420;/*****************************************************************************/ ....../***************************fixed：无需修改***********************************/chn_attr.buffer_num = VICAP_MAX_FRAME_COUNT;        //at least 3 buffers for ispchn_attr.buffer_size = config.comm_pool[0].blk_size;vicap_chn = VICAP_CHN_ID_0;printf("sample_vicap ...kd_mpi_vicap_set_chn_attr, buffer_size[%d]\n", chn_attr.buffer_size);ret = kd_mpi_vicap_set_chn_attr(vicap_dev, vicap_chn, chn_attr);if (ret) {    printf("sample_vicap, kd_mpi_vicap_set_chn_attr failed.\n");    return ret;}//bind vicap chn 0 to vovicap_mpp_chn.mod_id = K_ID_VI;vicap_mpp_chn.dev_id = vicap_dev;vicap_mpp_chn.chn_id = vicap_chn;vo_mpp_chn.mod_id = K_ID_VO;vo_mpp_chn.dev_id = K_VO_DISPLAY_DEV_ID;vo_mpp_chn.chn_id = K_VO_DISPLAY_CHN_ID1;sample_vicap_bind_vo(vicap_mpp_chn, vo_mpp_chn);printf("sample_vicap ...dwc_dsi_init\n");/*****************************************************************************/
```

&#42;&#42; Set camera channel 1 property: &#42;&#42; Set channel 1 resolution to 720p, format PIXEL&#92;_FORMAT&#92;_BGR&#92;_888&#92;_PLANAR.

```text
//vi_vo.h/***************************unfixed: Different AI Demo may need to be modified***********************/#define SENSOR_CHANNEL (3)     // 通道数#define SENSOR_HEIGHT (720)    // sensor ch1输出高度，AI输入#define SENSOR_WIDTH (1280)    // sensor ch1输出宽度，AI输入/*****************************************************************************/....../***************************unfixed：不同AI Demo可能需要修改******************///set chn1 output rgb888p....chn_attr.out_win.width = SENSOR_WIDTH ;chn_attr.out_win.height = SENSOR_HEIGHT;......chn_attr.chn_enable = K_TRUE;chn_attr.pix_format = PIXEL_FORMAT_BGR_888_PLANAR;/*****************************************************************************/ /***************************fixed：无需修改***********************************/chn_attr.buffer_num = VICAP_MAX_FRAME_COUNT;//at least 3 buffers for ispchn_attr.buffer_size = config.comm_pool[1].blk_size;printf("sample_vicap ...kd_mpi_vicap_set_chn_attr, buffer_size[%d]\n", chn_attr.buffer_size);ret = kd_mpi_vicap_set_chn_attr(vicap_dev, VICAP_CHN_ID_1, chn_attr);if (ret) {    printf("sample_vicap, kd_mpi_vicap_set_chn_attr failed.\n");    return ret;}/*****************************************************************************/
```

**Set up initialization and start the camera:**

```text
//vi_vo.h/***************************fixed: no modification required*****************************/ret = kd_mpi_vicap_init(vicap_dev);if (ret) {    printf("sample_vicap, kd_mpi_vicap_init failed.\n");    // goto err_exit;}printf("sample_vicap ...kd_mpi_vicap_start_stream\n");ret = kd_mpi_vicap_start_stream(vicap_dev);if (ret) {    printf("sample_vicap, kd_mpi_vicap_init failed.\n");    // goto err_exit;}/*****************************************************************************/
```

**Examples of use**：

```text
//main.ccvivcap_start();
```

1.  **Get Camera Images**：

**Camera data temporary address**: Creates a vadr, which temporarily stores the latest camera data, and is the same size as camera channel 1.

```text
// main.cc/***************************fixed: no modification required*****************************/// alloc memory for sensorsize_t paddr = 0;void *vaddr = nullptr;size_t size = SENSOR_CHANNEL * SENSOR_HEIGHT * SENSOR_WIDTH;int ret = kd_mpi_sys_mmz_alloc_cached(&paddr, &vaddr, "allocate", "anonymous", size);if (ret){    std::cerr << "physical_memory_block::allocate failed: ret = " << ret << ", errno = " << strerror(errno) << std::endl;    std::abort();}/*****************************************************************************/
```

**Read the latest frame**：

dump: Reads a frame of the image from the camera channel 1, i.e. dump a frame of data from VB to dump&#92;_info

Map: maps dump&#92;_info to the DDR address (physical address) to the current system address (virtual address) for access

Convert cv::Mat: Convert camera data to cv::Mat, sensor (rgb, chw)-&#62;cv::Mat (bgr, hwc); it is not necessary to convert camera data to cv::Mat, this is just to explain in a familiar way (cv::Mat).

```text
//vi_vo.h/***************************fixed: no modification required*****************************///VB for RGB888 outputconfig.comm_pool[1].blk_cnt = 5;config.comm_pool[1].mode = VB_REMAP_MODE_NOCACHE;config.comm_pool[1].blk_size = VICAP_ALIGN_UP((SENSOR_HEIGHT * SENSOR_WIDTH * 3 ), VICAP_ALIGN_1K);/*****************************************************************************///main.ccwhile (!isp_stop){    cv::Mat ori_img;    //sensor to cv::Mat    {        /***************************fixed：无需修改***********************************/        //从摄像头通道1读取一帧图像,即从VB中dump一帧数据到dump_info        memset(&dump_info, 0 , sizeof(k_video_frame_info));        ret = kd_mpi_vicap_dump_frame(vicap_dev, VICAP_CHN_ID_1, VICAP_DUMP_YUV, &dump_info, 1000);        if (ret) {            printf("sample_vicap...kd_mpi_vicap_dump_frame failed.\n");            continue;        }        //将dump_info对应DDR地址（物理地址）映射到当前系统（虚拟地址）进行访问        //vbvaddr是实时改变的，因此我们最好把最新数据拷贝到【固定地址】vaddr，以便其它部分进行访问        auto vbvaddr = kd_mpi_sys_mmap_cached(dump_info.v_frame.phys_addr[0], size);        memcpy(vaddr, (void *)vbvaddr, SENSOR_HEIGHT * SENSOR_WIDTH * 3);         kd_mpi_sys_munmap(vbvaddr, size);        /*****************************************************************************/                //将摄像头数据转换为为cv::Mat,sensor（rgb,chw）->cv::Mat（bgr，hwc）        cv::Mat image_r = cv::Mat(SENSOR_HEIGHT,SENSOR_WIDTH, CV_8UC1, vaddr);        cv::Mat image_g = cv::Mat(SENSOR_HEIGHT,SENSOR_WIDTH, CV_8UC1, vaddr+SENSOR_HEIGHT*SENSOR_WIDTH);        cv::Mat image_b = cv::Mat(SENSOR_HEIGHT,SENSOR_WIDTH, CV_8UC1, vaddr+2*SENSOR_HEIGHT*SENSOR_WIDTH);        std::vector<cv::Mat> color_vec(3);        color_vec.clear();        color_vec.push_back(image_b);        color_vec.push_back(image_g);        color_vec.push_back(image_r);        cv::merge(color_vec, ori_img);    }    //使用当前帧数据    ......    ......    {        /***************************fixed：无需修改***********************************/        // 释放sensor当前帧        ret = kd_mpi_vicap_dump_release(vicap_dev, VICAP_CHN_ID_1, &dump_info);        if (ret) {            printf("sample_vicap...kd_mpi_vicap_dump_release failed.\n");        }        /*****************************************************************************/    }}
```

1.  **Stop the camera.**：

```text
//vi_vo.h/***************************fixed: no modification required*****************************/int vivcap_stop(){    // 摄像头停止    printf("sample_vicap ...kd_mpi_vicap_stop_stream\n");    int ret = kd_mpi_vicap_stop_stream(vicap_dev);    if (ret) {        printf("sample_vicap, kd_mpi_vicap_init failed.\n");        return ret;    }​    // 摄像头资源释放    ret = kd_mpi_vicap_deinit(vicap_dev);    if (ret) {        printf("sample_vicap, kd_mpi_vicap_deinit failed.\n");        return ret;    }​    kd_mpi_vo_disable_video_layer(K_VO_LAYER1);​    vicap_mpp_chn.mod_id = K_ID_VI;    vicap_mpp_chn.dev_id = vicap_dev;    vicap_mpp_chn.chn_id = vicap_chn;​    vo_mpp_chn.mod_id = K_ID_VO;    vo_mpp_chn.dev_id = K_VO_DISPLAY_DEV_ID;    vo_mpp_chn.chn_id = K_VO_DISPLAY_CHN_ID1;​    // vi vo解绑    sample_vicap_unbind_vo(vicap_mpp_chn, vo_mpp_chn);​    /*Allow one frame time for the VO to release the VB block*/    k_u32 display_ms = 1000 / 33;    usleep(1000 * display_ms);​    // 退出vb    ret = kd_mpi_vb_exit();    if (ret) {        printf("sample_vicap, kd_mpi_vb_exit failed.\n");        return ret;    }​    return 0;}/*****************************************************************************/
只需在main.cc中调用：
//main.ccvivcap_start();......vivcap_stop();
```

**1.2 Pre-treatment**

Resizes the current frame data.

```text
//main.ccwhile (!isp_stop){    cv::Mat ori_img;        //ori：uint8,chw,rgb    //sensor to cv::Mat    {        ......    }    /***************************unfixed: Different AI Demo may need to be modified******************/    // pre_process，cv::Mat((1280,720),bgr,hwc)->kmodel((224,224),rgb,hwc)    cv::Mat pre_process_img;    {        cv::Mat rgb_img;        cv::cvtColor(ori_img, rgb_img, cv::COLOR_BGR2RGB);        cv::resize(rgb_img, pre_process_img, cv::Size(kmodel_input_width, kmodel_input_height), cv::INTER_LINEAR);    }    /*****************************************************************************/​    //已在ai_base.cc中给出通用实现    /***************************fixed：无需修改***********************************/    // set kmodel input    {        runtime_tensor tensor0 = kmodel_interp.input_tensor(0).expect("cannot get input tensor");        auto in_buf = tensor0.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();        memcpy(reinterpret_cast<unsigned char *>(in_buf.data()), pre_process_img.data,sizeof(uint8_t)* kmodel_input_height * kmodel_input_width * 3);        hrt::sync(tensor0, sync_op_t::sync_write_back, true).expect("sync write_back failed");    }    /*****************************************************************************/     ......}
```

**1.3 Model inference**

After setting the model inputs, perform model inference and obtain model inference results.

```text
//main.ccstring kmodel_path = argv[1];cout<<kmodel_path<<endl;float cls_thresh=0.5;//已在ai_base.cc中给出通用实现，并且将在第6章给出开源代码/***************************fixed: no modification required*****************************/// kmodel解释器，从kmodel文件构建，负责模型的加载、输入输出设置和推理interpreter kmodel_interp;        // load modelstd::ifstream ifs(kmodel_path, std::ios::binary);kmodel_interp.load_model(ifs).expect("Invalid kmodel");// inputs initfor (size_t i = 0; i < kmodel_interp.inputs_size(); i++){    auto desc = kmodel_interp.input_desc(i);    auto shape = kmodel_interp.input_shape(i);    auto tensor = host_runtime_tensor::create(desc.datatype, shape, hrt::pool_shared).expect("cannot create input tensor");    kmodel_interp.input_tensor(i, tensor).expect("cannot set input tensor");} auto shape0 = kmodel_interp.input_shape(0);      //nhwcint kmodel_input_height = shape0[1];int kmodel_input_width = shape0[2];// outputs initfor (size_t i = 0; i < kmodel_interp.outputs_size(); i++){    auto desc = kmodel_interp.output_desc(i);    auto shape = kmodel_interp.output_shape(i);    auto tensor = host_runtime_tensor::create(desc.datatype, shape, hrt::pool_shared).expect("cannot create output tensor");    kmodel_interp.output_tensor(i, tensor).expect("cannot set output tensor");}/*****************************************************************************/     while (!isp_stop){    cv::Mat ori_img;    //sensor to cv::Mat    {        ......    }    // pre_process    cv::Mat pre_process_img;    {        ......    }    // set kmodel input    {        ......    }    //已在ai_base.cc中给出通用实现，并且将在第6章给出开源代码    /***************************fixed：无需修改***********************************/    // kmodel run    kmodel_interp.run().expect("error occurred in running model");    // get kmodel output    vector<float *> k_outputs;    {        for (int i = 0; i < kmodel_interp.outputs_size(); i++)        {            auto out = kmodel_interp.output_tensor(i).expect("cannot get output tensor");            auto buf = out.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_read).unwrap().buffer();            float *p_out = reinterpret_cast<float *>(buf.data());            k_outputs.push_back(p_out);        }    }    /*****************************************************************************/}
```

**1.4. Post-processing**

The model results are post-processed and the results are placed in the results.

```text
//main.ccvector<cls_res> results;while (!isp_stop){    cv::Mat ori_img;    //sensor to cv::Mat    {        ......    }    // pre_process    cv::Mat pre_process_img;    {        ......    }    // set kmodel input    {        ......    }    // kmodel run    ......    // get kmodel output    vector<float *> k_outputs;    {        ......    }    //post process    results.clear();    {        /***************************unfixed: Different AI Demo may need to be modified******************/        float* output0 = k_outputs[0];        //softmax        float sum = 0.0;        for (int i = 0; i < labels.size(); i++){            sum += exp(output0[i]);        }        int max_index;        for (int i = 0; i < labels.size(); i++)        {            output0[i] = exp(output0[i]) / sum;        }        max_index = std::max_element(output0,output0+labels.size()) - output0;         cls_res b;        if (output0[max_index] >= cls_thresh)        {            b.label = labels[max_index];            b.score = output0[max_index];            results.push_back(b);        }        /*****************************************************************************/       }}
```

**1.5 Display**

Display (video output, VO) is related to display, this subsection briefly describes the display setup based on c++, display overlays the whole process;

Display settings: set display size, format

Display overlay: display consists of two layers, the lower layer (original image layer) directly displays the camera output, the upper layer (osd layer) is used for painting boxes, pixels, writing text, etc.

1.  **Display Settings**: Set display size, format.

```text
//vi_vo.h/***************************fixed: no modification required*****************************/static k_s32 sample_connector_init(void){    ......    k_connector_type connector_type = LT9611_MIPI_4LAN_1920X1080_30FPS;    ......}static k_s32 vo_layer_vdss_bind_vo_config(void){    ......    sample_connector_init();    // config lyaer    info.act_size.width = ISP_CHN0_WIDTH;//ISP_CHN0_HEIGHT;//1080;//640;//1080;    info.act_size.height = ISP_CHN0_HEIGHT;//ISP_CHN0_WIDTH;//1920;//480;//1920;    info.format = PIXEL_FORMAT_YVU_PLANAR_420;    ......}/*****************************************************************************/ 
```

1.  **Display overlay**: Because the camera and display channel are bound, we cannot operate vo directly, so we display it in an overlapping way.

**Original graph layer**: Since the camera (vi) channel 0 is bound to the channel 1 displaying (vo); as the camera is started, data from the camera channel 0 will automatically flow to the vo channel 1.

```text
//vi_vo.h....../***************************fixed: no modification required*****************************///bind vicap chn 0 to vovicap_mpp_chn.mod_id = K_ID_VI;vicap_mpp_chn.dev_id = vicap_dev;vicap_mpp_chn.chn_id = vicap_chn;vo_mpp_chn.mod_id = K_ID_VO;vo_mpp_chn.dev_id = K_VO_DISPLAY_DEV_ID;vo_mpp_chn.chn_id = K_VO_DISPLAY_CHN_ID1;sample_vicap_bind_vo(vicap_mpp_chn, vo_mpp_chn);printf("sample_vicap ...dwc_dsi_init\n");/*****************************************************************************/ ......
```

**OSD layer** The :cv::Mat is a program that allows you to create a text file with the name of your choice.

```text
// vi_vo.h#define osd_id                              K_VO_OSD3/***************************unfixed: Different AI Demo may need to be modified******************/#define ISP_CHN0_WIDTH                      (1920) // sensor ch0输出宽度，vo#define ISP_CHN0_HEIGHT                     (1080) // sensor ch0输出高度，vo#define osd_width                           (1920)#define osd_height                          (1080)/*****************************************************************************/...../***************************fixed：无需修改***********************************/k_vb_blk_handle vo_insert_frame(k_video_frame_info *vf_info, void **pic_vaddr){    k_u64 phys_addr = 0;    k_u32 *virt_addr;    k_vb_blk_handle handle;    k_s32 size;    if (vf_info == NULL)        return K_FALSE;    if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_ABGR_8888 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_ARGB_8888)        size = vf_info->v_frame.height * vf_info->v_frame.width * 4;    else if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_RGB_565 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_BGR_565)        size = vf_info->v_frame.height * vf_info->v_frame.width * 2;    else if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_ABGR_4444 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_ARGB_4444)        size = vf_info->v_frame.height * vf_info->v_frame.width * 2;    else if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_RGB_888 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_BGR_888)        size = vf_info->v_frame.height * vf_info->v_frame.width * 3;    else if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_ARGB_1555 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_ABGR_1555)        size = vf_info->v_frame.height * vf_info->v_frame.width * 2;    else if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_YVU_PLANAR_420)        size = vf_info->v_frame.height * vf_info->v_frame.width * 3 / 2;    size = size + 4096;         // 强制4K ，后边得删了    printf("vb block size is %x \n", size);    handle = kd_mpi_vb_get_block(g_pool_id, size, NULL);    if (handle == VB_INVALID_HANDLE)    {        printf("%s get vb block error\n", __func__);        return K_FAILED;    }    phys_addr = kd_mpi_vb_handle_to_phyaddr(handle);    if (phys_addr == 0)    {        printf("%s get phys addr error\n", __func__);        return K_FAILED;    }    virt_addr = (k_u32 *)kd_mpi_sys_mmap(phys_addr, size);    // virt_addr = (k_u32 *)kd_mpi_sys_mmap_cached(phys_addr, size);    if (virt_addr == NULL)    {        printf("%s mmap error\n", __func__);        return K_FAILED;    }    vf_info->mod_id = K_ID_VO;    vf_info->pool_id = g_pool_id;    vf_info->v_frame.phys_addr[0] = phys_addr;    if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_YVU_PLANAR_420)        vf_info->v_frame.phys_addr[1] = phys_addr + (vf_info->v_frame.height * vf_info->v_frame.stride[0]);    *pic_vaddr = virt_addr;    printf("phys_addr is %lx g_pool_id is %d \n", phys_addr, g_pool_id);    return handle;}/*****************************************************************************/
```

**Examples of use**：

```text
// main.cc/***************************fixed: no modification required*****************************/// osd createk_video_frame_info vf_info;void *pic_vaddr = NULL;       memset(&vf_info, 0, sizeof(vf_info));vf_info.v_frame.width = osd_width;vf_info.v_frame.height = osd_height;vf_info.v_frame.stride[0] = osd_width;vf_info.v_frame.pixel_format = PIXEL_FORMAT_ARGB_8888;block = vo_insert_frame(&vf_info, &pic_vaddr);/*****************************************************************************/ while (!isp_stop){    cv::Mat ori_img;    // sensor to cv::Mat    // pre_process    // set kmodel input    // kmodel run    // get kmodel output    // post process    results.clear();    {        ......    }    // draw result to vo    {        // draw osd        {            cv::Mat osd_frame(osd_height, osd_width, CV_8UC4, cv::Scalar(0, 0, 0, 0));            /***************************unfixed：不同AI Demo可能需要修改******************/            {                //draw cls                double fontsize = (osd_frame.cols * osd_frame.rows * 1.0) / (1100 * 1200);                for(int i = 0; i < results.size(); i++)                {                       std::string text = "class: " + results[i].label + ", score: " + std::to_string(round(results[i].score * 100) / 100.0).substr(0, 4);                    cv::putText(osd_frame, text, cv::Point(1, 40), cv::FONT_HERSHEY_SIMPLEX, 0.8, cv::Scalar(255, 255, 255, 0), 2);                    std::cout << text << std::endl;                }            }                        /*************************************************************************/                        /***************************fixed：无需修改***********************************/            memcpy(pic_vaddr, osd_frame.data, osd_width * osd_height * 4);        }        // insert osd to vo        {            kd_mpi_vo_chn_insert_frame(osd_id+3, &vf_info);            printf("kd_mpi_vo_chn_insert_frame success \n");        }        /*****************************************************************************/     }    ......}
vi_vo.h
/* Copyright (c) 2023, Canaan Bright Sight Co., Ltd
```

1.  **Simple VI&#92;_VO program compilation and running**

1. Create a new terminal in Ubuntu and enter the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 160](../../../../../../docs/K230FullStackManual/images/image-160.png)

Activate Kmodel model conversion environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 161](../../../../../../docs/K230FullStackManual/images/image-161.png)

Enter the source code of the kmodel logic program

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/
```

![K230 Embedded AI Full Stack Development Guide - 162](../../../../../../docs/K230FullStackManual/images/image-162.png)

Execute the compilation script

```text
./build_app.sh debug
```

After compilation, the program can be run in the k230 &#92;_bin/debugThe executable test&#92;_vi&#92;_vo.elf is in the directory.

Docker Environment

```text
exit
```

![K230 Embedded AI Full Stack Development Guide - 163](../../../../../../docs/K230FullStackManual/images/image-163.png)

6. Enter the executable file directory and use adb to transfer the compiled program to the development board

```text
cd src/reference/K230_AI_Demo_Development_Process_Analysis/kmodel_related/kmodel_inference/k230_bin/debug
sudo adb push test_vi_vo.elf /sharefs
```

![K230 Embedded AI Full Stack Development Guide - 164](../../../../../../docs/K230FullStackManual/images/image-164.png)

7. Open serial port B of the development board, access serial port of the rt-smart big core system. Since rt-smart system has boot program, you can enter q + return key to end the boot program.

8. Access the directory of executable documents:

```text
cd sharefs/
```

⑨ Execute Camera Live Preview Program

```text
./test_vi_vo.elf
```

![K230 Embedded AI Full Stack Development Guide - 165](../../../../../../docs/K230FullStackManual/images/image-165.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
