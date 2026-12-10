---
sidebar_position: 20
---

# Tune K230 ISP image quality

## 1. K230 ISP image optimization overview {#1-k230-isp图像调优概述}

In the image optimization, brightness, color, contrast, clarity are the main areas of our focus. Through the calibration of the sensor and lens and the ISP submodule joint optimization to make the overall brightness of the image reasonable, the image color reproduction accurate, the image clarity good, no obvious noise, high contrast of the image, the whole looks more transparent.

The overall image optimization process is shown in the following diagram:

![flow](../../../../../../../docs/CanaanK230/part2/part2/${images}/01.png)

The K230 ISP pipeline is shown in the following diagram: ![flow](../../../../../../../docs/CanaanK230/part2/part2/${images}/K230_isp-pipe-line.jpg)

Please note:

- In the K230 HDR mode, the K230 CSI (Camera serial interface) module does not support sensor data mode Hsync before Vsync, and each frame (the 1st frame) is displayed in the HDR mode.L/S/VSThe Vsync is not overlapping when it is raised (valid data output).
- When enabling TNR in 3DNR, the ISP requires sensor Hblank not less than 180 pixel clocks (recommended setting is not less than 256 pixel clocks), recommended: Frame length – Active lines &#62;=92 lines.

## 2. Calibration {#2-标定}

### 2.1. Overview {#21-概述}

The calibration tool (K230ISPCalibrationTool.exe) is used to perform parameter calibration of the 6 ISP modules: BLC, LSC, CC, AWB, Noise Profile, CAC.

The modules are calibrated in the following order:

![flow](../../../../../../../docs/CanaanK230/part2/part2/${images}/02.png)

Before using the calibration tool (K230ISPCalibrationTool.exe), the user must pre-install MATLAB Runtime (R2023a). Download address: https://ssd.mathworks.com/supportfiles/downloads/R2023a/Release/0/deployment_files/installer/complete/win64/MATLAB_Runtime_R2023a_win64.zip

The main interface of the calibration tool is shown in the following figure.

![image-20230821114715137](../../../../../../../docs/CanaanK230/part2/part2/${images}/03.png)

Clicking on the corresponding module button will jump directly to the calibration interface of each module and start calibration.

### 2.2 Black level correction

#### 2.2.1 Principles and meaning of black level calibration {#221-黑电平标定的原理及意义}

When analog signals are weak, they may not be detected.A/DThe sensor is also capable of detecting the light from the background, which is a very important feature of the camera.A/DBefore conversion, the analog signal is given a fixed offset, ensuring that the digital output signal retains more image details. The black level correction module is calibrated to determine the specific value of this offset. The subsequent ISP processing module must first subtract the offset value to ensure linear consistency of the data. If the sensor's black level parameters have not been obtained beforehand, or if more accurate black level values are required, black level calibration is performed.

#### 2.2.2 Black level calibration captures RAW images {#222-黑电平标定采集raw图}

The steps for obtaining the RAW image during black level calibration are as follows:

1. The module is in a completely dark environment (e.g., black cloth covering the lens) to ensure that no light enters the sensor;
2. Set the sensor exposure mode to manual;
3. 12 RAW images were acquired at different Gain values (1x, 2x, 3x, 4x) and different integration time combinations (0.01ms, 0.02ms, 0.03ms);
4. The image is saved in a folder named Gain_4_T_0.03 (Gain_4_T_0.03 means exposure gain = 4, exposure time = 0.03s), and the other exposure times and Gain are named analogously.

#### 2.2.3 Start calibration with calibration tool {#223-使用标定工具开始标定}

When clicking on the "Black level correction" in the main interface, the tool will pop up a dialog box as shown.

![image-20230821145452924](../../../../../../../docs/CanaanK230/part2/part2/${images}/04.png)

Operational steps:

1. Click on the "Select" button to select the folder where you want to save the RAW image;
2. Align Pos text box: fill in the RAW’s bayer pattern;
3. Set the Bit Width of the input and output;
4. Set resolution: width and height of the image;
5. Click the OK button to perform the calibration.

Of which:

1. Combine Channel text box: If checked, indicates that the user receives BLC as the combined measurement of the four channels R, Gr, Gb, B.
2. Normal File Out / Extended File Outy: If Normal File Out is checked, the output is blc_para.txt; if Extended File Out is checked, the output is R, Gr, Gb, B channels BLC with different exposure time and gain.

After calibration, the graph of Black Level vs Integration Time is shown in the following figure.

![image-20230821152200148](../../../../../../../docs/CanaanK230/part2/part2/${images}/05.png)

### 2.3 Lens shading Correction

#### 2.3.1 Basic principles and significance of LSC calibration {#231-lsc标定的基本原理及意义}

The purpose of LSC calibration is to eliminate dark corners in the image caused by uneven optical refraction of the lens. In lens shading, the brightness decrease from the center of the target point to the edge of the lens is in accordance with the cosine quadrilateral law, and the calibration results can effectively reflect the brightness decrease trend. The calibration results are stored in a 32x16 grid, and the brightness of the image regions is restored to the target point brightness. LSC calibration includes the calibration of luminance shading and color shading. Because the color shading characteristic curves are different at different color temperatures, in order to meet the correction requirements for color shading at different color temperatures, the LSC must be calibrated at different color temperatures.

#### 2.3.2 LSC calibration captures RAW images {#232-lsc标定采集raw图}

Matters to be considered before the acquisition of raw maps:

- Adjust the AE target brightness setting so that the average center brightness of the image is about 80% of the maximum value (e.g. 8bit: 255)
- The light source environment of the LSC capture object requires a flat and uniform light source with brightness distribution, while the capture object must remain smooth without texture, so the DNP lamp box can be chosen as the LSC calibrating scene for RAW image acquisition.

The steps for obtaining the RAW image during LSC calibration are as follows:

1. The lens of the control equipment is directed towards the target area of the DNP lamp box and ensures that the environment is not disturbed;
2. Open the DNP lamp box, cut the color temperature light source to D65 and illuminate the lamp box appropriately;
3. Acquisition of a raw image;
4. Switch the light source of the DNP lamp box (D50, TL84, F12, A) and repeat steps 2-3.

#### 2.3.3 Start calibration with calibration tools {#233-使用标定工具开始标定}

When clicking on the "Lens Shade correction" in the main interface, the tool will pop up a dialog box as shown.

![image-20230821163641202](../../../../../../../docs/CanaanK230/part2/part2/${images}/06.png)

Operative steps:

1. In area 2, select the RAW image's bayer pattern order, fill in the image width and height and bit width, select the type of lsc correction you want (Color Shading or Lumia&Color Shading), select the corresponding color temperature light source in the CCT drop-down box, and fill in the Black Level Offset values for each channel in the offset Subtration box;
2. Click on the “load image” button in area 1 to import the RAW image to be calibrated;
3. Area 3 is for the settings of the LSC grid nodes. First, determine the number of grids, K230 ISP LSC hardware statistics are 32x16 grids, so you can select "33Full x 17Symm knots" for calibration; if you want to use ISP ALSC functionality, check "ALSC uniform..."; if you check "Automatic initial knot positioning", ALSC functionality will not be enabled in auto.json.
4. Area 4 may select the maximum calibration ratio for the centre/edge corner;
5. Area 5 may set the compensation ratio for the edge angles (if set to 80 per cent, it means that the brightness of the edge angle to be calibrated is calibrated to 80 per cent of the central brightness);
6. Other settings can be left as default configuration;
7. Click “Start” to start calibration and save LSC data;
8. Area 6 allows you to select the LSC data that you want to apply to the image, preview the calibration effect, and click "save image to file" to save the PNG image of each light source.

Note: When setting the compensation ratio in step 5, it should be determined according to the severity of the lens shading. When the lens shading is severe, the four corners of the compensation gain is large, which is likely to lead to larger quadrangle noise. In this case, the compensation ratio should be reduced to achieve the purpose of optimizing quadrangle noise.

### 2.4 Color Correction

#### 2.4.1 CCM calibration principle {#241-ccm标定原理}

CCM calibration is based on the actual color information of the 24-color blocks captured by the sensor being compared to its expected values, and a 3x3 CCM matrix is calculated. The 3x3 matrix of CCM converts the sensor's color space to the sRGB standard color space.

#### 2.4.2 CC calibration captures RAW images {#242-cc标定采集raw图}

The steps for obtaining the RAW image during CC calibration are as follows:

1. The 24-color card can be placed inside the standard light box (the lens is straight against the color card for RAW image acquisition) or at the bottom of the light box (the lens is at a 45-degree angle with the 24-color card for RAW image acquisition);
2. Open the standard lamp box, select the D65 light source and adjust the illuminance of the lamp box;
3. Adjust the lens to the distance and position of the 24-color card, ensuring that the 24-color card covers the image range2/3Left or right;
4. Adjust the AE target brightness setting to ensure that the average brightness of the RAW image is around 50;
5. Acquisition of a raw image;
6. Switch light sources (D50, TL84, F12, A), repeat step 5;
7. Keeping the lens in the same position, the 24-color card is removed and a raw image of the gray wall background inside the lamp box is taken under five light sources.

#### 2.4.3 Start calibration with calibration tool {#243-使用标定工具开始标定}

When clicking on the "Color Correction" in the main interface, the tool will pop up a dialog box as shown.

![image-20230822111931692](../../../../../../../docs/CanaanK230/part2/part2/${images}/07.png)

The operational steps are as follows:

1. In area 1, set the width, height, bit width, black level offset, bayer pattern of the raw image;
2. Click on the “Load” menu and import the palette color reference file CC_Standard.cxf (Load sRGB References, the file is located in the Canaan.Calibration.Samples&#92;Data&#92; directory of the calibration tool), the 24-color card RAW (Load Color Checker Image), the grayscale background RAW (Load Background Image);
   Import reference palettes, in addition to importing CC_Standard.cxf through &quot; Load sRGB References &quot; , the customer-defined reference palettes Lab values can also be obtained through the &quot; Load Lab-Customer References &quot; option under the &quot; Load &quot; menu; Alternatively, by selecting "Load References Image" from the "Load" menu, inserting the reference palette image, and then selecting "Select Reference Color Check" from the "Function" menu, moving the mouse control cross line to the center of the four color blocks in the upper, lower, left and right corners of the highlighted palette, and clicking the mouse, the reference palette area can be specified.
3. Click the &quot; LSC &quot; button to import the calibrated LSC parameter file;
4. Configuration of calibration parameters;
   - Set Gamma
   - Check the CIELAB reference
   - Configuring 24 color block weights
   - Setting Preferred Light Source
   - Sets the output saturation, default is 1
5. Select the mode of selection of the 24 colour blocks (automatic, semi-automatic, manual) in the drop-down menu in area 3;
   In semi-automatic mode, the cross-section can be controlled by moving the mouse to the centre of each of the four color blocks in the upper, lower, and right corners of the palette, and the reference palette area can be specified by clicking on the mouse.
6. Click "Caibrate" to start calibration.

### 2.5 Auto White Balance

#### 2.5.1 Basic principles and significance of AWB calibration {#251-awb标定的基本原理及意义}

AWB calibration, i.e. based on the sensor white point characteristics under several standard light sources (R/G, B/GThe purpose of AWB calibration is to enable the camera to automatically recognize and adapt to various color temperature light source conditions, to ensure that white and other colors are accurately reproduced in the image.

#### 2.5.2 Start calibration with calibration tools {#252-使用标定工具开始标定}

When clicking on the "Auto White Balance" in the main interface, the tool pops up with a dialog box as shown.

![image-20230822142135073](../../../../../../../docs/CanaanK230/part2/part2/${images}/08.png)

The operational steps are as follows:

1. Click the file button to import the sensor spectral sensitivity file, as shown in the figure below;

   ![image-20230822152530065](../../../../../../../docs/CanaanK230/part2/part2/${images}/09.png)

   Note: If the user does not have a sensor spectral sensitivity file, the default toolkit OV2775_sensitivity.txt (located in the calibration tool's Canaan.Calibration.Samples&#92;Data&#92; directory) is used. Since AWB calibration now does not depend on the sensor spectral sensitivity file, any sensor spectral sensitivity file can be imported to avoid affecting later operations.

2. Click on the illumination button, import the light source file CIE_Illuminants.cxf (the file is located in the Canaan.Calibration.Samples&#92;Data&#92; directory of the calibration tool), and select the light sources to be calibrated (at least 3), as shown in the figure. Click on the OK button, the spectral emission of each light source will be displayed on the left side of the figure, and the slider will divide the light sources into indoor and outdoor.

   ![image-20230822152740591](../../../../../../../docs/CanaanK230/part2/part2/${images}/10.png)

   ![image-20230822154937933](../../../../../../../docs/CanaanK230/part2/part2/${images}/11.png)

3. Click on the “AWB V2+ Calibration” button (in the old version of the calibration tool, click on the “Start Calibration” button) and select the parameter files for each light source generated by CC calibration according to the red box shown in the figure;

   ![image-20230822155713505](../../../../../../../docs/CanaanK230/part2/part2/${images}/12.png)

4. Check the “White Points Evaluate” box and select an image for the white point prediction;

5. Click the “Gain Region Modifier” button, select the PNG images of the light sources saved in the LSC calibration, as shown in the figure, click “OK” to proceed to the next step;

   ![image-20230822162343131](../../../../../../../docs/CanaanK230/part2/part2/${images}/13.png)

6. Define the starting range size of the gain polygon as shown in the figure and click the OK button to proceed to the next step;

   ![image-20230822162723170](../../../../../../../docs/CanaanK230/part2/part2/${images}/14.png)

7. Manually adjust the range of the orange box (near white area) and the black box (all falling into the black box are recognized as white points) by using the buttons in the red box area, adjusting the range of the black box to include all selected light source white points, as shown in the figure. Save the data, and if the test fails, re-adjust the range of the polygon.

   ![image-20230822164058879](../../../../../../../docs/CanaanK230/part2/part2/${images}/15.png)

#### 2.5.3 Calibration of the AWB parameter K_Factor {#253-awb参数k_factor的标定}

In the AWB algorithm, the environment is outdoor is distinguished by: `Exp*K_Factor <=0.12（Exp为曝光量）`。

For example, if 2000 lux is used as the split point between ambient illumination in outdoor and transition, the exposure value (ET &#42; gain) for that illumination can be calculated as follows: K_Factor = 0.12 / (ET &#42; gain).

### 2.6 Noise Calibration

#### 2.6.1 Principles and Meaning of Noise Profile Calibration {#261-noise-profile标定的原理及意义}

Noise Profile Calibration involves quantitative measurement and description of the noise characteristics produced by sensors under different conditions. This is because when sensors work under different light, temperature or ISO settings, they produce different types and magnitudes of noise. Understanding the characteristics of these noises is key to effective noise reduction or correction.

#### 2.6.2 Noise Profile Calibration for RAW Data Acquisition {#262-noise-profile标定采集raw图}

The steps for obtaining the RAW image during CC calibration are as follows:

1. Place the black and white gradient test card inside the standard lamp box and open the box to select the D50 color temperature light source;
2. AE was switched off, manual exposure mode was activated and two sets of 30 RAW images were captured;
   - Light group: adjust the lightbox brightness, keep exposure time, keep gain 1x unchanged, keep the gradient card black area at the middle grayscale value;
   - Dark group: adjust the lightbox brightness, keep the exposure time, keep gain 1x unchanged, and keep the gradient white area at the middle grayscale value.

#### 2.6.3 Start calibration with calibration tools {#263-使用标定工具开始标定}

When clicking on the "Noise Calibration" in the main interface, the tool will pop up a dialog box as shown.

![image-20230822170824745](../../../../../../../docs/CanaanK230/part2/part2/${images}/16.png)

The operational steps are as follows:

1. Set the width, height, bit width and black level offset of the raw image;
2. Click the &quot; flie &quot; button to import two sets of light and dark RAW series;
3. Click on the “ROI” button to set the ROI of the image;
4. Adjust the parameters. For Lowlight histograms, take the histogram region from Lower range to Split point; For the Highlight histogram, take the histogram of the Split point to the Higher ranger, both overlapping areas, should basically cover all value ranges from 0 to 255 (8bit bit width). For the split point and high range value points, the reserved areas of highlight and lowlight should be selected so that they conform to the Poisson distribution. Lower range &#62;= black level if black level offset is set;
5. Gamma correction and Model Fitting are not required;
6. Click on “Evaluate Measures”;
7. Click "Fit to Model" to complete the noise calibration and save the results.

### 2.7 Chromatic Aberration Correction

#### 2.7.1 Principles and significance of CAC calibration {#271-cac标定的原理及意义}

Chroma aberration is a common optical defect that occurs when the lens is unable to concentrate all coloured light rays in the same focus. This usually results in red-green or blue-violet color shifts at the edges of the image. To correct this shift, we need to perform CAC correction. By analyzing captured image data, a mathematical model can be built to describe chromatic aberration. Once the model is established, corrective parameters can be determined, which will be used to correct chromatic aberration.

#### 2.7.2 CAC calibration captures RAW images {#272-cac标定采集raw图}

The steps for obtaining the RAW map during CAC calibration are as follows:

1. Place the checkerboard or dot pattern on the inside wall of the standard lamp box and open the box to select a light source with a colour temperature of D50;
2. Adjust the AE setting so that the minimum value of the black block point is greater than the BLC value and the maximum value of the white area is no greater than 208;
3. Take a raw image and save it.

#### 2.7.3 Start calibration with calibration tools {#273-使用标定工具开始标定}

When clicking on the "Chromatic Aberration Correction" in the main interface, the tool will pop up with a dialog box as shown.

![image-20230822192525126](../../../../../../../docs/CanaanK230/part2/part2/${images}/17.png)

The operational steps are as follows:

1. Click the “Demosaic&Filter” button and set the Bayer pattern format;

2. Clicking the &quot; load image &quot; button loads the raw image and displays it in the preview window;

3. Set the parameters under the "Demosaic & Filter" interface;

   Since the CAC module is after demosaic, the tool implements a simple demosaic function here first.

   - ISP_demosaic_threshold: The default value of the threshold is set to 4. The higher the value, the fewer edges the edge detection algorithm detects, a lower value will result in more edges being detected, and a value of 255 means that edge detection is completely disabled.
   - Simulate 2 additional Line Buffers: Allows the user to extend the vertical offset. This allows the vertical vector clipping to be set to +-3. In this case, the color reduction filter is not applied and is not checked by default.
   - Filter stage1 select：
   - Sharpen Level：
   - Denoise Level：
   - Lum_weight Off: A special feature of the filter algorithm that allows you to disable it. This feature helps suppress noise that is stronger in dark areas than in bright areas. Due to non-linear gamma correction, contrast and noise are emphasized in dark areas and attenuated in bright areas in the processing chain. To compensate for this, texture parameters are weighted using a function derived from the average brightness of the 5x5 kernel before they are compared to thresholds. By default, this option is not checked, so the image preview effect is less noisy.

4. Click on the “Color Correction” button and set the parameters under the interface;

   - Check the box “ISP_bls_enable” to set the correct BLC;
   - Check the “Auto White-Balance” option;
   - (a) Establishment of CCM;
   - The global gain is set to 1.0 by default.

5. Click the Gamma button to set the gamma curve, defaulting to gamma 2.2;

6. Click the LSC button, then click Load parameters to load the LSC calibration parameters for the light source D50 and check Enable;

7. Click the “CA Estimate” button, check the “CA_Estimate” box, and click “Process” to run;

8. Clicking on the &quot; CAC &quot; button will show the calibration results from the interface.

## 3. Module introduction {#3-模块介绍}

### 3.1 BLS

#### 3.1.1 Functional description {#311-功能描述}

The linear consistency of the data is ensured by subtracting the black level offset.

#### 3.1.2 Main parameters {#312-主要参数}

| Parameters       | Type and valid range    | Description                                         |
| ---------- | ----------------- | -------------------------------------------- |
| bls_enable | bool              | BLS Enable Switch                                  |
| bls        | int bls[4] 0~4095 | Black level compensation value for four channels, set value based on ISP 12bits |

#### 3.1.3 Debugging strategy {#313-调试策略}

While supporting four channels of separate black level compensation values, it is recommended to use the same values.

### 3.2 LSC

#### 3.2.1 Functional description {#321-功能描述}

The LSC algorithm in the K230 calibrates images using a 32x16 grid. In the RAW data processing process, the LSC algorithm divides the image into 32x16 subblocks and processes the four channels of the RAW.

#### 3.2.2 Main parameters {#322-主要参数}

| Parameters   | Type and valid range   | Description                                                     |
| ------ | ---------------- | -------------------------------------------------------- |
| enable | bool             | LSC Enable Switch                                              |
| matrix | matrix[4] [1089] | Lens shading calibration parameters for four channels R, Gr, Gb, B, obtained from calibration file |
| x_size | xSize[32]        | Distance of each of the two grid nodes on the x-axis, obtained from the calibration file                  |
| y_size | ySize[16]        | Distance of each of the two grid nodes on the y-axis, obtained from the calibration file                  |

### 3.3 Dgain

#### 3.3.1 Functional description {#331-功能描述}

The digital gain of the ISP is used mainly to enhance the brightness of the image.

#### 3.3.2 Main parameters {#332-主要参数}

| Parameters            | Type and valid range   | Description                  |
| --------------- | ---------------- | --------------------- |
| enable          | bool             | Enabling switch for ISP digital gain |
| digital_gain_r  | float 1.0~255.99 | Digital gain of R channel       |
| digital_gain_gr | float 1.0~255.99 | Digital gain of Gr channel      |
| digital_gain_gb | float 1.0~255.99 | Digital gain of Gb channel      |
| digital_gain_b  | float 1.0~255.99 | Digital gain of channel B       |

### 3.4 AE

#### 3.4.1 Functional description {#341-功能描述}

AE Auto Exposure Controls the Brightness of the Image. The main tuning of the AE module is adjustment of the AE target value brightness, adjustment of the AE convergence speed and smoothness.

#### 3.4.2 Main parameters {#342-主要参数}

| Parameters                  | Type and valid range       | Description                                                         |
| --------------------- | -------------------- | ------------------------------------------------------------ |
| enable                | bool                 | Auto Exposure Enable switch. false: Turn off auto exposure true : Enable auto exposure   |
| antiFlickerMode       | Int 0~3              | Anti-interference working mode 0: Off 1: 50Hz 2: 60Hz 3: User defined    |
| autoHdrEnable         | bool                 | True: In HDR mode, automatically calculate the current frame HDR ratio. False: In HDR mode, use a fixed HDR ratio. |
| dampOver              | float 0~1.0          | Damper factor for smoothing AE convergence during overexposure                             |
| dampOverGain          | float 0~128.0        | Gain factor for convergence acceleration outside the clip range during AE overexposure, the greater the value, the faster the convergence       |
| dampOverRatio         | float 1.0~4.0        | AE overexposure clip out of range proportional factor, the smaller the value, the faster the convergence                 |
| dampUnder             | float 0~1.0          | Damper factor for smoothing AE convergence during underexposure                             |
| dampUnderGain         | float 0~16.0         | Gain factor for convergence acceleration outside the clip range when AE is underexposed, the greater the value, the faster the convergence       |
| dampUnderRatio        | float 0~1.0          | AE underexposure clip range ratio factor, the greater the value, the faster the convergence                   |
| expV2WindowWeight     | float[32x32] 0~255   | Exposure weights for each subblock                                               |
| frameCalEnable        | bool                 | Exposure frame interval enables the switch. true : Enables exposure frame interval function false : Disables exposure frame interval function |
| lowLightHdrGain       | float[20] 0~255.0    | Gain value corresponding to the current gain step in the broad dynamic model                       |
| lowLightHdrLevel      | int 0~16             | Total gain orders in wide dynamic mode                                     |
| lowLightHdrRepress    | float[20] 0~1.0      | Target brightness suppression ratio corresponding to the current gain step in the wide dynamic mode             |
| lowLightLinearGain    | float[20] 0~255.0    | Gain value corresponding to the current gain order in the linear model                         |
| lowLightLinearLevel   | int 0~19             | Total gain orders in linear mode                                       |
| lowLightLinearRepress | float[20] 0~1.0      | Target brightness suppression ratio corresponding to the current gain step in linear mode               |
| motionFilter          | float 0~1.0          | Motion smoothing parameters for calculation of the motion factor under adaptive models for AE scenario assessment   |
| motionThreshold       | float 0~1.0          | Motion discrimination threshold                                                 |
| roiNumber             | int                  | Current ROI window serial number                                              |
| roiWeight             | float                | Brightness weighting for the current ROI window                                    |
| roiWindow             | float (fx,fy,fw, fh) | Starting point coordinates (x,y) and width and height of the current ROI window                           |
| semMode               | int 0~2              | Scene Mode 0: Scene Assessment Off Mode 1: Scene Assessment Fixed Mode 2: Scene Assessment Dynamic Mode |
| setPoint              | float 0~255.0        | Set the brightness target value for AE                                           |
| targetFilter          | float 0~1.0          | Smoothing factor of the brightness target value of AE, the greater the value, the faster the change                   |
| tolerance             | float 0~100.0        | Sets the percentage lock range of AE brightness target value                             |
| wdrContrast.max       | float 0~255.0        | AE Scene Assessment calculates maximum contrast value of AE setpoint under adaptive mode          |
| wdrContrast.min       | float 0~255.0        | AE Scene Assessment Calculates Minimum Contrast Value for AE Setpoint in Adaptive Mode          |

### 3.5 AWB

#### 3.5.1 Functional description {#351-功能描述}

The human eye has a constant characteristic, under different color temperature light source can recognize the true color of the object, but sensor in different light source reaction and human eye reaction different, will lead to bias.AWB is able to reduce the external light on the object true color effect, so that the objects with bias to transform into objects without bias under the ideal sunlight source.

#### 3.5.2 Main parameters {#352-主要参数}

| Parameters          | Type and valid range      | Description                                                    |
| ------------- | ------------------- | ------------------------------------------------------- |
| enable        | bool                | true : Enable AWB false : Disable AWB                           |
| awbTempWeight | float 0.0~1.0       | AWB color temperature light source weighting                                         |
| mode          | int 0,1             | 0: AWB 1: AWB METEDATA                                  |
| roiNumber     | int                 | Current ROI window serial number                                         |
| roiWeight     | float               | AWB calculated weights for the current ROI window                                |
| roiWindow     | float (fx,fy,fw,fh) | Starting point coordinates (x,y) and width and height of the current ROI window                      |
| useCcMatrix   | bool                | true : Enable CCM Adaptive false : Disable CCM Adaptive              |
| useCcOffset   | bool                | true : Enable CCM offset adaptation false : Disable CCM offset adaptation |
| useDamping    | bool                | true : Enable AWB dampening change false : Disable AWB dampening change           |
| kFactor       | float               | Photosensitivity coefficients for outdoor and transition identification   |

#### 3.5.3 Calibration instructions for the parameter kFactor {#353-参数kfactor标定说明}

In the AWB algorithm, the environment is outdoor is distinguished by: `Exp*kFactor <=0.12（Exp为曝光量）`。

For example, 2000 lux as the ambient illumination division point for outdoor and transition, to obtain the exposure value for the required illumination `(ET * gain)`, then the following can be calculated: `kFactor=0.12/(ET*gain)`。

The larger the kFactor, the stronger the sensor's sensitivity; the smaller the kFactor, the weaker the sensor's sensitivity.

The kFactor parameter is located in the AWB parameter of the xml file and must be filled after calculating by the above method.

### 3.6 WDR

#### 3.6.1 Functional description {#361-功能描述}

In the image processing process, it is very easy to find insufficient contrast in the image and there is a risk of loss of detail in the bright and dark areas. The WDR module uses a histogram statistical balance method to enhance the contrast of the image while enhancing the detail information in the bright and dark areas.

#### 3.6.2 Main parameters {#362-主要参数}

| Parameters            | Type and valid range | Description                                                         |
| --------------- | -------------- | ------------------------------------------------------------ |
| enable          | bool           | Enabling switches for WDR                                                |
| contrast        | int -1023~1023 | The higher the value, the stronger the local contrast                                       |
| entropy         | int[20]        | local weight                                                 |
| entropy_base    | int            | Brightness factor parameter. The larger the base, the smaller the slope, the stronger the local contrast            |
| entropy_slope   | int            | Brightness factor parameter. The larger the base, the smaller the slope, the stronger the local contrast            |
| flat_strength   | int 0~19       | Tensile Strength in Flat Areas                                             |
| flat_thr        | int 0~20       | Flat area threshold. The greater the value, the flatter the resolution image, less than the threshold is considered flat area, and more than the threshold is considered textured area |
| gamma_down      | int[20]        | local weight                                                 |
| gamma_pre       | int[20]        | local weight                                                 |
| gamma_up        | int[20]        | global curve                                                 |
| global_strength | int 0~128      | Global contrast intensity                                               |
| high_strength   | int 0~128      | The intensity of protection of the highlight information in the image. The higher the value, the stronger the protection of the highlight information in the image   |
| low_strength    | int 0~255      | The protection strength of the dark area information in the image. The higher the value, the stronger the protection of the dark area information in the image   |
| strength        | int 0~128      | Total strength                                                       |

#### 3.6.3 Debugging strategy {#363-调试策略}

In linear mode, the strength setting is fixed at 128. Low Strength is actually the maximum gain, and it is used together with High Strength to adjust the brightness of the image. Low Strength can be increased when dark areas of the image need to be brightened. High Strength can be increased when the high-light areas of the image are overexposed and need suppression. To avoid excessive noise amplification, Low Strength should be gradually reduced as gain increases, while High Strength can remain constant or gradually increase. Global Strength is used to control the overall contrast. When the overall contrast of the image is weak, this parameter can be increased appropriately. Contrast, Flat Strength and Flat Threshold are used to adjust local contrast. The default parameter can be used first, and if local contrast is not good, Contrast can be increased appropriately. Increasing contrast can make gray shadows in flat areas more visible. Currently, adjust the Flat Threshold to identify texture areas and flat areas, and increase the Flat Strength to smooth flat areas to reduce gray shadows.

### 3.7 GE

#### 3.7.1 Functional description {#371-功能描述}

The main function of the green balance is to balance the differences between the pixel Gr and Gb in RAW data and to prevent the subsequent creation of similar patterns, such as squares, mazes, etc. in the demosac plug-in algorithm. The module is located before DPCC.

#### 3.7.2 Main parameters {#372-主要参数}

| Parameters      | Type and valid range | Description             |
| --------- | -------------- | ---------------- |
| enable    | bool           | Green Balance Enabling Switch |
| threshold | float 0~511.0  | Green balance intensity threshold. |

### 3.8 DPCC

#### 3.8.1 Functional description {#381-功能描述}

Due to the limitations of sensor manufacturing process, it is not possible to achieve all pixels are perfect for sensors of several million pixels, especially for the low-cost sensor, the number of bad points may be more. If bad pixel points in the sensor are not processed early, they may be amplified in the subsequent demosaic insertion algorithm. Therefore, the module is calibrated for bad pixels before the demosaic module. Fixed bad point table can hold up to 2048 bad points. Provided 7 sets of settings values for choice.

#### 3.8.2 Main parameters {#382-主要参数}

| Parameters         | Type and valid range             | Description                                                         |
| ------------ | -------------------------- | ------------------------------------------------------------ |
| enable       | bool                       | DPCC enable switch. false: Disable DPCC (Default); true: Enable DPCC     |
| bpt_Enable   | bool                       | Bad point table enables switch                                               |
| bpt_Num      | int 0~1024                 | The current bad point in the bad point table                                       |
| bpt_out_mode | int 0~14                   | Selecting the mode of correction output value of bad points in the bad points table                           |
| bpt_pos_X    | int                        | Horizontal address of bad point                                               |
| bpt_pos_Y    | int                        | Vertical address of bad points                                               |
| bypass       | bool                       | false: Bypass DPCC true: Bypass DPCC        |
| line_mad_fac | int lineMadFac[2][3] 0~63  | Average absolute variance factor                                               |
| line_thresh  | int lineThresh[2][3] 0~255 | Set row threshold for R&B&G                                            |
| methods_set  | int methodsSet[3] 0~8191   | The choice of bad point correction method enabled for each channel. There are two methods of bad point correction, which can be divided into a middle filter with a center point and a median filter without a center point, depending on the settings. |
| out_mode     | int 0~15                   | Interpolation mode of the calibration unit                                           |
| pg_fac       | int pgFac[2][3] 0~63       | Peak gradient factor                                                 |
| rg_fac       | int rgFac[2][3] 0~63       | Gradient factor                                                 |
| rnd_offs     | int rndOffs[2][3] 0~3      | Orthogonal neighborhood difference subordinate shift                                             |
| rnd_thresh   | int rndThresh[2][3] 0~63   | Order-neighborhood threshold                                                   |
| ro_limits    | int roLimits[2][3] 0~3     | Order shift limit                                                   |
| set_use      | int 1~7                    | Select which set of calibration settings values                                           |

### 3.9 DPF

#### 3.9.1 Functional description {#391-功能描述}

Bilateral filter noise reduction.

#### 3.9.2 Main parameters {#392-主要参数}

| Parameters        | Type and valid range   | Description                                |
| ----------- | ---------------- | ----------------------------------- |
| enable      | bool             | Enable the switch.                          |
| gain        | float 1.0~1000.0 | sensor gain                         |
| gradient    | float 0.1~128    | Gradient                                |
| min         | float 1.0~128.0  | strength clip                       |
| offset      | float 0~128.0    | The higher the value, the greater the noise reduction intensity.                |
| div         | float 0~64.0     | The higher the value, the lower the noise reduction intensity                |
| sigma_g     | float 1.0~128.0  | G-channel space filter, the greater the value, the greater the weight   |
| sigma_rb    | float 1.0~128.0  | The R&B channel's space filter, the greater the value, the greater the weight |
| noise_curve | float 0~4095.0   | 17-point curve, obtained from calibration document      |

### 3.10 3DNR

#### 3.10.1 Functional description {#3101-功能描述}

Image noise reduction is an important part and step in digital image processing, and the noise reduction effect will have an impact on subsequent image processing. 3DNR combines time domain information with spatial domain information, enabling more effective identification and noise reduction, and has motion detection to ensure that the noise reduction process does not affect the detail and clarity of moving objects.

#### 3.10.2 Main parameters {#3102-主要参数}

| Parameters             | Type and valid range  | Description                                                         |
| ---------------- | --------------- | ------------------------------------------------------------ |
| enable           | bool            | 2DNR and 3DNR total capacitance switches                                         |
| tnr_en           | bool            | 3DNR Enable Switch                                                 |
| nlm_en           | bool            | 2DNR Enable Switch                                                 |
| sigma            | float 0.1~16.0] | 2DNR intensity, the higher the value, the greater the noise reduction intensity                               |
| strength         | float 0~128.0   | 2DNR intensity, the higher the value, the greater the noise reduction intensity                               |
| blend_motion     | float 0~100.0   | represents the weight of the 2DNR processed frame and the tnr output frame. Changing it affects the denoise intensity, but the motion estimate is constant |
| blend_slope      | float 0.1~32.0  | Merge the gradient; the larger the value, the greater the weight of the NLM image. The weight of the 2DNR mixed weight is the weight of the weight. The smaller the value, the higher the static mixed weight, the greater the value, the weight of the movement mixed weight. |
| blend_static     | float 0~100.0   | The weighting of the frame processed by 2DNR in the stationary region and the tnr output frame              |
| dialte_h         | float           | Window width for 3DNR motion dilation                               |
| filter_len       | float 0~1024    | Time domain filter window length, indicating how many frames are referenced                     |
| filter_len2      | float 0~100     | Length of Motion History Frame                                             |
| motion_dilate_en | bool            | motion_dilate enables switch                                        |
| motion_erode_en  | bool            | motion_erode enable switch                                         |
| noise_level      | float 0~1024    | Motion detection threshold, greater than which is deemed to be a movement zone                       |
| noisemodel_a     | float           | Customize the slope of the pregamma curve                                     |
| noisemodel_b     | float           | Customize the offset value of the pregamma curve                                 |
| pregamma_en      | bool            | Pregamma transform enable switch                                 |
| preweight        | float           | Weighting of the previous frame motion information                                         |
| range_h          | float           | Radius of the horizontal upward movement detection window, 7 represents the use of 15x15               |
| range_v          | float           | Radius of the vertical motion detection window, 7 represents the use of 15x15               |
| sadweight        | float           | Set weight for motion difference type a, the final motion detection is the weighted sum of the two types of motion difference, calculate block diff parameters |
| thr_motion_slope | float           | Transition, past the slope is the 100% movement area                        |

#### 3.10.3 Debugging strategy {#3103-调试策略}

1. First open tnr, nlm, dilate, erode, pregamma;
2. Set filter_len to control the damping ratio of the reference frame;
3. Set filter_len2 to control the damping ratio of the moving frame;
4. Noise_level to distinguish foreground from background;
5. Set thr_motion_slope, sad weight, preweight to calculate the motion area.

Note: When enable TNR, ISP requirementssensor/ISP Hblank must be less than 180 pixel clocks (recommended setting is 256 pixel clocks), and Vblank must be at least 60 sensor ET lines.

### 3.11 Demosaic

#### 3.11.1 Functional description {#3111-功能描述}

Demosaic module implements functions mainly by insertion algorithm to convert the input Bayer format data to RGB format data, while supporting noise reduction, sharpening, de-molding, de-purple border functions.

#### 3.11.2 Main parameters {#3112-主要参数}

| Parameters                         | Type and valid range | Description                                                         |
| ---------------------------- | -------------- | ------------------------------------------------------------ |
| demosaic_enable              | bool           | demosaic enable switch                                             |
| demosaic_thr                 | int 0~255      | The threshold of the interpolation values for the r and b channels, less than which the interpolation values are undirected                 |
| dmsc_dir_thr_min             | int 0~4095     | Dark Zone G Channel Interval                                                |
| dmsc_dir_thr_max             | int 0~4095     | Highlight G channel insertion                                                |
| dmsc_denoise_strength        | int 0~31       | Low frequency filter noise reduction strength                                             |
| dmsc_sharpen_enable          | bool           | Enable switch of sharpen                                            |
| dmsc_sharpen_clip_black      | int 0~2047     | Black Edge Sharpening Limit Parameters                                             |
| dmsc_sharpen_clip_white      | int 0~2047     | White Edge Sharpening Limit Parameters                                             |
| dmsc_sharpen_factor_black    | int 0~511      | Sharpening enhanced for black edge, the higher the value, the more noticeable the sharpening enhanced effect               |
| dmsc_sharpen_factor_white    | int 0~511      | Sharpening enhanced for the edges, the higher the value, the more noticeable the sharpening enhanced effect               |
| dmsc_sharpen_line_enable     | bool           | Short line adjacent to image enables switch                                       |
| dmsc_sharpen_line_r1         | int 0~255      | /                                                            |
| dmsc_sharpen_line_r2         | int 0~255      | /                                                            |
| dmsc_sharpen_line_strength   | int 0~4095     | The greater the value, the stronger the sharpening                                     |
| dmsc_sharpen_line_thr        | int            | Line sharpening threshold                                                 |
| dmsc_sharpen_line_thr_shift1 | int 0~10       | /                                                            |
| dmsc_sharpen_r1              | int 0~256      | Sharpen curve parameters                                                 |
| dmsc_sharpen_r2              | int 0~256      | Sharpen curve parameters                                                 |
| dmsc_sharpen_r3              | int 0~256      | Sharpen curve parameters                                                 |
| dmsc_sharpen_size            | int 0~16       | The smaller the value, the more detail in the sharpened area, the more small details will be sharpened. |
| dmsc_sharpen_t1              | int 0~2047     | Sharpen curve parameters                                                 |
| dmsc_sharpen_t2_shift        | int 0~11       | Sharpen curve parameters                                                 |
| dmsc_sharpen_t3              | int 0~2047     | Sharpen curve parameters                                                 |
| dmsc_sharpen_t4_shift        | int 0~11       | Sharpen curve parameters                                                 |
| dmsc_demoire_area_thr        | int 0~32       | De-Molecular Area Threshold, de-Molecular treatment only for larger than the threshold               |
| dmsc_demoire_enable          | bool           | De-mold enable switch                                             |
| dmsc_demoire_r1              | int 0~255      | Mole Elimination Strength Curve Parameters                                       |
| dmsc_demoire_r2              | int 0~255      | Mole Elimination Strength Curve Parameters                                       |
| dmsc_demoire_t1              | int 0~255      | Mole Elimination Strength Curve Parameters                                       |
| dmsc_demoire_t2_shift        | int 0~8        | Mole Elimination Strength Curve Parameters                                       |
| demoire_edge_r1              | int 0~255      | Moore Conversion Curve Parameters                                           |
| demoire_edge_r2              | int 0~255      | Moore Conversion Curve Parameters                                           |
| demoire_edge_t1              | int 0~511      | Moore Conversion Curve Parameters                                           |
| demoire_edge_t2_shift        | int 0~9        | Moore Conversion Curve Parameters                                           |
| dmsc_demoire_sat_shrink      | int 0~32       | The greater the value, the stronger the saturation elimination of the mole area                             |
| dmsc_depurple_cbcr_mode      | int [0,1,2,3]  | depurple channel mode. 0: depurple off, 1: R channel depurple, 2: B channel depurple, 3: R&B channel depurple |
| dmsc_depurple_enable         | bool           | depurple enable switch                                             |
| dmsc_depurple_sat_shrink     | int 0~8        | Saturation shrinkage value in the purple border area. The greater the value, the greater the saturation shrinkage                 |
| dmsc_depurple_thr            | int 8~255      | The intensity threshold for detecting purple borders. The smaller the value, the more pixels are perceived as purple stripes       |

#### 3.11.3 Debugging strategy {#3113-调试策略}

1. Interpolation

   For 12bit raw, the Threshold corresponding to the insert value of 0 is dir_thr_min, the Threshold corresponding to the insert value of 4095 is dir_thr_max, and the Threshold corresponding to the values in the middle is the value point on the segment determined by dir_thr_min and dir_thr_max.

   ![image-20230828143338539](../../../../../../../docs/CanaanK230/part2/part2/${images}/18.png)

   demosaic_thr settings: gradient difference &#62; threshold, directional insertion; gradient difference `<` Threshold, mean value interpolation. A smaller value means more false colours in the high frequency region.

2. Sharpening and noise reduction

   denoise_strength is the low frequency noise filter strength, and when set to 0 it is equivalent to turning off the noise reduction function. Normally, noise reduction is turned off in the demosaic module, and only used here when the image is particularly noisy.

   (c) Setting the sharpening curve parameters: the steeper the curve, the greater the sharpening intensity.

   ![image-20230828145740677](../../../../../../../docs/CanaanK230/part2/part2/${images}/19.png)

   Sharpen_line settings: When the image has a lot of noise, sharpen_line can be turned on to smooth the edges of the image. The basic effect of sharpen_line is to smooth lines or textures in vertical or horizontal direction. The larger the longitudinal sharpen_line_r1 and sharpen_line_r2, the closer the sharpening results to the direction (horizontal or vertical) is enhanced.

   The sharpen_factor&clip setting: The larger the factor value, the stronger the sharpening effect; the larger the clip value, the weaker the clipping effect and the more detail is retained. Factor&#62;clip settings should be avoided as much as possible, so that black and white details are kept low and sharpening intensity is high, resulting in no hierarchy.

3. Go Moor

   Moore conversion curve:

   ![image-20230904094148683](../../../../../../../docs/CanaanK230/part2/part2/${images}/20.png)

   Molecular calibration curve:

   ![image-20230904094333522](../../../../../../../docs/CanaanK230/part2/part2/${images}/21.png)

### 3.12 ManualWB

#### 3.12.1 Functional description {#3121-功能描述}

Manually set the gain value for white balance.

#### 3.12.2 Main parameters {#3122-主要参数}

| Parameters        | Type and valid range      | Description                       |
| ----------- | ------------------- | -------------------------- |
| driver_load | bool                | Indicates whether to load the parameters under the module |
| gain        | float [4] 1.0~3.999 | White balance gain values for four channels       |

### 3.13 CCM

#### 3.13.1 Functional description {#3131-功能描述}

Linear correction of the color space is done by standard 3×3 matrices and vector offsets. The 3x3 matrix of the CCM converts the sensor's color space to the sRGB standard color space.

#### 3.13.2 Main parameters {#3132-主要参数}

| Parameters     | Type and valid range                | Description         |
| -------- | ----------------------------- | ------------ |
| enable   | bool                          | CCM switch      |
| ccmatrix | float ccMatrix[9] -8.0~7.996  | Color Calibration Matrix |
| ccoffset | ccOffset[3] -2048~2047(12bit) | Offset       |

### 3.14 Gamma

#### 3.14.1 Functional description {#3141-功能描述}

Gamma module is mainly for nonlinear conversion of brightness space to adapt to general output devices.

#### 3.14.2 Main parameters {#3142-主要参数}

| Parameters         | Type and valid range | Description                   |
| ------------ | -------------- | ---------------------- |
| enable       | bool           | gamma enable switch          |
| standard     | bool           | Standard gamma enable switch      |
| standard_val | float          | The size of the gamma value, default 2.2 |
| curve        | int [64]       | Gamma curve of 64 points      |

#### 3.14.3 Debugging strategy {#3143-调试策略}

Gamma2.2 is used by default, and the user can customize the gamma curve as needed.

### 3.15 EE

#### 3.15.1 Functional description {#3151-功能描述}

The EE module is used to sharpen the image detail texture and achieve image clarity. At the same time, the image edge sharpen, control the parameters, and also suppress black and white borders of the image.

#### 3.15.2 Main parameters {#3152-主要参数}

| Parameters            | Type and valid range | Description                                                   |
| --------------- | -------------- | ------------------------------------------------------ |
| enable          | bool           | Enabling control of EE functions                                       |
| ee_strength     | int 0~128      | EE strength                                                 |
| ee_src_strength | int 0~255      | The larger the value, the greater the noise reduction intensity. The default is 1.                        |
| ee_y_up_gain    | int 0~10000    | Gain intensity of the bright edge                                         |
| ee_y_down_gain  | int 0~10000    | Gain intensity of the dark side                                         |
| ee_uv_gain      | int 0~1024     | Control of the saturation of the border colours, the greater the value, the more significant the decrease in saturation       |
| ee_edge_gain    | int 0~10000    | The intensity of detection of edge details. The higher the gain value, the more edge details are detected |

### 3.16 CA

#### 3.16.1 Functional description {#3161-功能描述}

The CA module is based on UV gain curve to adjust the saturation of the image, its main function is to eliminate color noise in dark areas or low saturation areas. In practical application, it can help eliminate high-light overexposure areas due toR/G/BThe non-linearity of the three channels causes false color and white balance deviations in low saturation areas.

#### 3.16.2 Main parameters {#3162-主要参数}

| Parameters     | Type and valid range | Description                                                         |
| -------- | -------------- | ------------------------------------------------------------ |
| ca_en    | bool           | Enabling switches for CA modules                                             |
| curve_en | bool           | ca_curve and dci_curve enable switches                                |
| ca_mode  | int [0,1,2]    | 0: Adjust saturation based on brightness; 1: Adjust saturation based on original saturation; 2: Adjust saturation based on brightness and original saturation |
| ca_curve | flaot          | The ca curve of 64 points                                               |

### 3.17 DCI

#### 3.17.1 Functional description {#3171-功能描述}

Dynamic Contrast Improve adjusts the overall contrast of an image.

#### 3.17.2 Main parameters {#3172-主要参数}

| Parameters      | Type and valid range | Description            |
| --------- | -------------- | --------------- |
| dci_en    | bool           | DCI Enable Switch     |
| dci_curve | float          | dci curve of 64 points |

### 3.18 CProcess(Color Processing)

#### 3.18.1 Functional description {#3181-功能描述}

The color of the image is processed in the YUV domain.

#### 3.18.2 Main parameters {#3182-主要参数}

| Parameters       | Type and valid range      | Description                                                         |
| ---------- | ------------------- | ------------------------------------------------------------ |
| enable     | bool                | CProcess Enable Switch                                             |
| luma_in    | int                 | luminance input range。0: Y_in range [64..940]，1: Y_in full range [0..1023] |
| luma_out   | int                 | luminance output clipping range。0: Y_out clipping range [16..235]，1: Y_out clipping range [0..255] |
| chroma_out | int                 | chrominance pixel clipping range at output。0: CbCr_out clipping range [16..240]，1: Full UV_out clipping range [0..255] |
| bright     | float -128~127      | Brightness Adjustment Value                                                   |
| contrast   | float 0.3~1.9921875 | Contrast Adjustment Value                                                 |
| hue        | float -90~89        | Tone Adjustment Value                                                   |
| saturation | float 0~1.9921875   | Saturation Adjustment Value                                                 |

### 3.19 Compand

#### 3.19.1 Functional description {#3191-功能描述}

Data compression and stretching module. Can be used for data compression and stretching processing.

#### 3.19.2 Main parameters {#3192-主要参数}

| Parameters                     | Type and valid range     | Description                        |
| ------------------------ | ------------------ | --------------------------- |
| enable                   | bool               | Data compression extension enable switch        |
| compress_enable          | bool               | Data compression enable switch            |
| compress_curve_x         | int[64] 0~31       | Data compression x-axis distance curve         |
| compress_use_out_y_curve | bool               | Data compression output Y axis curve enable switch |
| compress_curve_y         | int[64] 0~16777216 | Data compression y-axis numerical curve         |
| expand_enable            | bool               | Data Expansion Enable Switch            |
| expand_curve_x           | int[64] 0~31       | Data Extension x-axis distance curve         |
| expand_use_out_y_curve   | bool               | Data Expansion Output Y Axis Curve Enable Switch |
| expand_curve_y           | int[64] 0~16777216 | Data Extension Y Axis Value Curve         |

### 3.20 CAC (Chromatic Aberration Correction)

#### 3.20.1 Functional description {#3201-功能描述}

The module is used for chromatic aberration correction.

#### 3.20.2 Main parameters {#3202-主要参数}

| Parameters          | Type and valid range    | Description                                                         |
| ------------- | ----------------- | ------------------------------------------------------------ |
| a_blue        | float -16~15.9375 | Radial blue shift calculation parameters, calculated according to the formula (a_blue &#42; r + b_blue &#42; r^2 + c_clue &#42; r^3) |
| a_red         | float -16~15.9375 | Radial redshift calculation parameters, calculated according to the formula (a_red &#42; r + b_red &#42; r^2 + c_red &#42; r^3) |
| b_blue        | float -16~15.9375 | Radial blue shift calculation parameters, calculated according to the formula (a_blue &#42; r + b_blue &#42; r^2 + c_clue &#42; r^3) |
| b_red         | float -16~15.9375 | Radial redshift calculation parameters, calculated according to the formula (a_red &#42; r + b_red &#42; r^2 + c_red &#42; r^3) |
| c_blue        | float -16~15.9375 | Radial blue shift calculation parameters, calculated according to the formula (a_blue &#42; r + b_blue &#42; r^2 + c_clue &#42; r^3) |
| c_red         | float -16~15.9375 | Radial redshift calculation parameters, calculated according to the formula (a_red &#42; r + b_red &#42; r^2 + c_red &#42; r^3) |
| cac_enable    | bool              | CAC Enable Switch                                                  |
| center_h_offs | int               | Horizontal distance between image center and optical center                             |
| center_v_offs | int               | Vertical distance between image center and optical center                             |

a_blue, b_blue, c_blue can be obtained from blue_parameters in the CAC field in the xml file, a_red, b_red, c_red can be obtained from red_parameters in the CAC field in the xml file, center_h_offs can be obtained from x_offset in the CAC field in the xml file, and center_v_offs can be obtained from y_offset in the CAC field in the xml file.