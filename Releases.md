# libxcam 0.2.0 release
Libxcam is an eXtented CAMera features Framework. It connects 3A image processing between different SOC components (GPU, IPU and CPU).

0.2.0 release branch: [github 0.2.0 branch](https://github.com/01org/libxcam/tree/0.2.0)

## 0.2 features
### Basic pipeline
* **Statistic info extraction**

It defines standard statistics info APIs for external users. 
Separate raw bayer image into 16x16 blocks, calculate statistics of average R, Gr, Gb, B color channels and average Luma in each block  which can be used for auto exposure and auto white balance analysis.

* **Customized 3A reference code**

It’s a simple analyzer as reference code of how to implement a 3A analyzer based on libXCam core(C plusplus version). 

In the future, this will be moved to 3alib based on XCam3ADescription(C APIs) as reference for a simple dynamical 3a lib.

Customer could reference this code to provide their own 3A lib, but it must provide a full 3A analysis.

* **Demosic** 

Demosaic Raw bayer format into any collection of RGBA/RGBx (8bit/16bit) pixel image.

* **Black level adjustment** 

This module includes 2 parts: Black Level Correction and normalization. 
The coming image data no matter what format it is, do the black level correction first, and then transform to 16bit. 
And the algorithm is different between 10bit and 12bit to transform to 16bit. From 10bit to 16bit, just shift left 6 bits. 
For 12bit of sony IMX185, since the current supported 12bit data is the output of build-in WDR, the 12bit to 16bit decompression follows the build-in WDR compression algorithm.

* **White balance** 

It’s in bayer layer operation. Every pixel’s Gr,B, R,Gb’s value will be multiplied the gain. It’s mainly used for white balance adjustment.

* **tone curve and gamma**

It’s gamma adjustment, to change the pixel’s RGB value to the new RGB value according to gamma table.

* **Multi Axis Color correction-MACC** 

It divided UV axis to 16 different UV areas. According to this pixel’s UV value, choose the corresponding UV area’s  macc table coefficient, and calculate the new UV value.

* **Color effect applying** 

It uses color matrix to support rgb to yuv and color effect. It’s use for the coefficient adjustment when converting RGB to NV12.

* **Color space conversion**

It’s the different color space conversion. It includes rgb2nv12，rgb2lab，rgb64torgb32，nv12torgb，yuyv2rgb。

* **local preview** 

It uses libdrm’s kms to preview the video data after libxcam’s operations.
It uses double buffer and primary plane to show the video data. 
We tried to use overlay to show the YUYV data directly, but some unstable phenomenon showed up, so we used primary plane to do it.

* **gst xcamsrc plugin**

Gst xcamsrc plugin consists of two parts: xcam 3a interface (libgstxcaminterface.so) and xcam gstreamer plugin (libgstxcamsrc.so). 

a.  xcam 3a interface provides external APIs to configure manual AE/AWB settings, various effects, and specific CL processing features (HDR/denoise/gamma). xcam gstreamer plugin provides the common plugin functionalities and talks to libxcam framework via DeviceManager and X3aAnalyzer.

b.  libxcam pipeline’s Image processor and 3a analyzer can be configured by setting properties to xcam gstreamer plugin. E.g. application can set ISP_IMAGE_PROCESSOR + AIQ_ANALYZER to build legacy pipeline similar to v4l2src, and CL_IMAGE_PROCESSOR + DYNAMIC_ANALYZER to build pipeline with GPU accelerated image processing and dynamic loaded 3A algorithms.

### Advanced Pipeline
* **Defect Pixel Correction-DPC**
DPC is performed on bayer data for defect pixel detection and correction. 4 parameters are provided to adjust DPC:
  gr_threshold:   GR threshold of defect pixel correction

  r_threshold:    R threshold of defect pixel correction

  b_threshold:    B threshold of defect pixel correction

  gb_threshold:   GB threshold of defect pixel correction


* **Temporal Noise Reduction (TNR)**

	**_filtering is implemented at RGB & YUV domain:_**

	 a. At YUV domain apply a temporal IIR filter, which uses its previous output frame as one of the inputs. The new output is again stored to the delay buffer for the next frame.

	output^(i, j, k) = |1- a(i, j, k)| * output^(i, j, k-1) + a(i, j, k) * input(i, j, k)

	 b. At RGB domain buffering 3 frames to do average filtering

	output^(i, j, k) = a(i, j, k-2) * input(i, j, k-2) + a(i, j, k-1) * input(i, j, k-1) + a(i, j, k) * input(i, j, k)

	**_Merits and demerits of TNR_**

	a. In general, magnitude of noise fluctuation drops by the square root of the number of images averaged, so average 4 images could cut the noise magnitude in half.

	b. Image details can be preserved greatly using temporal filtering.

	c. The image may be heavily degraded by motion blur.

	**_TNR filtering based on motion detect_**

	a. The motion of image sequence can be measured by calculating the correlations of adjacent images’ vertical & horizontal histogram vectors
	b. To avoid motion blur, when detect image motion between adjacent frames, assign a low TNR gain or just skip TNR filtering for the particular frames.

* **YEENR**

It’s based on Y plane of YUV color space. It operates noise reduction and edge enhancement.
It will choose 5*5 pixels around the target pixel, and then calculate the horizontally, verticallyand no direction gradient. According to the gradient value, choose corresponding Laplace operator to implement noise reduction and edge enhancement.

* **SNR**

Simple Noise Reduction is using the average filtering refer to the 9 pixels nearby, including the pixel itself. And it is performed on RGBA color space.

       Pixel_out =  (pixel_in(x-1, y-1) + pixel_in(x, y-1) + pixel_in(x+1, y-1) + pixel_in(x-1, y) + pixel_in(x, y) + pixel_in(x+1, y) + pixel_in(x-1, y+1) + pixel_in(x, y+1) + pixel_in(x+1, y+1)) / 9


* **Bi-lateral Noise Reduction**

Based on “Bilateral Filtering for Gray and Color Images”, we implemented a cl version.
Bilateral NR makes images smooth while preserving edges, by means of a nonlinear combination of nearby image values.

* **HDR on LAB for 10 bits**

Realize high dynamic range on Lab color space. Use RGB to get Lab value and do high dynamic on it, then translate Lab back to RGB. And it turns out to have a better quality on Lab than RGB.


