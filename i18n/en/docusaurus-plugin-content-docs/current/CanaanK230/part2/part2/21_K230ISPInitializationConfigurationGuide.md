---
sidebar_position: 21
---

# Configure K230 ISP initialization

## 1. K230 ISP initialization configuration overview {#1-k230-isp初始化配置概述}

The image is fine-tuned. The resulting ISP configuration parameters, Need to write to the corresponding sensor initialisation profile. When it's on, it's on. The ISP automatically calls the settings in these configuration files to complete their initialization. When the module adapts itself to the performance of the function, The ISP will be run according to the configuration of the module ' s self-adaptation function. The initialization configuration of the ISP has three files: xml, manaual.json and auto.json. If sensor can select different resolutions, all three profiles are required at different resolutions. These profiles are stored in the directory &#92;k230_sdk&#92;src&#92;big&#92;mpp&#92;userapps&#92;src&#92;sensor&#92;config.

## 2. xml files {#2-xml文件}

### 2.1. Overview {#21-概述}

The xml file can be generated using the K230 ISP Calibration Tool (K230ISPCalibrationTool.exe), and all modules in the tool must be calibrated to obtain complete calibration data.

The data contained in the xml file has two sources:

- Calibration results obtained with the Calibration Tool
- Professional data files provided in the tool release package

The location of the calibration data and calibration parameter file, as shown in the table below:

| Calibration data                      | Generate method or parameter files     | Location of calibration parameter file                                            |
| ----------------------------- | ---------------------- | ----------------------------------------------------------- |
| Auto White Balance            | Calibration Tool       | sensor/lens/sample/AWB/                                     |
| Black Level Calibration       | Calibration Tool       | sensor/lens/sample/BlackLevel/                              |
| Chromatic Aberration          | Calibration Tool       | sensor/lens/sample/Calibration Tool/ChromaticAberration/    |
| Color Calibration             | Calibration Tool       | sensor/lens/sample/Calibration Tool/ColorReproduction/      |
| Defect Pixel Color Correction | dpcc_para.txt          | sensor/lens/sample/Calibration Tool/DefectPixel/            |
| Auto Exposure Calibration     | aec_para.m; k_para.txt | sensor/lens/sample/Calibration Tool/ExposureCalibration/    |
| HDR                           | hdr_para.txt           | sensor/lens/sample/Calibration Tool/HDR/                    |
| Lens Shading Correction       | Calibration Tool       | sensor/lens/sample/Calibration Tool/LensShading/            |
| Noise Calibration             | Calibration Tool       | sensor/lens/sample/Calibration Tool/Noise/                  |
| Photo Response Linearity      | degamma_para.txt       | sensor/lens/sample/Calibration Tool/PhotoResponseLinearity/ |

### 2.2 Creating a calibration file folder for calibration parameters {#22-为校准参数创建校准文件文件夹}

Create folders for each resolution by following the steps below:

1. Create a folder with the sensor name (e.g. /OV9732)
2. Create a folder using the lens name (e.g. /2MP)
3. Create a folder with the sample name (e.g. /01_30)
4. Create subfolders for each calibration function (as shown below)
   ![Create a folder](../../../../../../../docs/CanaanK230/part2/part2/${images}/xml_04.png)
5. Copy the calibration parameter file to the corresponding parameter folder

For each resolution, examples are as follows:

- sensor
  - lens
    - sample
      - AWB
        - AWB parameters.txt
        - AWB parameters.mat
      - BlackLevel
        - BLS parameters.txt
      - …

### 2.3 Generate XML Files Using the K230 ISP Calibration Tool {#23-使用k230-isp-calibration-tool生成xml文件}

After copying all calibration parameter files to the appropriate folder, open the K230 ISP Calibration Tool and generate the xml file.

Click the “7. XML Generator” button on the main interface as shown below:

![Main interface](../../../../../../../docs/CanaanK230/part2/part2/${images}/xml_01.png)

The XML Generator dialog box pops up as shown:

![Select to generate XML file](../../../../../../../docs/CanaanK230/part2/part2/${images}/xml_02.png)

Select the correct calibration directory address in the Data Location field, select the sensor folder created in the Sensor field, select the lens folder created in the Lens field, and select the sample folder created in the Data field.

Enter the correct width and height of the image in the Resolution field, select XML in the Format field, enter the name of the creator in the Creator field, and click Manually Generate to generate an XML subdirectory under the selected lens folder, where the .xml file will be generated.

![XML folder](../../../../../../../docs/CanaanK230/part2/part2/${images}/xml_03.png)

The generated xml file is renamed by the xml name entered in the K230 SDK code (e.g. ov9732-1280x720.xml) and placed in the config directory, so that it can be correctly called by the K230 SDK.

### 2.4 AWB parameter K_Factor {#24-awb参数k_factor}

In the awb subsection of the xml file there is a K_Factor parameter that needs to be calibrated separately and filled in manually. This parameter feeds the light sensitivity of the camera module.

In the AWB algorithm, the environment is outdoor is distinguished by: `Exp*K_Factor <=0.12（Exp为曝光量）`。

For example, 2000 lux as the ambient illumination division point for outdoor and transition, to obtain the exposure value for the required illumination `(ET * gain)`, then the following can be calculated: `K_Factor = 0.12 / (ET*gain)`。

## 3. manual.json file {#3-manualjson文件}

The manual.json file must be created manually. Please refer to the imx335-2592x1944_manual.json file to create a manual.json file for the required sensor resolution.

### 3.1 CHdrv2

#### 3.1.1 Functional description {#311-功能描述}

This module is for setting the HDR mode parameters that are not included under other ISP modules.

#### 3.1.2 Main parameters {#312-主要参数}

| Parameters           | Type and valid range      | Description                                                         |
| -------------- | ------------------- | ------------------------------------------------------------ |
| base_frame     | int 0~1             | 0: S frame is the reference frame; 1: L frame is the reference frame. Recommended setting is 0.                |
| bls_out        | int[4]              | Black level out is configured by default to &#91;0,0,0,0&#93;, setting value based on ISP 12bits    |
| bypass         | bool                | false: Through HDR module true: Without HDR module                       |
| bypass_select  | int 0~2             | 0: HDR module output L frame; 1: HDR module output S frame; 2: HDR module output VS frame     |
| color_weight   | int[3] 0~255        | color_weight stitch_color_weight0+stitch_color_weight1&#42;2+stitch_color_weight2=256 recommended setting is &#91;255, 0, 1&#93; |
| enable         | bool                | false: HDR does not enable true: HDR enables                               |
| extend_bit     | int[2] -1~8         | Extended bit &#91;L/SFrame fusion, LS/VSFrame Merge&#93; is recommended to be set to &#91;-1, -1&#93;, automatically calculated; 0 to 8 for manual setting values. |
| ratio          | float[3] 1.0~256.0  | Exposure ratio &#91;long/short, short/very short, very short/exposure 3] |
| sensor_type    | int 0~6             | 0,1,2: L_12+S_12+VS_12 3: LS_16+VS_12 4,6: L_12+S_12 5: L_12+VS_12 |
| stitching_mode | int 0~1             | 0: Linear synthesis mode; 1: Nonlinear synthesis mode                           |
| trans_range    | float[6][2] 0.0~1.0 | The reference frame pixels are smaller than the starting value, and the composite frame pixel is a longer frame; The reference frame pixel is higher than the end value and the composite frame pixel is shorter; The reference true pixel is located between the two, and the composite frame is a combination of the longer frame and the shorter frame.  &#91;&#91;L+S_ref(L)_start, L+S_ref(L)_end&#93;, &#91;LS+VS_ref(LS)_start, LS+VS_ref(LS)_end&#93;, &#91;L+S_ref(S)_start, L+S+ref(S)_end&#93;, &#91;LS+VS_ref(VS)_start, LS+VS_ref(VS)_end&#93;, &#91;LSVS+E3_ref(LSVS)_start, LSVS+E3_ref(LSVS)_end&#93;, &#91;LSVS+E3_ref(E3)_start, LSVS+E3_ref(E3)_end&#93;&#93; |

In the above table:

| Frame number   | Description                 |
| ------ | -------------------- |
| L frame    | Long frame (exposure time)       |
| S-frame    | Short frame (exposure time)       |
| VS frame   | Very short frame (exposure time)   |
| LS frame   | L frame and S frame merge   |
| LSVS frame | Frame after LS frame and VS frame merge |

Please note that in K230 HDR mode, the K230 CSI (Camera serial interface) module does not support sensor data mode Hsync before Vsync, and each frame (L/S/VSThe Vsync is not overlapping when it is raised (valid data output).

### 3.2 CGreenEqu

Refer to section 3.7 of the K230 ISP Image Optimisation Guide.

### 3.3 CRgbIR

#### 3.3.1 Functional description {#331-功能描述}

This module is for input processing settings for RGBIR sensors.

#### 3.3.2 Main parameters {#332-主要参数}

| Parameters            | Type and valid range | Description                                                         |
| --------------- | -------------- | ------------------------------------------------------------ |
| bit             | int            | 12, fixed value                                                   |
| ccmatrix        | float[12]      | 3x4 color conversion matrix, converting RGBIR values to RGB values                        |
| dpcc_mid_th     | int            | Threshold value in DPCC channel                                             |
| dpcc_th         | int            | DPCC channel threshold                                                 |
| enable          | bool           | false: RGBIR submodule does not enable true: RGBIR submodule enables               |
| gain            | int[3]         | R/G/BChannel gain Default set to &#91;1,1,1&#93;                              |
| ir_threshold    | int            | IR high threshold If IR is above this value, the IR color influence factor is 0.              |
| irbayer_pattern | int            | RGBIR Array Type 0: BGGIR 2: RGGIR K230 only supports RGGIR and BGGIR array types, please set the data output of the RGBIR sensor to one of these two types. |
| l_threshold     | int            | Low IR threshold If the IR value is below this value, the IR color influence factor is 1.              |
| out_rgb_pattern | int            | Output RGB data arrangement type 3: BGGR does not need to be changed.                       |

### 3.4 CManualWb

Refer to the K230 ISP Image Optimisation Guide, section 3.12.

### 3.5 CCcm

Please refer to the K230 ISP Image Optimisation Guide, section 3.13.

### 3.6 CDgain

Please refer to section 3.3 of the K230 ISP Image Optimisation Guide.

### 3.7 CCpdv1

Please refer to the K230 ISP Image Optimisation Guide, Chapter 3.19.

### 3.8 Bls

#### 3.8.1 Functional description {#381-功能描述}

This module is used to set black level. The default bls function is on.

#### 3.8.2 Main parameters {#382-主要参数}

| Parameters | Type and valid range | Description                                                         |
| ---- | -------------- | ------------------------------------------------------------ |
| bls  | int[4]         | Black level &#91;bls_r, bls_gr, bls_gb, bls_b&#93;. Currently the driver only supports configuration of the same black level for all channels, the setting values are based on ISP 12bits |

### 3.9 CGamma64

Refer to section 3.14 of the K230 ISP Image Optimisation Guide.

### 3.10 CDpcc

Refer to section 3.8 of the K230 ISP Image Optimisation Guide.

### 3.11 CDpf

Refer to section 3.9 of the K230 ISP Image Optimisation Guide.

### 3.12 CLscv2

Please refer to section 3.2 of the K230 ISP Image Optimisation Guide.

### 3.13 CWdrv4

Refer to section 3.6 of the K230 ISP Image Optimisation Guide.

### 3.14 C3dnrv3_1

Please refer to the K230 ISP Image Optimisation Guide, section 3.10.

### 3.15 CCproc

Please refer to the K230 ISP Image Optimisation Guide, section 3.18.

### 3.16 CEEv1

#### 3.16.1 Functional description {#3161-功能描述}

The module contains three subblocks CA, DCI and EE.

#### 3.16.2 Main parameters {#3162-主要参数}

Please refer to K230 ISP Image Optimisation Guidelines, sections 3.15 (EE), 3.16 (CA) and 3.17 (DCI).

### 3.17 CDmscv2

#### 3.17.1 Functional description {#3171-功能描述}

The module contains two subblocks, CAC and DMSC.

#### 3.17.2 Main parameters {#3172-主要参数}

For CAC parameter settings, refer to K230 ISP Image Optimisation Guide, Chapter 3.20. For DMSC parameter settings, refer to K230 ISP Image Optimisation Guide, Chapter 3.11.

## 4. auto.json file {#4-autojson文件}

The auto.json file must be created manually. Please refer to the imx335-2592x1944_auto.json file to create the auto.json file for the required sensor resolution.

### 4.1 AdaptiveAe

#### 4.1.1 Functional description {#411-功能描述}

This module parameterizes AE control and AE adaptive functions.

#### 4.1.2 Main parameters {#412-主要参数}

| Parameters                  | Type and valid range             | Description                                                         |
| --------------------- | -------------------------- | ------------------------------------------------------------ |
| enable                | bool                       | Auto Exposure Enable switch. false: Turn off auto exposure true : Enable auto exposure   |
| semMode               | int 0~2                    | Scene Mode 0: Scene Assessment Off Mode 1: Scene Assessment Fixed Mode 2: Scene Assessment Dynamic Mode |
| antiFlickerMode       | Int 0~3                    | Anti-interference working mode 0: Off 1: 50Hz 2: 60Hz 3: User defined    |
| setPoint              | float 0~255.0              | Set the brightness target value for AE                                           |
| tolerance             | float 0~100.0              | Sets the percentage lock range of AE brightness target value                             |
| dampOver              | float 0~1.0                | Damper factor for smoothing AE convergence during overexposure                             |
| dampOverGain          | float 0~128.0              | Gain factor for convergence acceleration outside the clip range during AE overexposure, the greater the value, the faster the convergence       |
| dampOverRatio         | float 1.0~4.0              | AE overexposure clip out of range proportional factor, the smaller the value, the faster the convergence                 |
| dampUnder             | float 0~1.0                | Damper factor for smoothing AE convergence during underexposure                             |
| dampUnderGain         | float 0~16.0               | Gain factor for convergence acceleration outside the clip range when AE is underexposed, the greater the value, the faster the convergence       |
| dampUnderRatio        | float 0~1.0                | AE underexposure clip range ratio factor, the greater the value, the faster the convergence                   |
| motionFilter          | float 0~1.0                | Motion smoothing parameters for calculation of the motion factor under adaptive models for AE scenario assessment   |
| motionThreshold       | float 0~1.0                | Motion discrimination threshold                                                 |
| targetFilter          | float 0~1.0                | Smoothing factor of the brightness target value of AE, the greater the value, the faster the change                   |
| lowLightLinearRepress | float[20] 0~1.0            | Target brightness suppression ratio corresponding to the current gain step in linear mode               |
| lowLightLinearGain    | float[20] 0~255.0          | Gain value corresponding to the current gain order in the linear model                         |
| lowLightLinearLevel   | int 0~19                   | Total gain orders in linear mode                                       |
| lowLightHdrRepress    | float[20] 0~1.0            | Target brightness suppression ratio corresponding to the current gain step in the wide dynamic mode             |
| lowLightHdrGain       | float[20] 0~255.0          | Gain value corresponding to the current gain step in the broad dynamic model                       |
| lowLightHdrLevel      | int 0~16                   | Total gain orders in wide dynamic mode                                     |
| wdrContrastMax        | float 0~255.0              | AE Scene Assessment calculates maximum contrast value of AE setpoint under adaptive mode          |
| wdrContrastMin        | float 0~255.0              | AE Scene Assessment Calculates Minimum Contrast Value for AE Setpoint in Adaptive Mode          |
| frameCalEnable        | bool                       | Exposure frame interval enables the switch. true : Enables exposure frame interval function false : Disables exposure frame interval function |
| autoHdrEnable         | bool                       | True: In HDR mode, automatically calculate the current frame HDR ratio. False: In HDR mode, use a fixed HDR ratio. |
| roiNumber             | int                        | Current ROI window serial number                                              |
| roiWindow             | float (fx,fy,fw,fh,weight) | Weighting of the starting point coordinates (x,y), width, height, and brightness of the current ROI window             |
| expV2WindowWeight     | float[32x32] 0~255         | Exposure weights for each subblock                                               |

### 4.2 Awbv2

### 4.2.1 Functional description {#421-功能描述}

This module parameterizes the awb adaptive function.

### 4.2.2 Main parameters {#422-主要参数}

| Parameters        | Type and valid range             | Description                                                    |
| ----------- | -------------------------- | ------------------------------------------------------- |
| enable      | bool                       | true : Enable AWB false : Disable AWB                           |
| mode        | int 0,1                    | 0: AWB 1: AWB METEDATA                                  |
| useCcMatrix | bool                       | true : Enable CCM Adaptive false : Disable CCM Adaptive              |
| useCcOffset | bool                       | true : Enable CCM offset adaptation false : Disable CCM offset adaptation |
| useDamping  | bool                       | true : Enable AWB dampening change false : Disable AWB dampening change           |
| roiNumber   | int                        | Current ROI window serial number                                         |
| roiWindow   | float (fx,fy,fw,fh,weight) | Starting point coordinates (x,y), width, height and AWB weights of the current ROI window         |

### 4.3 Af

#### 4.3.1 Functional description {#431-功能描述}

This module is used to parameterize AF functions. This module is not yet active.

#### 4.3.2 Main parameters {#432-主要参数}

| Parameters                 | Type and valid range   | Description                                                         |
| -------------------- | ---------------- | ------------------------------------------------------------ |
| enable               | bool             | false: AF off true : AF enabled                                  |
| mode                 | int              | 0: General AF mode (other AF modes are planned)                           |
| weightWindow         | float[3] 0~255.0 | Set weight values for the three statistics windows used for sharpness calculations                     |
| cMotionThreshold     | float 0~1.0      | Not in use yet, to be used for motion detection                                     |
| cPointsOfCurve       | int 1~20         | The number of points equal to the AF creep algorithm. The larger the value, the slower the focus speed; the smaller the value, the faster the focus speed, but moving steps longer than this will cause some focus inaccuracy. |
| cStableTolerance     | float 0~1.0      | The threshold at which AF moves from the locked state to the defocus state. The smaller this value, the more easily the defocus moves into the refocus state. |
| focalFilter          | float[5] 0~1023  | Not yet used                                                     |
| shapFilter           | float[5] 0~1023  | Not yet used                                                     |
| focalStableThreshold | float 0~1.0      | Focus on the threshold for entering the locked state. The smaller the value, the more difficult it is to enter the locked state           |
| maxFocal             | int 0~1023       | Maximum motor position AF calibrated                                         |
| minFocal             | int 0~1023       | AF calibration of the minimum motor position                                         |
| cMseTolerance        | float 0~1.0      | Not yet used                                                     |
| cPdConfThreshold     | float 0~1023.0   | Not used                                                       |
| PdFocal              | int -254~254     | Not used                                                       |
| PdDistance           | int 1~254        | Not used                                                       |
| PdShiftThrehold      | float 0~1.0      | Not used                                                       |
| PdStablecountMax     | uint8 1~10       | Not used                                                       |
| PdROIIndex           | uint8 0~48       | Not used                                                       |

### 4.4 ALscv2

#### 4.4.1 Functional description {#441-功能描述}

This module parameterizes the adaptive functionality of the LSC.

#### 4.4.2 Main parameters {#442-主要参数}

| Parameters      | Type and valid range  | Description                                                         |
| --------- | --------------- | ------------------------------------------------------------ |
| enable    | bool            | false: Turn off ALSC true: Enable ALSC                               |
| damping   | float           | Damping factor for smoothing the LSC curve changes of ALSC                        |
| interMode | int 0~2         | 0: Adaptive adjustment based on gain value 1: Adaptive adjustment based on color temperature 2: Adaptive adjustment based on gain value and color temperature |
| hdr       | bool            | false: Indicates that the group is set to the settings in linear mode true: Indicates that the group is set to the settings in HDR mode. |
| gain      | float[20]       | Gains corresponding to each stage                                             |
| strength  | float[20] 0~1.0 | The intensity of the LSC retention corresponding to each stage gain value                                |

### 4.5 Other {#45-其它}

This section provides a unified introduction to other adaptive function modules.

The parameters of these adaptive function modules are usually divided into two parts by the brackets "&#91;" in the "tables" tag, in which the outside brackets are all enable parameters of the boolean type, and the inside brackets are parameters that participate in the adjustment of the adaptive function.

#### 4.5.1 Parameter description outside of tables {#451-tables外的参数说明}

In these function modules, the following three parameters are usually included outside of tables:

| Parameters        | Type | Description                                                   |
| ----------- | ---- | ------------------------------------------------------ |
| disable     | bool | Can be fixed to false                                      |
| enable      | bool | false: off; true: enables adaptive module functionality to be set to the required value |
| forcecreate | bool | Can be fixed to true                                       |

In the A3dnrv3 module, there are two parameters outside of tables:

| Parameters   | Type | Description                                                         |
| ------ | ---- | ------------------------------------------------------------ |
| nlm_en | bool | Non-local mean-value noise reduction enable switch, recommended to set to true                       |
| tnr_en | bool | Time-domain noise reduction enables switching. Since the K230 ISP tnr is actually controlled by external command parameters, it can be fixed to false |

#### 4.5.2 Parameter description in tables {#452-tables内的参数说明}

In the functional module, there are two parameters:

| Parameters | Type and valid range | Description                                                         |
| ---- | -------------- | ------------------------------------------------------------ |
| hdr  | bool           | false: Indicates that the group is set to the settings in linear mode true: Indicates that the group is set to the settings in HDR mode. |
| gain | float[20]      | Gains corresponding to each stage                                             |

For other adaptive function parameters, refer to the corresponding function section in the K230 ISP Image Optimization Guide.

The gain can be divided into up to 20 orders from the lowest (usually 1x) to the highest, each of which requires a corresponding gain value in the gain array.

It should be noted that each adaptive module can be customized with different numbers of steps according to its adaptive needs, up to a maximum of 20 steps.

All parameters involved in adaptation in the same adaptive function module are array sized by the order of the gain, and each stage should be set to an appropriate value based on the corresponding co-order gain size.