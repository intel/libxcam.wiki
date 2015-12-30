#### Introduction

libXCam is a opensource project for eXtended CAMmera features. libXCam separates image processing and 3A(auto white balance, auto exposure, auto focus) analysis. It's possible to have user-defined 3A algorithms as plugins integrated into libXCam framework based on open APIs. There are both ISP and GPU image processing pipelines. OCL kernels connected together into GPU pipeline which also have libva version in plan.

To register libxcam public maillist, please go to: https://lists.01.org/mailman/listinfo/libxcam 

#### Framework Overview
![xcam framework](https://github.com/01org/libxcam/blob/master/doc/xcam_framework_20151230.png)


#### LibXCam Dataflow Diagram
![xcam dataflow](https://github.com/01org/libxcam/blob/master/doc/xcam_dataflow_20151230.png)

#### LibXCam OCL Image Processing Pipeline
![xcam ocl pipeline](https://github.com/01org/libxcam/blob/master/doc/xcam_cl_pipeline_20151230.png)

