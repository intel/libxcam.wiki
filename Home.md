#### Introduction

libXCam is a project for extended camera features, especially 3A process.
It separates 3A algorithm and image processors, and makes user defined
algorithm possible. This framework also makes GPU/CPU/ISP joining image
processing.

Features:
  * Image processing features.
    - 3A features
       Auto whitebalance, auto exposure, auto focus, black level correction,
       color correction, 3a-statistics calculation.
    - Basic features
       Gamma correction, MACC, color space, demosaicing, noise reduction,
       edge enhancement.
    - Advanced features
       - Noise reduction: simple bilateral NR, temporal NR, wavelet NR
       - WDR: gaussian-based tone-mapping, histogram adjustment tone-mapping
       - Fog removal: support retinex and dark channel prior algorithm.
       - Blender: multi-band blender and fisheye geometry map correction.
  * Capture features support memory type of mmap and dma buffer.
  * Support 3rd party 3A lib which can be loaded dynamically.
  * Image processing based on both ISP and Open CL.
  * Support 3a analysis tuning framework for different features
  * Support smart analysis framework
  * Support as gstreamer plugin <xcamsrc>

To register libxcam public maillist, please go to: https://lists.01.org/mailman/listinfo/libxcam 

#### Framework Overview
![xcam framework](https://github.com/01org/libxcam/blob/master/doc/xcam_framework_20151230.png)


#### LibXCam Dataflow Diagram
![xcam dataflow](https://github.com/01org/libxcam/blob/master/doc/xcam_dataflow_20151230.png)

#### LibXCam OCL Image Processing Pipeline
![xcam ocl pipeline](https://github.com/01org/libxcam/blob/master/doc/xcam_cl_pipeline_20151230.png)

