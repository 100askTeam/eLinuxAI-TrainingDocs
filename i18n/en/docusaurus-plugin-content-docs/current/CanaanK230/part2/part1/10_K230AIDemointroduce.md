---
sidebar_position: 10
---

# K230 AI demos

## K230 AI Demo

### 1. Overview {#1概述}

K230 AI Demo integrates human face, human body, hand, car plate, word continuation, voice, dms and other modules, and includes classification, detection, division, recognition, tracking, one-eye distance measurement and other functions, providing customers with a reference on how to use K230 to develop AI-related applications.

> Note: Since SDK updates may default to the wrong camera, it can be made to work properly by modifying the camera and display type.

### 2. Hardware environment {#2硬件环境}

- `CanMV-K230-V1.x / CanMV-K230-V2.x / K230-UNSIP-LPx-EVB-V1.x / DshanPi-CanMV`

### 3. Source Code Location {#3源码位置}

Source code path is located at `k230_sdk/src/reference/ai_poc` The structure of the index is as follows:

```
# Detailed Demo descriptions are available in the AI Demo subdirectory (e.g. bytetrack, face_detection, etc.)
.
├── anomaly_det
├── build_app.sh
├── bytetrack
├── cmake
├── CMakeLists.txt
├── crosswalk_detect
├── dec_ai_enc
├── demo_mix
├── distraction_reminder
├── dms_system
├── dynamic_gesture
├── eye_gaze
├── face_alignment
├── face_detection
├── face_emotion
├── face_gender
├── face_glasses
├── face_landmark
├── face_mask
├── face_mesh
├── face_parse
├── face_pose
├── face_verification
├── falldown_detect
├── finger_guessing
├── fitness
├── head_detection
├── helmet_detect
├── kws
├── licence_det
├── licence_det_rec
├── llamac
├── nanotracker
├── object_detect_yolov8n
├── ocr
├── person_attr
├── person_detect
├── person_distance
├── pose_detect
├── pose_det_rtsp_plug
├── pphumanseg
├── puzzle_game
├── segment_yolov8n
├── self_learning
├── shell
├── smoke_detect
├── space_resize
├── sq_hand_det
├── sq_handkp_class
├── sq_handkp_det
├── sq_handkp_flower
├── sq_handkp_ocr
├── sq_handreco
├── traffic_light_detect
├── translate_en_ch
├── tts_zh
├── vehicle_attr
├── virtual_keyboard
└── yolop_lane_seg
```

kmodel, image and related dependencies paths are located in `k230_sdk/src/big/kmodel/ai_poc` The structure of the index is as follows:

```
.
├── images
│   ├── 000.png
│   ├── 1000.jpg
│   ├── 1024x1111.jpg
│   ├── 1024x1331.jpg
│   ├── 1024x624.jpg
│   ├── 1024x768.jpg
│   ├── 333.jpg
│   ├── 640x340.jpg
│   ├── bus.jpg
│   ├── bytetrack_data
│   ├── car.jpg
│   ├── cw.jpg
│   ├── falldown_elder.jpg
│   ├── helmet.jpg
│   ├── hrnet_demo.jpg
│   ├── identification_card.png
│   ├── input_flower.jpg
│   ├── input_hd.jpg
│   ├── input_ocr.jpg
│   ├── input_pd.jpg
│   ├── licence.jpg
│   ├── person.png
│   ├── road.jpg
│   ├── smoke1.jpg
│   └── traffic.jpg
├── kmodel
│   ├── anomaly_det.kmodel
│   ├── bytetrack_yolov5n.kmodel
│   ├── cropped_test127.kmodel
│   ├── crosswalk.kmodel
│   ├── eye_gaze.kmodel
│   ├── face_alignment.kmodel
│   ├── face_alignment_post.kmodel
│   ├── face_detection_320.kmodel
│   ├── face_detection_640.kmodel
│   ├── face_detection_hwc.kmodel
│   ├── face_emotion.kmodel
│   ├── face_gender.kmodel
│   ├── face_glasses.kmodel
│   ├── face_landmark.kmodel
│   ├── face_mask.kmodel
│   ├── face_parse.kmodel
│   ├── face_pose.kmodel
│   ├── face_recognition.kmodel
│   ├── flower_rec.kmodel
│   ├── gesture.kmodel
│   ├── hand_det.kmodel
│   ├── handkp_det.kmodel
│   ├── hand_reco.kmodel
│   ├── head_detection.kmodel
│   ├── helmet.kmodel
│   ├── hifigan.kmodel
│   ├── human_seg_2023mar.kmodel
│   ├── kws.kmodel
│   ├── licence_reco.kmodel
│   ├── LPD_640.kmodel
│   ├── nanotrack_backbone_sim.kmodel
│   ├── nanotracker_head_calib_k230.kmodel
│   ├── ocr_det_int16.kmodel
│   ├── ocr_det.kmodel
│   ├── ocr_rec_int16.kmodel
│   ├── ocr_rec.kmodel
│   ├── person_attr_yolov5n.kmodel
│   ├── person_detect_yolov5n.kmodel
│   ├── person_pulc.kmodel
│   ├── recognition.kmodel
│   ├── traffic.kmodel
│   ├── translate_decoder.kmodel
│   ├── translate_encoder.kmodel
│   ├── vehicle_attr_yolov5n.kmodel
│   ├── vehicle.kmodel
│   ├── yolop.kmodel
│   ├── yolov5n-falldown.kmodel
│   ├── yolov5s_smoke_best.kmodel
│   ├── yolov8n_320.kmodel
│   ├── yolov8n_640.kmodel
│   ├── yolov8n-pose.kmodel
│   ├── yolov8n_seg_320.kmodel
│   ├── yolov8n_seg_640.kmodel
│   ├── zh_fastspeech_1_f32.kmodel
│   ├── zh_fastspeech_1.kmodel
│   └── zh_fastspeech_2.kmodel
└── utils
    ├── Asci0816.zf
    ├── bfm_tri.bin
    ├── bu.bin
    ├── dict_6625.txt
    ├── dict_ocr_16.txt
    ├── dict_ocr.txt
    ├── file
    ├── HZKf2424.hz
    ├── jiandao.bin
    ├── libsentencepiece.a
    ├── llama.bin
    ├── memory.bin
    ├── ncc_code.bin
    ├── pintu.bin
    ├── reply_wav
    ├── shang.bin
    ├── shitou.bin
    ├── tokenizer.bin
    ├── trans_src.model
    ├── trans_tag.model
    ├── wav_play.elf
    ├── xia.bin
    ├── you.bin
    └── zuo.bin
```

### 4. Compile and run the program {#4编译及运行程序}

(1) Make sure that you have built Ubuntu20.04 environment according to the K230 SDK environment build guide

(2) Get the latest SDK: `git clone https://e.coding.net/weidongshan/dshanpi-canmv/k230_sdk.git`

(3) Environmental preparedness

```
cd k230_sdk
make prepare_sourcecode #(If previously implemented, ignore)
sudo mount --bind $(pwd)/toolchain /opt/toolchain
make mpp
make cdk-user
#Depending on the model of the development board used, different commands are executed separately
#If the model is DshanPI-CanMV, run the following command
make CONF=k230_canmv_dongshanpi_defconfig prepare_memory
cd src/reference/ai_poc
```

(4) Compile a single AI Demo (for example, face detection)

```
./build_app.sh face_detection
```

**Notes**: Before running build_app.sh, make sure that the dependencies are ready, i.e. `k230_sdk/src/big/kmodel/ai_poc` It's got kmodel, Images, utils.

```
#If there is no dependency, run the download command
cd k230_sdk
make prepare_sourcecode
```

Generate the following documents:

```
k230_bin/
├── face_detection
│   ├── 1024x624.jpg
│   ├── face_detect_image.sh
│   ├── face_detection_320.kmodel
│   ├── face_detection_640.kmodel
│   ├── face_detection.elf
│   └── face_detect_isp.sh
```

Copy the entire k230_bin folder to the board and run the sh script on the big core to run the AI demo

```
#Go to the little core sharefs directory
scp -r username@ip:/xxx/k230_sdk/src/big/kmodel/ai_poc/k230_bin .

#Go to the big core sharefs directory
cd /sharefs/k230_bin/face_detection
#Face detection can be run by executing the corresponding script
#For more information on face detection, see k230_sdk/src/reference/ai_poc/face_detection/README.md
./face_detect_isp.sh
```

> For more transfer methods, see Development Board File Transfer.

(5) Compile all AI Demos (if you only want to compile one demo, you don't need to do this step)

```
./build_app.sh
```

Generate the following documents:

```
k230_bin/
......
├── face_detection
│   ├── 1024x624.jpg
│   ├── face_detect_image.sh
│   ├── face_detection_320.kmodel
│   ├── face_detection_640.kmodel
│   ├── face_detection.elf
│   └── face_detect_isp.sh
......
└── llamac
    ├── llama.bin
    ├── llama_build.sh
    ├── llama_run
    └── tokenizer.bin
......
```

Copy the entire k230_bin folder to the board and run the sh script on the big core to run the AI demo

```
#Go to the little core sharefs directory
scp -r username@ip:/xxx/k230_sdk/src/big/kmodel/ai_poc/k230_bin .

#Big core sharefs directory
cd /sharefs/k230_bin/face_detection
#Face detection can be run by executing the corresponding script
#For more information on face detection, see k230_sdk/src/reference/ai_poc/face_detection/README.md
./face_detect_isp.sh
```
