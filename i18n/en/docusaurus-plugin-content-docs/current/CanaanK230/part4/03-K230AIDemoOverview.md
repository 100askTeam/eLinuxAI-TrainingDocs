---
sidebar_position: 3
---
# 3. K230 AI demo overview

This chapter provides more than 50 AI Demo application examples covering multimodality for K230, open source code and documentation; users can view the AI Demo application scenarios through this chapter and experience them on the k230 development board; and also refer to the source code to develop application demos based on other scenarios.

## 3.1. Overview {#31-概述}

K230 AI Demo integrates human face, human body, hand, car plate, word continuation, voice, dms and other modules, and includes classification, detection, division, recognition, tracking, one-eye distance measurement and other functions, providing customers with a reference on how to use K230 to develop AI-related applications.

## 3.2 Source code location {#32-源码位置}

The source code path is located in the k230 sdk root directory `src/reference/ai_poc`（[k230_sdk/src/reference/ai_poc at main · kendryte/k230_sdk (github.com)](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc) or [src/reference/ai_poc · kendryte/k230_sdk - Code Cloud - Open Source China (gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc) For an introduction to each demo, please refer to the linked documents in the table below:

| Demo Subdirectory           | Description                     | GitHub Link                                                   | Gitee Link                                                    | Notes         |
| --------------------- | ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------ |
| anomaly_det           | Abnormality detection                 | [anomaly_det](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/anomaly_det) | [anomaly_det](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/anomaly_det) |              |
| bytetrack             | Multi-target tracking               | [bytetrack](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/bytetrack) | [bytetrack](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/bytetrack) |              |
| crosswalk_detect      | Crosswalk detection             | [crosswalk_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/crosswalk_detect) | [crosswalk_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/crosswalk_detect) |              |
| dec_ai_enc            | H265 decoder + AI+h265 encoder | [dec_ai_enc](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dec_ai_enc) | [dec_ai_enc](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dec_ai_enc) |              |
| demo_mix              | Demo Mix             | [demo_mix](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/demo_mix) | [demo_mix](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/demo_mix) |  |
| distraction_reminder  | Distraction alert                 | [distraction_reminder](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/distraction_reminder) | [distraction_reminder](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/distraction_reminder) |              |
| dms_system            | Driver Monitoring System           | [dms_system](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dms_system) | [dms_system](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dms_system) |              |
| dynamic_gesture       | Dynamic gesture recognition             | [dynamic_gesture](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dynamic_gesture) | [dynamic_gesture](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/dynamic_gesture) |              |
| eye_gaze              | Estimates                 | [eye_gaze](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/eye_gaze) | [eye_gaze](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/eye_gaze) |              |
| face_alignment        | Face Alignment                 | [face_alignment](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_alignment) | [face_alignment](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_alignment) |              |
| face_detection        | Face detection                 | [face_detection](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_detection) | [face_detection](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_detection) |              |
| face_emotion          | Face expression recognition             | [face_emotion](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_emotion) | [face_emotion](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_emotion) |              |
| face_gender           | Gender classification                 | [face_gender](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_gender) | [face_gender](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_gender) |              |
| face_glasses          | Wearing glasses or not         | [face_glasses](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_glasses) | [face_glasses](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_glasses) |              |
| face_landmark         | Face Density Key Points           | [face_landmark](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_landmark) | [face_landmark](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_landmark) |              |
| face_mask             | Whether to wear masks         | [face_mask](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_mask) | [face_mask](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_mask) |              |
| face_mesh             | 3D face mesh               | [face_mesh](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_mesh) | [face_mesh](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_mesh) |              |
| face_parse            | Face splitting                 | [face_parse](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_parse) | [face_parse](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_parse) |              |
| face_pose             | Head pose estimation             | [face_pose](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_pose) | [face_pose](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_pose) |              |
| face_verification     | Face authentication             | [face_verification](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_verification) | [face_verification](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/face_verification) |              |
| falldown_detect       | Fall detection                 | [falldown_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/falldown_detect) | [falldown_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/falldown_detect) |              |
| finger_guessing       | Guess the Box                 | [finger_guessing](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/finger_guessing) | [finger_guessing](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/finger_guessing) |              |
| fitness               | Action count                 | [fitness](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/fitness) | [fitness](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/fitness) |              |
| head_detection        | Human head detection                 | [head_detection](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/) | [head_detection](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/head_detection) |              |
| helmet_detect         | Safety helmet inspection               | [helmet_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/helmet_detect) | [helmet_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/helmet_detect) |              |
| kws                   | Keyword Awakening               | [kws](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/kws) | [kws](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/kws) |              |
| licence_det           | License plate detection                 | [licence_det](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/licence_det) | [licence_det](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/licence_det) |              |
| licence_det_rec       | License plate recognition                 | [licence_det_rec](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/licence_det_rec) | [licence_det_rec](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/licence_det_rec) |              |
| llamac                | English words and phrases             | [llamac](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/llamac) | [llamac](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/llamac) |              |
| nanotracker           | Single target tracking               | [nanotracker](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/nanotracker) | [nanotracker](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/nanotracker) |              |
| object_detect_yolov8n | YOLOV8 Multi-Target Detection         | [object_detect_yolov8n](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/object_detect_yolov8n) | [object_detect_yolov8n](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/object_detect_yolov8n) |              |
| ocr                   | OCR detection + identification             | [ocr](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/ocr) | [ocr](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/ocr) |              |
| person_attr           | Human body characteristics                 | [person_attr](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_attr) | [person_attr](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_attr) |              |
| person_detect         | Pedestrian detection                 | [person_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_detect) | [person_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_detect) |              |
| person_distance       | Pedestrian distance measurement                 | [person_distance](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_distance) | [person_distance](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/person_distance) |              |
| pose_detect           | Body keypoint detection           | [pose_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/pose_detect) | [pose_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/pose_detect) |              |
| pphumanseg            | Portrait division                 | [pphumanseg](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/pphumanseg) | [pphumanseg](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/pphumanseg) |              |
| puzzle_game           | Sliding puzzle                 | [puzzle_game](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/puzzle_game) | [puzzle_game](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/puzzle_game) |              |
| segment_yolov8n       | YOLOV8 Multi-Target Split         | [segment_yolov8n](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/segment_yolov8n) | [segment_yolov8n](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/segment_yolov8n) |              |
| self_learning         | Self-learning (Classification of Measures of Learning)   | [self_learning](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/self_learning) | [self_learning](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/self_learning) |              |
| smoke_detect          | Smoking detection                 | [smoke_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/smoke_detect) | [smoke_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/smoke_detect) |              |
| space_resize          | Gesture Air Zoom             | [space_resize](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/space_resize) | [space_resize](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/space_resize) |              |
| sq_hand_det           | Palm detection                 | [sq_hand_det](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_hand_det) | [sq_hand_det](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_hand_det) |              |
| sq_handkp_class       | Palm key point gesture classification       | [sq_handkp_class](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_class) | [sq_handkp_class](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_class) |              |
| sq_handkp_det         | Hand keypoint detection           | [sq_handkp_det](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_det) | [sq_handkp_det](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_det) |              |
| sq_handkp_flower      | Fingertip Region Flowers Categories         | [sq_handkp_flower](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_flower) | [sq_handkp_flower](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_flower) |              |
| sq_handkp_ocr         | Finger area OCR recognition          | [sq_handkp_ocr](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_ocr) | [sq_handkp_ocr](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handkp_ocr) |              |
| sq_handreco           | Gesture recognition                 | [sq_handreco](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handreco) | [sq_handreco](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/sq_handreco) |              |
| traffic_light_detect  | Traffic light inspection           | [traffic_light_detect](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/traffic_light_detect) | [traffic_light_detect](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/traffic_light_detect) |              |
| translate_en_ch       | Chinese translation               | [translate_en_ch](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/translate_en_ch) | [translate_en_ch](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/translate_en_ch) |              |
| tts_zh                | Chinese translation               | [tts_zh](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/tts_zh) | [tts_zh](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/tts_zh) |              |
| vehicle_attr          | Vehicle attribute identification             | [vehicle_attr](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/vehicle_attr) | [vehicle_attr](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/vehicle_attr) |              |
| virtual_keyboard      | Space virtual keyboard             | [virtual_keyboard](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/virtual_keyboard) | [virtual_keyboard](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/virtual_keyboard) |              |
| yolop_lane_seg        | Road surface lane division           | [yolop_lane_seg](https://github.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/yolop_lane_seg) | [yolop_lane_seg](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/ai_poc/yolop_lane_seg) |              |

kmodel, image and related dependencies paths are located in `/mnt/src/big/kmodel/ai_poc` The structure of the index is as follows:

```
.
│ # Test images or test data in the images directory for demo inference
├── images
│ # All kmodel models required for demo in the kmodel directory
├── kmodel
│ # The utils directory contains the tool files used for demo inference.
└── utils
```



## 3.3 Compiling and running programs {#33-编译及运行程序}

**This section is based on [kendryte/k230_sdk: Kendryte K230 SDK (github.com)](https://github.com/kendryte/k230_sdk/tree/main) or [kendryte/k230_sdk - Code Cloud - Open Source China (gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main) The latest version of the source code implementation.**

### 3.4.2. Compiler onboarding process {#342-编译程序上板流程}

- Configuration of the SDK environment according to the k230 SDK environment build

  ```
  # Go to the K230 SDK directory
  cd k230_sdk
  
  # Download toolchain Linux and RT-Smart toolchain, buildroot package, AI package etc.
  make prepare_sourcecode
  
  # Mount Tool Chain Directory
  sudo mount --bind $(pwd)/toolchain /opt/toolchain
  
  # Configuration board-level model
  make CONF=k230_canmv_dongshanpi_defconfig prepare_memory
  
  # Build sample code for mpp kernel driver user api lib and k230
  make mpp
  ```

  

  mpp compilation takes much less time than image compilation;

- Enter the ai demo directory and run the following command to compile the ai demo section:

  ```
  cd src/reference/ai_poc
  # If build_app.sh is not allowed, run chmod +x build_app.sh
  # The file /src/big/kmodel/ai_poc is the directory where the kmodel, images, and utilities are stored.
  ./build_app.sh
  ```

  

- After executing the build_app.sh script, a unified copy of kmodel, images, utils, shell, elf is generated in the k230_bin folder;

- Copy the entire folder to the development board and execute the sh script on the big core to run the corresponding AI demo;

  ***Note:***

  1.sharefs is a large little core shared directory, through access to the large little core respective /sharefs directory, provides big core access to the little core file system functionality. In practical use, usually stored executable programs of big core in /sharefs directory, big core through sharefs function executes these programs, facilitate the development and debugging of applications on big core; reference: "K230 little core communication Sharefs use brief".

  2. To ensure system space, the size of the last disk may not be enough to store all files; you can use the following command to modify the size of the last partition; see K230 SDK FAQ Question 9.

  ```
  umount /sharefs/
  parted   -l /dev/mmcblk1
  # 31.3GB size refer to the disk output from the previous command line /dev/mmcblk1
  parted  -a minimal  /dev/mmcblk1  resizepart 4  31.3GB
  mkfs.ext2 /dev/mmcblk1p4
  mount /dev/mmcblk1p4 /sharefs
  ```

  

- After partitioning, reboot the development board, create a new test_demo directory under little core sharefs, choose card reader copy or scp copy, because the transfer is slower not recommended to use tftp copy;

- If you are only interested in a demo, copy all the files from the utils to the /dev/sda1 folder first.sharefs/test_demoIn the directory, copy the elf, kmodel, test images with reference to the files used in the corresponding shell script for the demo; the files are ready to run on the development board;

> **＠You**：
>
> The AI Demo and Fancy POC sections are designed to demonstrate the powerful performance and wide application scenarios of the K230 in the AI field. Although we provide the relevant source code for users' reference, these sources are mostly based on implementations of specific Demo or POC task scenarios.
>
> For users who want to understand the K230 AI development process in depth, we recommend learning Chapter 5 and Chapter 6. In these two chapters, we describe in detail the multimedia applications of K230, AI inference process and AI development process based on K230, and comprehensively analyze the K230 AI development knowledge from the code level.

## 3.4. Demo Effects Collection {#34-demo效果集锦}

The demo effect is shown in the following figure, interested can run the demo in practice.

![ai demo running effect](../../../../../../docs/CanaanK230/part4/${images}/show.png)