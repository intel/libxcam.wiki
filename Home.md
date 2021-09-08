#### Introduction

[libXCam](https://github.com/intel/libxcam) is a project for extended camera features and focus on image/video quality improvement. There are lots of features supported in image reprocessing and smart analysis.
This library makes GPU/CPU/ISP working together to improve image quality. OpenCL is used to improve performance in different platforms.

libXCam code is accepted by Google and merged into [AOSP](https://android.googlesource.com/platform/external/libxcam/) (Android Open Source Project). Android EVS (Exterior View System) automotive features of surround view integration with libXCam stitching is WIP.

Features:
  * Image processing features.
    - Advanced features.
       - 360-degree video stitching.
           - support ultra-high resolution (8K) video stitching.
           - support 2/3/4 fish-eye cameras (FoV >180 degree) video stitching.
           - stitching image adopts equirectangular projection (ERP).
           - algorithms are optimized by AVX512 instruction, GLES and Vulkan.
           - stitching quality tuning supports OpenCV fisheye camera calibration parameters.
       - Automotive surround view (360-degree) stitching (OpenCL/CPU/GLES/Vulkan).
           - support bowl view mode 3D-stitching by 4 intput videos.
           - enable geometry remap for WFoV camera calibration(intrinsic and extrinsic data).
           - enable 3D surround view scene rendering and manipulation (CPU/GLES/Vulkan).
           - quality and performance improved (OpenCL/CPU/GLES).
           - CPU version upstreamed into AOSP for automotive surround view.
       - Digital video stabilization.
           - OpenCV feature-match homograph based video stabilization. 
           - gyroscope 3-DoF (orientation) based video stabilization.
       - Multi-band Blender (OpenCL/CPU/GLES/Vulkan).
       - Noise reduction (OpenCL).
           - adaptive NR based on wavelet with Bayersian shrinkage.
           - 3D-NR with inter-block and intra-block reference.
       - Wide dynamic range (WDR) (OpenCL).
           - histogram adjustment local tone-mapping.
           - gaussian-based tone-mapping (obsolete).
       - Fog removal (OpenCL).
           - dark channel prior based defog.
           - retinex based. (obsolete)
    - Basic features (OpenCL, AtomISP).
       - Gamma correction, MACC, color space, demosaicing, simple bilateral noise reduction, edge enhancement and temporal noise reduction.
    - 3A features.
       - Auto whitebalance, auto exposure, auto focus, black level correction, color correction, 3a-statistics calculation.

  * Support DMA buffer-sharing from capture, image processing to HW encoder.
  * Support 3rd party 3A lib which can be loaded dynamically. (hybrid 3a plugin)
  * Support smart analysis framework.
  * Enable gstreamer plugin.
     - `xcamsrc`; capture from usb/isp camera, process 3a/basic/advanced features.
     - `xcamfilter`; improve image quality by advanced features and smart analysis.
  * Enable ffmpeg-xcam modules and webRTC VR stitching (WIP)

#### LibXCam Stitch Processing Flow
  * 3 cameras input stitching
![3 cameras input stitching dataflow](https://github.com/intel/libxcam/blob/master/doc/xcam_360_video_stitching_3_cams.png)


  * 2 cameras input stitching
![2 cameras input stitching dataflow](https://github.com/intel/libxcam/blob/master/doc/xcam_360_video_stitching_2_cams.png)


#### GSoC (Google Summer of Code) sponsored students work
  * Enable [blind deblurring](https://github.com/01org/libxcam/issues/433) feature in libXCam [[GSoC 2017](https://summerofcode.withgoogle.com/archive/2017/projects/6440371911393280/)].
  * Enable [Super Resolution image from low resolution image](https://github.com/intel/libxcam/pull/665) feature in libXCam [[GSoC 2019](https://summerofcode.withgoogle.com/archive/2019/projects/6138831282110464/)].
  * Enable [Equirectangular Projection (ERP) and Cubemap Projection (CMP) conversion](https://github.com/intel/libxcam/pull/778) feature in libXCam [[GSoC 2021](https://summerofcode.withgoogle.com/projects/#4637812755791872)].
#### Mailing List
  * To register libxcam public maillist, please go to [registration](https://lists.01.org/mailman/listinfo/libxcam) page<BR>
  * To post a message to all the list members, please send email to libxcam@lists.01.org.

#### Report Bugs
  * Public issues, go to [issues](https://github.com/intel/libxcam/issues) page
  * Security issues, please mail to secure-opensource@intel.com directly

#### Framework Overview
![xcam framework](https://github.com/intel/libxcam/blob/master/doc/xcam_framework_20190329.png)

#### LibXCam OCL Image Processing Pipeline
![xcam ocl pipeline](https://github.com/intel/libxcam/blob/master/doc/xcam_cl_pipeline_20170407.png)

#### LibXCam IPU/GPU Dataflow Diagram
![xcam dataflow](https://github.com/intel/libxcam/blob/master/doc/xcam_dataflow_20160930.png)
