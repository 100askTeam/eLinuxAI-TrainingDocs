
# 2. Use the IDE

## 1. Overview {#1-概述}

CanMV is based on the OpenMV project, and the CanMV IDE is essentially identical to the OpenMV IDE, mainly with changes to the connection and communication protocols, and the IDE is based on qtcreator.

![IDE](../../../../../../docs/CanaanK230/part5/${images}/ide.png)

CanMV IDE version 4.0.5 or later required for K230, available at [Here.](https://github.com/kendryte/canmv_ide/releases) Download.

Users can also choose to use [OpenMV IDE](https://github.com/openmv/openmv-ide/releases) However, OpenMV IDE can only connect to K230 and not K210, and using OpenMV IDE connections above version 4.0 can achieve higher image display frame rates.

## 2. Quick start {#2-快速上手}

### 2.1 Connecting the development board {#21-连接开发板}

Connect the USB port of the development board to the computer, click the connect button in the lower left corner of the interface, and wait for the connection to be completed.

![IDE connect](../../../../../../docs/CanaanK230/part5/${images}/ide-2.png)

If you are using the OpenMV IDE, you can also click the connect button in the lower left corner.

![OpenMV IDE connect](../../../../../../docs/CanaanK230/part5/${images}/openmv-ide-connect.png)

### 2.2 Running Python code {#22-运行-python-代码}

The code is executed by clicking on the run button in the lower left corner of the editor. The code is executed by clicking on the run button in the lower left corner of the editor. `print('cool')` I'm not sure what the serial terminal is. `cool`。

![Run](../../../../../../docs/CanaanK230/part5/${images}/ide-4.png)

### 2.3 Save code and files to the development board {#23-保存代码和文件到开发板}

Click on the menu bar `工具` or `Tools` There are two options for saving the file to the development board `/sdcard`.

The first option saves the currently open script file as fixed `main.py` It will run when CanMV starts.

Option 2 `保存文件到CanMV Cam` The file can be saved to a specified path on the development board. Note that since only the path on the SD card is read-writeable, the actual path is `/sdcard/<填写的路径>`

![Save](../../../../../../docs/CanaanK230/part5/${images}/ide-5.png)

### 2.4 Displaying images in the IDE {#24-在-ide-中显示图像}

When enabled, display output (i.e. call `display.init()` The IDE displays the same image as LCD or HDMI, or you can use the image class to call the image object. `compress_for_ide()` The method sends the specified image to the IDE for display, and if the image source is a camera and the pixel format is YUV420SP, the image is automatically encoded using a hardware encoder, which occupies the 4th channel of the VENC module. `Media/camera_480p.py`

![IDE Display Image](../../../../../../docs/CanaanK230/part5/${images}/ide-1721614529948-27.png)

### 2.5 Update resources {#25-更新资源}

When new resources (examples and kmodel, etc.) are available, the IDE prompts for updates in a dialog box when it is started, and the update can be done by clicking the "Install" button.

![Resource updates](../../../../../../docs/CanaanK230/part5/${images}/ide-update.png)