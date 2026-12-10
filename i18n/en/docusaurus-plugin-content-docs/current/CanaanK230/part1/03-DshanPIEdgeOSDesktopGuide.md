---
sidebar_position: 3
boards: [CanMV_V3]
description: "DshanPI-CanMV_V3 EdgeOS Desktop first use, AI applications, camera, network, UART, system setup and FAQ guide."
---

# EdgeOS Desktop user guide

| Item | Description |
| --- | --- |
| Audience | DshanPI-CanMV_V3 Users, Demonstrators and Application Integration Engineers |
| Documentation baseline | EdgeOS Desktop `v0.7.5` |
| Date | 2026-08-22 |
| Display resolution | 640 × 480 |

:::info Firmware preparation

System firmware is located in the accompanying data `03_开发系统固件/02_RT-Smart定制GUI固件` Directory. flash method refer to [Update EMMC System](./04-UpdateEMMCsystem.md)。

:::
Desktop source address: [https://github.com/dshanpi/EdgeOS_Desktop.git](https://github.com/dshanpi/EdgeOS_Desktop.git)

VAXP Visual AI Exchange Protocol Sample Program: [https://github.com/dshanpi/vaxp-host-sdk](https://github.com/dshanpi/vaxp-host-sdk)

Full System SDK Access Address: In the package `10_SDK/01_基于RT-Smart的MicroPython系统`

## 1. System overview {#1-系统概览}

DshanPI EdgeOS Desktop is a landscape touchscreen desktop running on DshanPI-CanMV_V3. It integrates cameras, offline AI inference, cloud platform model deployment, web cameras, and other applications.UART/VAXP Debugging, albums, drawing boards, system settings and security OTAs are integrated into the same gateway.

The system provides two usage modes:

| Model | How to use | Scenarios of application |
| --- | --- | --- |
| AI Desktop Mode | Directly operate camera and native AI apps via touchscreen | Product demonstrations, algorithm experiences, external tuning and embedded deployment |
| MicroPython Development Model | Run preloaded MicroPython, Python development with CanMV IDE or serial port | Script debugging, rapid validation and secondary development |

The AI desktop and MicroPython use the same display, camera, VB memory, and OSD resources, so only one mode can run at a time.

### 1.1 Mode switching {#11-模式切换方式}

The current firmware supports selecting the running mode by pressing a key at power on. Startup decision is located in the RT-Smart BSP layer, independent of whether the desktop is running.

| Key | GPIO | Boot behavior | Whether to modify the default mode |
| --- | ---: | --- | --- |
| KEY2 | GPIO18 | This launch temporarily enters MicroPython development mode | No. |
| KEY3 | GPIO29 | Hold for about 2 seconds when powered up to switch between AI and MicroPython | is |

Key position to develop board on PCB `KEY2`、`KEY3` The layout may vary depending on the hardware version, so do not rely solely on directional descriptions such as "top left".

![Location of KEY2 and KEY3](../../../../../../docs/CanaanK230/part1/images/image-20260822170451054.png)

### 1.2 Using KEY2 to temporarily access MicroPython {#12-使用-key2-临时进入-micropython}

1. Turn off the power on the board.
2. Hold on. `KEY2`。
3. Hold and recharge.
4. Waiting for the system to enter MicroPython/CanMV Release the key after the development environment.

KEY2 affects only the current boot, not overwritten `/data/boot_mode.conf`：

- If the default mode saved is AI, the AI desktop is automatically restored when you restart without pressing KEY2.
- If the default mode has been switched to MicroPython by KEY3, the next time will still be in MicroPython.

KEY2 is a temporary rescue entry, suitable for use when the AI desktop cannot boot, needs to connect to the CanMV IDE, or just wants to run Python scripts temporarily.

### 1.3 Using KEY3 to permanently switch to default mode {#13-使用-key3-永久切换默认模式}

1. Turn off the power on the board.
2. Hold on. `KEY3`。
3. Hold and recharge, pressing continuously for about 2 seconds.
4. The system will be in `AI` and `MicroPython Developer` Switch between and save default modes.
5. This start-up immediately enters the mode after switching, and subsequent normal power-up will also maintain this mode.
6. If you want to cut back, perform the KEY3 on length by operation again.

KEY3 release before 2 seconds does not switch mode. Default mode is saved in:

```text
/data/boot_mode.conf
```

When the profile file does not exist or its contents are invalid, the system enters the AI desktop by default. If KEY2 and KEY3 are pressed at the same time, KEY2 takes precedence: this time MicroPython is entered, and the saved default mode is not switched.

### 1.4 After entering MicroPython {#14-进入-micropython-后}

Open the CanMV IDE on the computer, select the connection port for the development board and connect REPL, then open or create `.py` File runs. Stop running Python scripts before leaving.

- Temporary access via KEY2 and default mode is AI: normal reboot and return to desktop without pressing a key.
- The default mode saved is MicroPython: press and hold KEY3 on power for about 2 seconds, switch back to default mode AI.

Current firmware only supported **Key switching during charging** The system is still expandable by long pressing KEY3 to automatically restart and switch modes during system operation.

## 2. First use {#2-首次使用}

### 2.1 Pre-charge inspection {#21-上电前检查}

1. Verify that the display, touch screen, and camera are wired securely.
2. To use network functionality, install a supported Wi-Fi module and prepare an available wireless network.
3. If you want to use UART or VAXP, make sure that the end uses a 3.3 V TTL level and connects to a public ground line.
4. Power with a stable power supply. Do not suddenly cut power during video, OTA, or model loading.

### 2.2 Desktop Quick Start {#22-桌面快速上手}

1. Confirm that the default mode is AI, power normally and do not press the Startup Mode key, wait for the desktop and status bar to appear.
2. Swipe up and down in the Applications area to browse all applications.
3. Tap the app icon to enter the app.
4. The upper-left corner of the application usually provides a back button; clicking releases camera, display, or serial port resources and returns to the desktop.
5. First-use recommendations completed in sequence `设置 → 语言`、`设置 → 日期与时间`、`设置 → Wi-Fi` and `设置 → 默认摄像头`。

When a native AI application is launched, the desktop temporarily stops and displays a loading mask. The model loads into the real-time view; when the application is exited, the desktop restarts and returns to the scroll position before it left.

## 3. Desktop and General Operations {#3-桌面与通用操作}

### 3.1 Status bar {#31-状态栏}

The status bar at the top of the desktop contains:

- Left: Current time.
- Right: Wi-Fi, storage and camera status icons.
- After obtaining the DHCP address: The development board IP address is displayed to the left of the Wi-Fi icon.

A valid IP address is required for functions such as web cameras and OTAs. Only saving the Wi-Fi Name but not displaying the IP usually means that the connection has not been successful or DHCP has not been completed.

### 3.2 List of applications {#32-应用列表}

The current desktop provides applications in the following order:

| Category | Application |
| --- | --- |
| Systems and Media | Settings, Camera, Dual Camera, Photo Album |
| Face and body AI | Human Face Studio, Human Face Geometry, Hand Studio, Human Body Studio |
| Industry AI | Intelligent driving, OCR text detection, target detection, YOLO multi-version |
| Image and Web Tools | Webcam, drawing board, CV Lite, license plate OCR, barcode processing |
| Scaling up capacity | AI self-learning, cloud platform model, USB camera, UART debugger |

The application area displays three icons per row, supporting inertial scrolling and edge bounce. Scrolling should start between the icons or in the blanks of the card; tapping the icon will launch the application directly.

### 3.3 General AI application operations {#33-通用-ai-应用操作}

Most real-time AI applications use a consistent interface:

- Upper left corner `<` Exit the current application and return to the desktop.
- Top middle: Displays the current algorithm mode.
- Upper right corner `Mode/模式`: Expand the mode menu.
- Click Mode: Load corresponding model. Loading animations may be shown briefly during loading.

The selected pattern is usually saved to `/data` When switching models, do not tap quickly and repeatedly, and wait until the loading prompt disappears before performing the next action.

## 4. AI Applications Guide {#4-ai-应用使用指南}

### 4.1 Face Studio {#41-人脸工作室}

The 2008-2009 budget was the first to include a budget for the 2009-2010 fiscal year.

- Face detection
- Face recognition
- Gender identification
- Glasses recognition
- Mask identification
- Line of sight estimation

Use with faces centered and light uniform. The property model relies on public face detection results, and may not work if the target is too small, backlit, or severely obstructed.

### 4.2 Human face geometry {#42-人脸几何}

Four geometrical analyses are provided:

- Face gesture
- Face grid
- Face recognition
- Face Alignment (PNCC Rendering)

When switching modes, the public face detection and cameras remained in operation, only replacing the secondary model, so that no application exit was required.

### 4.3 Handwork workshop {#43-手部工作室}

Provides the following functions:

- Hand test
- 21 Points of Key Points
- Static gesture
- AI gesture recognition

It is recommended that the entire palm appears in the image, avoiding finger overlap and rapid movement. Keypoint mode can be used for follow-up gesture interaction or VAXP data output.

### 4.4 Human body studio {#44-人体工作室}

Provides the following functions:

- Human body testing
- 17 Points of Human Postures
- Squat count
- Drop safety detection

Fitness and safety modes require the full body to be shot as closely as possible. Cameras too close, human bodies cut out or people blocking each other can reduce identification stability.

### 4.5 Intelligent driving {#45-智能驾驶}

Zebra lines, traffic lights, safety helmets and smoke detection are available, suitable for demonstrating road and safety scenarios.

> **Safety tips:** This feature is not a substitute for certified vehicle control or fire safety systems.

### 4.6 OCR text detection {#46-ocr-文字检测}

Use text that is clear, positively oriented, and has sufficient contrast. The application starts with a loaded detection model, recognition model, dictionary, and font, and the first entry wait time may be longer than for single-model applications.

### 4.7 Target detection {#47-目标检测}

The mode menu in the upper right corner allows you to switch between the following functions:

- Target detection: output boundary boxes and categories.
- Incident split: additional display of target area masks in the detection results.

### 4.8 YOLO Multi-Version {#48-yolo-多版本}

Real-time results for comparing different YOLO models:

- YOLOv5
- YOLOv8
- YOLO11
- YOLO26

Loading times and detection performance may vary between models. Consistent camera, light and target distances should be maintained for comparison.

### 4.9 CV Lite

CV Lite provides real-time computer vision tools that do not rely on neural networks:

- Circle detection
- Edge detection
- Rectangle detection
- Color block detection
- Rectangular corner
- Color block PnP distance measurement
- Rectangular PnP rangefinder

Click `Tune` Open the parameters page, use `-`、`+` Real-time adjustment of current algorithm parameters; `Save` Save all parameters, `Defaults` Restores the current mode to its default value.

PnP default target width is 60 mm, focal length is 520 px, calibration should be done with actual lens and calibration plate before formal measurement.

### 4.10 License plate OCR {#410-车牌-ocr}

Used for license plate detection and character recognition. When used, the license plate should be complete, clear and as close to the camera as possible. Reflections, motion blurring and excessive viewing angles can affect the recognition results.

### 4.11 Barcode processing {#411-条码处理}

Click on the upper-right corner of the screen to select:

- EAN-13 Barcode
- QR Code
- AprilTag
- AprilTag

AprilTag poses are calculated by default with 50 mm tag edge length and 520 px focal length. If reliable distance or pose data is required, calibration must be done based on actual print size and lens.

### 4.12 AI Self-Learning {#412-ai-自学习}

For a simple "draw/collect-learn-classify" demonstration at the board end. Collect samples for each category separately according to the screen prompts before proceeding to the classification stage. Each category should provide multiple angles and slightly different samples, with clear visual differences between the different categories.

### 4.13 AI results and VAXP {#413-ai-结果与-vaxp}

AI applications that support VAXP output structured inference data via UART2. Typical use steps are as follows:

1. in `设置 → VAXP UART` Select 115200, 460800, or 921600 port rate from the list.
2. Verify that the external host or MCU uses the same port rate and 8N1 frame format.
3. Connect TX, RX and GND of K230 UART2.
4. Open an AI application that supports VAXP.
5. Use the VAXP Host SDK on the Linux or MCU side to parse capabilities, states, and inference result frames.

The UART debugger and AI application use the same UART2, and cannot run in parallel as two separate serial port services.

## 5. Cloud Platform Model {#5-云平台模型}

The Cloud Platform Model is used to deploy models exported from the CanMV Cloud Platform, supporting the following eight tasks:

1. Image classification
2. Target detection
3. Semantic split
4. OCR detection
5. OCR identification
6. OCR detection + recognition
7. Measure learning
8. Multi-label classification

### 5.1 Preparing Model Files {#51-准备模型文件}

Copy the corresponding file to the device's `/sdcard` Root directory:

| Type of mission | Required documents |
| --- | --- |
| Single model task | `deploy_config.json` The profile file referenced `.kmodel` Documents |
| OCR identification | Single model mandate papers, `dict.txt` |
| OCR detection + recognition | `ocrdet_deploy_config.json`、`ocrrec_deploy_config.json` Two profiles referenced `.kmodel` Documentation, `dict.txt` |
| Picture inference | Corresponding mandate documents, `test.jpg` |

The model path in the configuration will be retained even if the old directory on the training computer is kept. `/sdcard` Find the model in.

### 5.2 Operating model {#52-运行模型}

1. Open the Cloud Platform Model.
2. Select a task from the drop-down box.
3. Click the refresh button to recheck the file.
4. Wait for the file to change to "ready".
5. Select "Picture inference" to run `/sdcard/test.jpg` Or select "Live Camera".

OCR recognition supports only image inference; other tasks marked as available can enter live camera mode. Live inference takes over the image by external operating program, currently required to be entered in serial console `q` Return.

If the button is unavailable, follow the status prompt to check the configuration, model, dictionary, runtime, or `test.jpg` Returning to the desktop directly after the task dropdown is expanded does not leave the list, and the current program will actively close the LVGL dropdown before returning.

## 6. Cameras, dual cameras and photo albums {#6-相机双摄相机与相册}

### 6.1 Cameras and cameras {#61-相机}

Camera interface provides preview, take photos and MP4 video:

- Click `640P/720P/1080P` Button, cyclically switching the acquisition resolution.
- Click the Photo/Video mode button to switch between photo and video.
- Press the shutter in photo mode and save as JPEG.
- Under Recording mode, click shutter to start recording, and again click stop and save MP4.
- Click on the recent media thumbnails to enter the gallery.

When the camera switches resolutions, the video pipeline is re-initialized and a brief display of loading animation is normal. Do not switch resolutions or exit the application during recording.

### 6.2 Dual camera {#62-双摄相机}

The dual camera displays the front and rear cameras simultaneously, and provides picture-in-picture preview, photo and video. The picture-in-picture window can be dragged. Captured JPEG, MP4 and video covers are saved in the same media directory as the single camera.

Dual-camera mode uses more video and encoding resources. If initialization fails, exit other cameras or streaming apps before opening them again.

### 6.3 Photo albums {#63-相册}

Photo album readout `/data/dshanpi_photos` The video is recorded in JPEG and MP4 formats and thumbnails are displayed by time.

- Click the thumbnail to view the photo or play the video.
- Swipe left or right or click the left or right arrows to switch media.
- Video supports play/pause, progress drag, and jump to start or end.
- Click `i` View resolution, type, size and path.
- Click the trash can button to delete the current media.
- Clicking "Select" allows multiple selections and batch deletion.

> **Note:** The deletion is irreversible. When you delete an MP4, the corresponding first frame cover is also deleted.

### 6.4 Media file naming {#64-媒体文件命名}

The system uses the following directory and filename formats by default:

```text
/data/dshanpi_photos/IMG_YYYYMMDD_HHMMSS_mmm.jpg
/data/dshanpi_photos/VID_YYYYMMDD_HHMMSS.mp4
/data/dshanpi_photos/DUAL_IMG_YYYYMMDD_HHMMSS_mmm.jpg
/data/dshanpi_photos/DUAL_YYYYMMDD_HHMMSS_mmm.mp4
/data/dshanpi_photos/SCREEN_YYYYMMDD_HHMMSS.jpg
```

## 7. Network cameras and USB cameras {#7-网络摄像机与-usb-摄像头}

### 7.1 Network cameras {#71-网络摄像机}

Before entering the app, please connect to Wi-Fi in settings. The app supports rear camera, front camera and dual camera left and right stack, and provides the following network services:

- RTSP local broadcast: `rtsp://<开发板IP>:8554/live`
- RTMP local playback: `rtmp://<开发板IP>:1935/live`
- Optional remote RTMP active push, default off

Cameras and addresses are displayed on the Overview page and are turned on and off on the Protocol Services page. RTSP/RTMPOn the Settings page, select the video source, resolution and remote push address. When you exit the Webcam app, all services are automatically stopped.

If your computer is not playing, make sure that the computer and the development board are on an interoperable network, the desktop has displayed IP, the port is not isolated by the network, and use support RTSP/RTMP The player.

### 7.2 USB cameras {#72-usb-摄像头}

The USB Camera app detects compatible UVC YUY2 cameras and previews at 640 × 480 resolution. Connect the USB camera first and then open the app. If no compatible devices are prompted, check power supply, USB enumeration, pixel format, and interface occupancy.

## 8. UART Debugger and VAXP 1.0 {#8-uart-调试器与-vaxp-10}

UART debugger using UART2:

| Signal | K230 Pin |
| --- | --- |
| TX | IO44 |
| RX | IO45 |
| GND | GND |

Cross-connect when connecting external devices TX/RX:K230 TX Zoom-Step RX, K230 RX X-Step-Step TX and connect to GND.

> **Note:** Do not connect the RS-232 level directly to the 3.3 V TTL UART.

### 8.1 RAW UART mode {#81-raw-uart-模式}

Click the Mode button to switch to `RAW UART` After that, you can set:

- Port rate: 9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600.
- Frame formats: 8N1, 8E1, 8O1, 8N2.
- Text or HEX sent.
- CRLF switch.
- Receive logs, send byte counts, and clear logs.

In HEX mode, valid hexadecimal bytes should be entered; in text mode, the load can be edited via the on-screen keyboard.

### 8.2 Regression testing {#82-回环测试}

1. Disconnect the external UART counter.
2. Connect IO44 to IO45 using jump cables.
3. Open the UART debugger and select RAW UART.
4. Click on "Reverse Test".
5. After the status display is passed, jumper cables are removed and physical equipment is connected.

### 8.3 VAXP 1.0 mode {#83-vaxp-10-模式}

Click the Mode button to switch to `VAXP 1.0` This mode fixedly uses 8N1 and provides three port rates of 115200, 460800 and 921600. On entry, sessions are reset, start events and HELLO requests are sent; the monitoring area displays frames, sessions, serial numbers, ACKs, heartbeat and error status.

The same port rate must be selected for the end firmware. If you do not see the effective frame, check the following:

1. TX/RX Whether cross-connected.
2. The two ends are common ground.
3. The port rate is consistent between the two ends.
4. Whether the end-user implements VAXP 1.0 instead of sending plain text.
5. Whether UART2 is being used by other AI applications.

When returning to the desktop, the UART debugger stops serial querying and actively closes the port rate, frame format, and VAXP command drop-down boxes to avoid the list remaining on the desktop.

## 9. Painting board {#9-画板}

The paintbrush offers six colors,S/M/L Three-level pen width, eraser and clear buttons. Draw directly on white canvas by dragging.

The current artboard does not have a save button, and content cannot be restored after exiting or clearing the application. If you want to keep your work, use the Global Screenshot shortcut before exiting.

## 10. System configuration {#10-系统设置}

The order of items to be set on the home page is as follows, with “About” at the end:

1. Wi-Fi
2. Language
3. Date and time
4. Launch the application
5. Default camera
6. VAXP UART
7. System Updates
8. Sleep and Screen Guard
9. Power supply
10. About

System settings saved `/data/dshanpi_system.conf` The Commission is expected to submit its report to the General Assembly in the second half of 2008.

### 10.1 Wi-Fi

After entering the Wi-Fi page, the system will automatically scan the network:

1. Tap the target SSID.
2. Enter password for encrypted network; general WPA/WPA2 Password must be at least 8 characters long.
3. Click "Connect" and wait for the IP address to be obtained.
4. Saved networks can be connected automatically, and credentials can be deleted using "forget network".
5. Click "Refresh" to rescan.

Do not repeatedly tap other networks while connecting. After a failed connection, check the password, signal strength, Wi-Fi module, and DHCP service.

### 10.2 Language {#102-语言}

The system supports the following languages:

- Simplified Chinese
- Traditional Chinese
- English
- Japanese

After selecting and confirming the new language, the system prompts you to reboot immediately or later. The language settings are applied after reboot; desktop, settings, UART, cloud models, and native AI apps that support localization read the configuration.

### 10.3 Date and Time {#103-日期与时间}

The optional time zones include:

- UTC-08:00 Pacific
- UTC-05:00 Eastern
- UTC+00:00 London
- UTC+01:00 Central Europe
- UTC+08:00 Beijing/Taipei
- UTC+09:00 Tokyo

The time zone selection takes effect immediately. The correct time is important for screenshot naming, album sorting, and HTTPS certificate verification; before using OTA, make sure that the system time is correct and synchronized with the network.

### 10.4 Launching the application {#104-启动应用}

You can choose "Desktop" or a desktop application that supports auto-start. This setting will be applied once the next time the device starts; when the application exits, it returns to the desktop and is not automatically restarted.

The "Startup Application" does not contain the cloud platform model, nor is it responsible for accessing MicroPython. When OTAs are in the pending state, the system prioritizes the upgrade health check and does not automatically access other applications.

### 10.5 Default camera {#105-默认摄像头}

The following options are available:

- Post-processing: CSI0, GC2093, up to 1920 × 1080.
- Front-end: CSI2, GC2093, up to 1280 x 960.

This option is available to AI apps selected by the camera and support cameras, and takes full effect after reboot. Dual camera apps and web cameras can still choose their own dual camera layouts within the app.

### 10.6 VAXP UART

You can choose 115200, 460800 or 921600 port rates. The settings are saved and applied the next time you open an AI application or UART debugger that supports VAXP.

115200 can be selected if compatibility is a priority; 460800 or 921600 can be selected for higher throughput, but must ensure the stability of cables, end-to-end clock and serial drive.

### 10.7 System Updates {#107-系统更新}

Use of system updates A/B Partition and signature list. The default list address is:

```text
https://dl.100ask.net/Hardware/MPU/DshanPIxCanMV/V3/OTA/latest.json
```

The operational steps are as follows:

1. Connect to a stable Wi-Fi and confirm that the system time is correct.
2. Maintaining reliable power supply, access to `设置 → 系统更新`。
3. Click "Web Download."
4. Waiting for system inspection and verification `latest.json` and `latest.json.sig`。
5. When a new version is detected, the system downloads the uncompressed version specified in the inventory `.kdimg` Documentation.
6. The system checks for product, board type, version, file size, SHA-256, KDIMG structure, and publisher signature.
7. After the validation is successful, the system writes the image to the inactive partition and automatically restarts.

Do not exit, shut down or enter flash mode during the update process. The device can not currently unzip directly `.gz`, in the list `compression` Must be `none` The download address must point to the original `.kdimg` Documentation.

If the new system does not pass the initiation health check,A/B The mechanism can return to the previous partition. Do not manually replace when you see a failure prompt `/data` . First check the network, system time, manifest signature, version, and hash of the update file on the server.

### 10.8 Sleep and Screen Protector {#108-休眠与屏保}

The automatic screen saver time can be set to: Never, 30 seconds, 1 minute, 2 minutes, 5 minutes, 10 minutes, or 30 minutes.

- Scroll down at least about 80 px at the top of the desktop to manually enter the screensaver.
- Scrolling up at least about 80 px in the screensaver will return you to the desktop.
- Autoscreen only enters when the desktop is empty, and does not override camera video, album playback, UART testing, OTA, settings dialogs, or other running applications.

The screensaver displays the current time and date. It is only an interface screensaver, not equivalent to turning off the system power.

### 10.9 Power supply {#109-电源}

The power page provides:

- Reboot
- Enter flash mode
- Shut down.

Each operation requires confirmation. Flash mode is used for LYNX or official flash tools; if you need to restart after shutdown, you need to restore or reconnect the board power. During OTA work, power operations are blocked.

### 10.10 About {#1010-关于}

To view the system version, the hardware model, RT-Smart OS and nncase. If you have a problem, give priority to the full version number on this page.

## 11. Global Screenshot {#11-全局截图}

Press the buttons at the same time. `KEY1 + KEY4` The key corresponds to GPIO14 and GPIO27, which requires stable simultaneous pressing for about 80 ms.

![Location of KEY1 and KEY4](../../../../../../docs/CanaanK230/part1/images/image-20260822170537811.png)

Screenshots saved to:

```text
/data/dshanpi_photos/SCREEN_YYYYMMDD_HHMMSS.jpg
```

After successfully completing the task, the desktop will display "Screenshot saved" and the file will be available for viewing in the album. It may not be possible to capture a stable frame during the application launch, exit, or video layer switching, so wait until the image stabilizes and try again.

## 12. Frequently asked questions {#12-常见问题}

### 12.1 Tap an app and return to the desktop {#121-点按应用后又回到桌面}

This usually indicates that an executable, model, or font resource is missing, or that the camera failed to initialize. `/sdcard/app/<应用目录>/` Completeness and check the specific file paths in the debugging serial port log.

### 12.2 AI application screen is normal but no recognition results {#122-ai-应用画面正常但没有识别结果}

Confirm the target size, exposure, focal length and camera orientation, and confirm that the correct mode is selected. If you just switched models, wait for the loading prompt to finish.

### 12.3 Desktop does not display IP {#123-桌面没有显示-ip}

Enter `设置 → Wi-Fi`, confirm that the connection is successful and has been obtained DHCP address. SSID This does not mean that the network is currently in place.

### 12.4 Webcam cannot play {#124-网络摄像机无法播放}

Confirm that the board and client are on the same accessible network, using the IP currently displayed on the desktop, and check the address and port: RTSP is 8554, RTMP is 1935. After exiting the application, the service stops.

### 12.5 UART receives random code {#125-uart-收到乱码}

Check that the port rate, data bit, calibration bit, and stop bit on both ends are consistent. VAXP mode must use supported port rates and 8N1; plain text testing should switch to RAW UART.

### 12.6 VAXP No data available {#126-vaxp-没有数据}

Inspection IO44/IO45 Cross-wiring, GND, port rate and end-to-end protocols are implemented. First, the K230 serial port itself is looped through IO44-IO45 before connecting to the external host.

### 12.7 OTA prompts certificate or time error {#127-ota-提示证书或时间错误}

Connect to Wi-Fi first, set the correct time zone and wait for time to synchronize, then check again. Do not circumvent the error by turning off certificate verification.

### 12.8 OTA prompts hash or signature errors {#128-ota-提示哈希或签名错误}

Stop upgrade and confirm on server `.kdimg` and `latest.json` SHA-256, and confirmed that the hash is valid. `latest.json.sig` A valid signature for the server's final JSON raw byte. Do not continue to install unverified packages.

### 12.9 Unable to switch from desktop to MicroPython {#129-无法从桌面切换到-micropython}

The current configuration page does not have a running environment switch button. Please disconnect the development board, press and hold KEY2 to re-power it and temporarily enter MicroPython; if you need to change the default mode for each subsequent startup, press and hold KEY3 to power it for about 2 seconds. Short-pressing or long-pressing a key during system operation will not execute the current power switching process.

## 13. Maintenance and safety recommendations {#13-维护与安全建议}

- Run only one application at a time that uses the camera, VO, VENC, or UART2.
- Maintain stable power supply during OTA, video and system configuration savings.
- Do not modify or delete `/sdcard/app` The application model in the 2008-2009 budget is not intended to be used unless the full redeployment of resources is prepared.
- Regular backup `/data/dshanpi_photos` This is to avoid media files permanently filling the data partition.
- External UART must use a 3.3 V TTL level and ground.
- Production devices can only install OTAs that have been verified by signature; private keys cannot be stored on development boards, source code repositories, or download servers.
- AI inference results are used only for function demonstrations or upper-level business input. When used in scenarios such as driving, security, and medical, independent security policies and manual or sensor redundancy verification must be added.

## 14. Common Path Quick Check {#14-常用路径速查}

| Content | Device path |
| --- | --- |
| Desktop Apps and Resources | `/sdcard/app/` |
| Camera photos, videos and screenshots | `/data/dshanpi_photos/` |
| System settings | `/data/dshanpi_system.conf` |
| Camera settings | `/data/dshanpi_camera.conf` |
| Network Camera Setup | `/data/dshanpi_network_camera.conf` |
| CV Lite Parameters | `/data/dshanpi_cv_lite_params.conf` |
| Cloud Model Configuration, Models, and Test Charts | `/sdcard/` |

These paths are mainly used for maintenance and troubleshooting. Normal users should prefer to modify settings via the touch interface, and do not edit the configuration files directly while the system is running.
