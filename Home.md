#### Introduction

libXCam is a project for extended camera features and focus on image/video quality improvement. There are lots features supported in image pre-processing, image post-processing and smart analysis.
This library makes GPU/CPU/ISP working together to improve image quality. OpenCL is used to improve performance in different platforms.

Features:
  * Image processing features.
    - 3A features
       Auto whitebalance, auto exposure, auto focus, black level correction,
       color correction, 3a-statistics calculation.
    - Basic features
       Gamma correction, MACC, color space, demosaicing, noise reduction,
       edge enhancement.
    - Advanced features (OpenCL)
       - Noise reduction: temporal NR; wavelet NR; simple bilateral (obsolete) NR.
       - WDR: histogram adjustment tone-mapping; gaussian-based (obsolete) tone-mapping.
       - Fog removal: dark channel prior based algorithm; retinex-based (obsolete).
       - Blender: multi-band blender and fisheye geometry map correction.
       - Digital video stabilization.
       - 360 degree video stitching.
  * support buffer-sharing from capture, image processing to HW encoder.
  * Support 3rd party 3A tuning lib which can be loaded dynamically.
  * Image processing based on Open CL and ISP.
  * Support smart analysis framework
  * Support as gstreamer plugin `xcamsrc` and `xcamfilter`

#### GSoC sponsored Features (Google Summer of Code, https://summerofcode.withgoogle.com)
  * Enable blind deblurring feature in libXCam [WIP, GSoC 2017]. (https://github.com/01org/libxcam/issues/433)

To register libxcam public maillist, please go to: https://lists.01.org/mailman/listinfo/libxcam 

#### Framework Overview
![xcam framework](https://github.com/01org/libxcam/blob/master/doc/xcam_framework_20170407.png)


#### LibXCam Dataflow Diagram
![xcam dataflow](https://github.com/01org/libxcam/blob/master/doc/xcam_dataflow_20160930.png)

#### LibXCam OCL Image Processing Pipeline
![xcam ocl pipeline](https://github.com/01org/libxcam/blob/master/doc/xcam_cl_pipeline_20170407.png)

#### Report Bugs
  * Public issues, go to https://github.com/01org/libxcam/issues 
  * Security issues, please mail to feng.yuan@intel.com directly