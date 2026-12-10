---
sidebar_position: 37
---
# Release notes

## 1. Version information {#1-版本信息}

| Related products   | Version number | Date of publication   |
| ---------- | ------ | ---------- |
| K230 CanMV | V0.2.0 | 2023-11-23 |
| K230 CanMV | V0.3.0 | 2023-12-28 |
| K230 CanMV | V0.4.0 | 2024-01-26 |
| K230 CanMV | V0.5.0 | 2024-03-15 |
| K230 CanMV | V0.6.0 | 2024-04-30 |
| K230 CanMV | V0.7.0 | 2024-07-05 |

## 2. Supported hardware {#2-支持的硬件}

K230 platform supports CanMV-K230 and other motherboards

## 3. Version restrictions {#3-版本使用限制说明}

No

## 4. Version function statistics {#4-版本功能统计}

### 4.1 Basic functions {#41-基本功能}

| ID   | Supported versions | Overview of functions        | Description                                                     | Notes |
| ---- | -------- | --------------- | ------------------------------------------------------------ | ---- |
| 1    | V0.2.0   | Camera          | Support for sensor image acquisition                                           |      |
| 2    | V0.2.0   | Display         | Support HDMI display                                                 |      |
| 3    | V0.2.0   | Encryption module        | Support hardware SHA256, AES                                          |      |
| 4    | V0.2.0   | VPU             | Support Codecs                                                   |      |
| 5    | V0.2.0   | audio           | Support audio, built-in codec                                       |      |
| 6    | V0.2.0   | gpio            | Support GPIO                                                     |      |
| 7    | V0.2.0   | adc             | Support Modular Conversion                                                 |      |
| 8    | V0.2.0   | fft             | Support Fourier transforms                                               |      |
| 9    | V0.2.0   | i2c             | Support i2c communication                                                  |      |
| 10   | V0.2.0   | pwm             | Support output PWM                                                  |      |
| 11   | V0.2.0   | spi             | Support SPI communication                                                  |      |
| 12   | V0.2.0   | timer           | Support timer                                                   |      |
| 13   | V0.2.0   | wdt             | Supporting the watchdog                                                   |      |
| 14   | V0.3.0   | omv             | Support openmv related algorithms                                         |      |
| 15   | V0.3.0   | Network            | Support wired network                                                 |      |
| 16   | V0.3.0   | Stability          | Improve the stability of micropython                                      |      |
| 17   | V0.3.0   | IDE display         | IDE can display images in real time                                          |      |
| 18   | V0.4.0   | Upgrade SDK and nncase | SDK Upgrade to V1.3, nncase Upgrade to v2.7                              |      |
| 19   | V0.4.0   | lvgl            | Support for LVGL                                                     |      |
| 20   | V0.4.0   | wifi            | Support WIFI                                                     |      |
| 21   | V0.5.0   | Virtual USB drive         | Support Virtual USB Drive Features                                            |      |
| 22   | V0.5.0   | External modules        | The API of the micropython official re-organisation of the fpia, adc, uart, spi, i2c, rtc, timer module |      |
| 23   | V0.5.0   | MCM             | Support multiple cameras, add 2sensors, 3sensors demo                     |      |
| 24   | V0.6.0   | sensor          | Add sensor class                                                 |      |
| 25   | V0.6.0   | lcd             | Add to cart                                                    |      |
| 25   | V0.6.0   | HDMI            | Add 720P, 480P resolution                                         |      |
| 26   | V0.7.0   | API             | Display and Sensor modifications and Media API                             |      |
| 27   | V0.7.0   | Development board          | Supports 01Studio-CanMV and K230D-Zero development boards                         |      |

### 4.2 AI Demo

| ID   | Supported versions | Overview of functions             | Description                   | Notes |
| ---- | -------- | -------------------- | -------------------------- | ---- |
| 1    | V0.2.0   | Face detection             | Face detection                   |      |
| 2    | V0.2.0   | COCO target detection         | Positioning object                   |      |
| 3    | V0.2.0   | yolov8-seg           | Split object                   |      |
| 4    | V0.2.0   | License plate detection             | Car plate positioning                   |      |
| 5    | V0.2.0   | OCR recognition              | Identification letters                   |      |
| 6    | V0.2.0   | Palm detection             | Palm positioning                   |      |
| 7    | V0.2.0   | Human body testing             | Positioning the body                   |      |
| 8    | V0.2.0   | Human posture estimation         | Locating the human body key points             |      |
| 9    | V0.2.0   | KWS                  | Keyword Awakening                 |      |
| 10   | V0.2.0   | Face Critical Point Detection       | We're gonna find the 106 key points.          |      |
| 11   | V0.2.0   | Face recognition             | Different parts of the face           |      |
| 12   | V0.2.0   | Face recognition             | Identify different faces               |      |
| 13   | V0.2.0   | OCR detection              | Positional characters                   |      |
| 14   | V0.2.0   | License plate recognition             | Identify license plate content               |      |
| 15   | V0.2.0   | Face angle           | Deduce the rotation angle of the face         |      |
| 16   | V0.2.0   | Stone Scissor Cloth           | Scissor Stone Cloth Gesture Game         |      |
| 17   | V0.2.0   | Hand keypoint detection       | Positioning the palm key points             |      |
| 18   | V0.2.0   | Static gesture recognition         | Identification gesture                   |      |
| 19   | V0.2.0   | Human face mesh             | 3d face location key points           |      |
| 20   | V0.3.0   | Fall detection             | Determine whether to fall               |      |
| 21   | V0.3.0   | Estimates             | inference glasses viewing angle           |      |
| 22   | V0.3.0   | Dynamic gesture recognition         | Identification of dynamic gestures               |      |
| 23   | V0.3.0   | Single target tracking           | Tracking designated targets               |      |
| 24   | V0.3.0   | Air-space magnification             | Zoom in and out of the corresponding area image |      |
| 25   | V0.3.0   | Sliding puzzle             | Replica Digital Huajing Jigsaw Puzzle Game     |      |
| 26   | V0.3.0   | Gesture recognition based on key points | Gesture recognition based on key points       |      |
| 27   | V0.4.0   | Self-learning               | Judging the category based on image characteristics       |      |
| 28   | V0.5.0   | TTS Chinese              | Chinese text to voice             |      |

## 5. Legacy issues and limitations of the version {#5-版本的遗留问题及限制说明}

| ID   | Application modules | Description of problem/limitation | Notes |
| ---- | -------- | ------------- | ---- |
|      |          |               |      |