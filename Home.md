#### Introduction

libXCam is a project for extended camera features and focus on image/video quality improvement. There are lots features supported in image pre-processing, image post-processing and smart analysis.
This library makes GPU/CPU/ISP working together to improve image quality. OpenCL is used to improve performance in different platforms.

Features:
  * Image processing features.
    - Advanced features (OpenCL).
       - 360 video stitching (Equirectangular mode).
       - Surround view(360) stitching (WIP).
       - Digital video stabilization.
           - OpenCV feature-matched based video stabilization. 
           - gyroscope 3-DoF (orientation) based video stabilization.
       - Multi-band Blender.
       - Noise reduction.
           - adaptive NR based on wavelet-haar with Bayersian shrinkage.
           - 3D-NR with inter-block and intra-block reference.
           - wavelet hat NR (obsolete).
       - Wide dynamic range (WDR).
           - histogram adjustment tone-mapping.
           - gaussian-based tone-mapping (obsolete).
       - Fog removal.
           - dark channel prior based defog.
           - retinex based. (obsolete)
    - Basic features.
       - Gamma correction, MACC, color space, demosaicing, simple bilateral noise reduction, edge enhancement and temporal noise reduction.
    - 3A features.
       - Auto whitebalance, auto exposure, auto focus, black level correction, color correction, 3a-statistics calculation.

  * Support DMA buffer-sharing from capture, image processing to HW encoder.
  * Support 3rd party 3A lib which can be loaded dynamically. (hybrid 3a plugin)
  * Support smart analysis framework.
  * Enable gstreamer plugin.
     - `xcamsrc`; capture from usb/isp camera, process 3a/basic/advanced features.
     - `xcamfilter`; improve image quality by advanced features and smart analysis.
  * Enable ffmpeg-xcam modules (WIP)
  * support webRTC VR stitching (WIP)

#### GSoC (Google Summer of Code) sponsored Features 
  * Enable blind deblurring feature in libXCam (https://summerofcode.withgoogle.com/projects/#4869023098470400) (https://github.com/01org/libxcam/issues/433) [WIP, GSoC 2017]. 

#### Mailing List
To register libxcam public maillist, please go to: https://lists.01.org/mailman/listinfo/libxcam<BR>
To post a message to all the list members, please send email to libxcam@lists.01.org.

#### Report Bugs
  * Public issues, go to https://github.com/01org/libxcam/issues 
  * Security issues, please mail to feng.yuan@intel.com directly

#### Framework Overview
![xcam framework](https://github.com/01org/libxcam/blob/master/doc/xcam_framework_20170407.png)


#### LibXCam Dataflow Diagram
![xcam dataflow](https://github.com/01org/libxcam/blob/master/doc/xcam_dataflow_20160930.png)

#### LibXCam OCL Image Processing Pipeline
![xcam ocl pipeline](https://github.com/01org/libxcam/blob/master/doc/xcam_cl_pipeline_20170407.png)