### 1. Test-surround-view
    Usage: test-surround-view --module MODULE --input0 input.nv12 --input1 input1.nv12 --input2 input2.nv12 ...
      --module            processing module, selected from: soft, gles
      --                  read calibration files from exported path $FISHEYE_CONFIG_PATH
      --input0            input image(NV12)
      --input1            input image(NV12)
      --input2            input image(NV12)
      --input3            input image(NV12)
      --output            output image(NV12/MP4)
      --in-w              optional, input width, default: 1280
      --in-h              optional, input height, default: 800
      --out-w             optional, output width, default: 1920
      --out-h             optional, output height, default: 640
      --topview-w         optional, output width, default: 1280
      --topview-h         optional, output height, default: 720
      --scale-mode        optional, scaling mode for geometric mapping,
      --                  select from [singleconst/dualconst/dualcurve], default: singleconst
      --frame-mode        optional, times of buffer reading, select from [single/multi], default: multi
      --save              optional, save file or not, select from [true/false], default: true
      --save-topview      optional, save top view video, select from [true/false], default: false
      --loop              optional, how many loops need to run, default: 1
      --help              usage

The calibration files(intrinsic paramters and extrinsic parameters) should be stored in "**FISHEYE_CONFIG_PATH**" directory, and then export the path:

        export FISHEYE_CONFIG_PATH=/etc/xcam/calibration

##### 1.1 Quality tests

    1) GLES module
      a. NV12 output
       $ test-surround-view --module gles --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.nv12 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save true --save-topview true --loop 1

      b. MP4 output
       $ test-surround-view --module gles --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save true --save-topview true --loop 1

    2) CPU module
      a. NV12 output
       $ test-surround-view --module soft --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.nv12 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save true --save-topview true --loop 1

      b. MP4 output
       $ test-surround-view --module soft --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save true --save-topview true --loop 1

##### 1.2 Performance tests

    1) GLES module
     $ test-surround-view --module gles --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.nv12 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save false --save-topview false --loop 1000

    2) CPU module
     $ test-surround-view --module soft --input0 input0.nv12 --input1 input1.nv12 --input2 input2.nv12 --input3 input3.nv12 --output output.nv12 --in-w 1280 --in-h 800 --out-w 1920 --out-h 640 --topview-w 1280 --topview-h 720 --scale-mode dualconst --frame-mode multi --save false --save-topview false --loop 1000


### 2. Test-image-stitching
    Usage: test-image-stitching --input file --output file  [--output-w width] [--input-h height] ...
      --input             input image(NV12)
      --output            output image(NV12)
      --input-w           optional, input width, default: 1920
      --input-h           optional, input height, default: 1080
      --output-w          optional, output width, default: 1920
      --output-h          optional, output width, default: 960
      --res-mode          optional, image resolution mode, select from [1080p/1080p4/4k], default: 1080p
      --surround-mode     optional, stitching surround mode, select from [sphere, bowl], default: sphere
      --scale-mode        optional, image scaling mode, select from [local/global], default: local
      --enable-seam       optional, enable seam finder in blending area, default: no
      --enable-fisheyemap optional, enable fisheye map, default: no
      --enable-lsc        optional, enable lens shading correction, default: no
      --fm-ocl            optional, enable ocl for feature match, select from [true/false], default: false
      --fisheye-num       optional, the number of fisheye lens, default: 2
      --all-in-one        optional, all fisheye in one image, select from [true/false], default: true
      --save              optional, save file or not, select from [true/false], default: true
      --save-top-view     optional, save top view videos. default: no
      --save-free-view    optional, save rectified(free) view videos. default: no
      --framerate         optional, framerate of saved video, default: 30.0
      --loop              optional, how many loops need to run for performance test, default: 1
      --help              usage

For surround view mode, the calibration files(intrinsic paramters and extrinsic parameters) should be stored in "**FISHEYE_CONFIG_PATH**" directory, and then export the path:

        export FISHEYE_CONFIG_PATH=/etc/xcam/calibration

##### 2.1 Quality tests

    1) Panorama mode (2-camera)
     $ test-image-stitching --input input.nv12 --output output.mp4 --input-w 1920 --input-h 1080 --output-w 1920 --output-h 960  --surround-mode sphere --scale-mode local --enable-fisheyemap --res-mode 1080p --fm-ocl false --framerate 30.0 --save true --loop 1

    2) Surround view mode (4-camera)
     $ test-image-stitching --input input0.nv12 --input input1.nv12 --input input2.nv12 --input input3.nv12  --output output.mp4 --input-w 1280 --input-h 800 --output-w 1920 --output-h 640 --scale-mode local --enable-fisheyemap --res-mode 1080p4 --surround-mode bowl --fm-ocl false --framerate 30.0 --fisheye-num 4 --all-in-one false --save true --loop 1

##### 2.2 Performance tests

    1) Panorama mode (2-camera)
     $ test-image-stitching --input input.nv12 --output output.mp4 --input-w 1920 --input-h 1080 --output-w 1920 --output-h 960  --surround-mode sphere --scale-mode local --enable-fisheyemap --res-mode 1080p --fm-ocl false --framerate 30.0 --save false --loop 1000

    2) Surround view mode (4-camera)
     $ test-image-stitching --input input0.nv12 --input input1.nv12 --input input2.nv12 --input input3.nv12  --output output.mp4 --input-w 1280 --input-h 800 --output-w 1920 --output-h 640 --scale-mode local --enable-fisheyemap --res-mode 1080p4 --surround-mode bowl --fm-ocl false --framerate 30.0 --fisheye-num 4 --all-in-one false --save false --loop 1000


### 3. Test-gles-handler
    Usage: test-gles-handler --type TYPE --input0 input.nv12 --input1 input1.nv12 --output output.nv12 ...
      --type              processing type, selected from: copy, remap, blend
      --input0            input image(NV12)
      --input1            input image(NV12)
      --output            output image(NV12/MP4)
      --in-w              optional, input width, default: 1280
      --in-h              optional, input height, default: 800
      --out-w             optional, output width, default: 1280
      --out-h             optional, output height, default: 800
      --save              optional, save file or not, select from [true/false], default: true
      --loop              optional, how many loops need to run, default: 1
      --help              usage

##### 3.1 Quality tests

    1) Copy test
     $ test-gles-handler --type copy --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

    2) Remap test
     $ test-gles-handler --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

    3) Blend test
     $ test-gles-handler --type blend --input0 input0.nv12 --input1 input1.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

##### 3.2 Performance tests

    1) Copy test
     $ test-gles-handler --type copy --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000

    2) Remap test
     $ test-gles-handler --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000

    3) Blend test
     $ test-gles-handler --type blend --input0 input0.nv12 --input1 input1.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000


### 4. Test-vk-handler
    Usage: test-vk-handler --type TYPE --input0 input.nv12 --output output.nv12 ...
      --type              processing type, selected from: copy, remap
      --input0            input image(NV12)
      --output            output image(NV12/MP4)
      --in-w              optional, input width, default: 1280
      --in-h              optional, input height, default: 800
      --out-w             optional, output width, default: 1280
      --out-h             optional, output height, default: 800
      --save              optional, save file or not, select from [true/false], default: true
      --loop              optional, how many loops need to run, default: 1
      --help              usage

##### 4.1 Quality tests

    1) Copy test
     $ test-vk-handler --type copy --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

    2) Remap test
     $ test-vk-handler --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

##### 4.2 Performance tests

    1) Copy test
     $ test-vk-handler --type copy --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000

    2) Remap test
     $ test-vk-handler --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000


### 5. Test-soft-image
    Usage: test-soft-image --type TYPE --input0 input.nv12 --input1 input1.nv12 --output output.nv12 ...
      --type              processing type, selected from: blend, remap
      --input0            input image(NV12)
      --input1            input image(NV12)
      --output            output image(NV12/MP4)
      --in-w              optional, input width, default: 1280
      --in-h              optional, input height, default: 800
      --out-w             optional, output width, default: 1280
      --out-h             optional, output height, default: 800
      --save              optional, save file or not, select from [true/false], default: true
      --loop              optional, how many loops need to run, default: 1
      --help              usage

##### 5.1 Quality tests

    1) Remap test
     $ test-soft-image --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

    2) Blend test
     $ test-vk-handler --type blend --input0 input0.nv12 --input1 input1.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save true --loop 1000

##### 5.2 Performance tests

    1) Remap test
     $ test-soft-image --type remap --input0 input0.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000

    2) Blend test
     $ test-vk-handler --type blend --input0 input0.nv12 --input1 input1.nv12 --output output.mp4 --in-w 1280 --in-h 800 --out-w 1280 --out-h 800 --save false --loop 1000


### 6. Test-image-blend
    Usage: test-image-blend --input0 file --input1 file --output file [--input-w0 width] [--input-w1 width] [--input-h height] [--output-w width] 
      --input0,     first image(NV12)
      --input1,     second image(NV12)
      --output,     output image(NV12) PREFIX
      --input-w0,   optional, input width; default:1280
      --input-w1,   optional, input width; default:1280
      --input-h,    optional, input height; default:960
      --output-w,   optional, output width; default:1920, output height is same as input height.
      --loop,       optional, how many loops need to run for performance test, default 0; 
      --save,       optional, save file or not, default true; select from [true/false]
      --enable-geo, optional, enable geo map image frist. default: no
      --help,       usage

##### 6.1 Quality tests
    1) Blender
     $ test-image-blend --input0 left.nv12 --input1 right.nv12 --output blend.nv12 --input-w0 1920 --input-w1 1920 --input-h 1080 --output-w 2800

    2) Blender + geometry
     $ test-image-blend --input0 left.nv12 --input1 right.nv12 --output blend.nv12 --input-w0 1920 --input-w1 1920 --input-h 1080 --output-w 2800 --enable-geo

##### 6.2 Performance tests
    1) Blender
     $ test-image-blend --input0 left.nv12 --input1 right.nv12 --output blend.nv12 --input-w0 1920 --input-w1 1920 --input-h 1080 --output-w 2800 --save false --loop 1000

    2) Blender + geometry
     $ test-image-blend --input0 left.nv12 --input1 right.nv12 --output blend.nv12 --input-w0 1920 --input-w1 1920 --input-h 1080 --output-w 2800 --enable-geo --save false --loop 1000


### 7. Test-video-stabilization
    Usage: test-video-stabilization --input file --output file [--input-w width] [--input-h height] ...
      --input        input image(NV12)
      --output       output image(NV12)
      --input-w      optional, input width; default:1920
      --input-h      optional, input height; default:1080
      --gyro         input gyro pose data
      --save         optional, save file or not, select from [true/false], default: true
      --loop         optional, how many loops need to run for performance test, default: 1
      --help         usage

##### 7.1 Quality tests
    $ test-video-stabilization --input input.nv12 --output output.mp4 --gyro gyro-data.csv --save true

##### 7.2 Performance tests
    $ test-video-stabilization --input input.nv12 --output output.mp4 --gyro gyro-data.csv --save false --loop 100


### 8. Test-cl-image
    Usage: test-cl-image [-t type] [-f format] ... [-i input] [-o output]
      -t type            specify image handler type
                         select from [demo, csc, retinex, dcp, gauss, wavelet-haar, 3d-denoise, fisheye]
      -f input_format    specify a input format
      -W image width     specify input image width
      -H image height    specify input image height
      -g output_format   specify a output format
                         select from [NV12, BA10, RGBA]
      -i input           specify input file path
      -o output          specify output file path
      -c csc_type        specify csc type, default:rgba2nv12
                         select from [rgbatonv12, yuyvtorgba, nv12torgba]
      -h                 help

##### 8.1 Image processing tests
    1) Demo test
     $ test-cl-image -t demo -f BA10 -i <inputfile> -o <outputfile>
       e.g.: $ test-cl-image -t demo -f BA10 -i capture.raw -o demo.raw

    2) Color conversion test
      a. RGBA to NV12
       $ test-cl-image -t csc -f RGBA -i <inputfile> -o <outputfile> -c rgbatonv12
         e.g.: $ test-cl-image -t csc -f RGBA -i macc.rgba -o csc.nv12 -c rgbatonv12

      b. NV12 to RGBA
       $ test-cl-image -t csc -f NV12 -i <inputfile> -o <outputfile> -c nv12torgba
         e.g.: $ test-cl-image -t csc -f NV12 -i macc.nv12 -o macc.rgba -c nv12torgba

    3) Retinex test
     $ test-cl-image -t retinex -f NV12 -i <inputfile> -o <outputfile>
       e.g.: $ test-cl-image -t retinex -f NV12 -i input.nv12 -o output.nv12

    4) Dcp test
     $ test-cl-image -t dcp -f NV12 -i <inputfile> -o <outputfile>
       e.g.: $ test-cl-image -t dcp -f NV12 -i input.nv12 -o output.nv12

    5) Wavelet test
      a. Haar-wavelet
       $ test-cl-image -t wavelet-haar -f NV12 -i <inputfile> -o <outputfile>
         e.g.: $ test-cl-image -t wavelet-haar -f NV12 -i input.nv12 -o output.nv12

    6) 3D-Denoise test
     $ test-cl-image -t 3d-denoise -f NV12 -i <inputfile> -o <outputfile>
       e.g.: $ test-cl-image -t 3d-denoise -f NV12 -i input.nv12 -o output.nv12

    7) fisheye test
     $ test-cl-image -t 3d-denoise -f NV12 -i <inputfile> -o <outputfile>
       e.g.: $ test-cl-image  -t fisheye -f NV12 -i input.nv12 -o output.nv12


### 9. Test-pipe-manager
    Usage: test-pipe-manager [--format=NV12] [--width=1920] ...
      --format           specify output pixel format, default is NV12
      --width            specify input image width, default is 1920
      --height           specify input image height, default is 1080
      --fake-input       specify the path of image as fake source
      --defog-mode       specify defog mode
                         select from [disabled, retinex, dcp], default is [disabled]
      --wavelet-mode     specify wavelet denoise mode, default is disable
                         select from [0:disable, 1:Hat Y, 2:Hat UV, 3:Haar Y, 4:Haar UV, 5:Haar YUV, 6:Haar Bayes Shrink]
      --3d-denoise       specify 3D Denoise mode
                         select from [disabled, yuv, uv], default is [disabled]
      --enable-wireframe enable wire frame
      --enable-warp      enable image warp
      --display-mode     display mode
                         select from [primary, overlay], default is [primary]
      -p                 enable local display, need root privilege
      -h                 help

##### 9.1 Local preview tests
    1) Normal preview
      1080p:
       # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 -p
      720p:
       # test-pipe-manager --format=NV12 --width=1280 --height=960 --fake-input=input.nv12 --display-mode=overlay -p

    2) Haar-Wavelet preview
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --wavelet-mode=5 -p

    3) Haar-BayesShrink preview
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --wavelet-mode=6 -p

    4) Retinex preview
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --defog-mode=retinex -p

    5) Dcp preview
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --defog-mode=dcp -p

    6) Wireframe preview (need face detection plugin)
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --enable-wireframe -p

    7) 3D-Denoise preview
     # test-pipe-manager --format=NV12 --width=1920 --height=1080 --fake-input=input.nv12 --3d-denoise=yuv -p


### 10. xcamfilter plugin

##### 10.1 Preview with videotestsrc plugin
    Command on linux PC:
      $ gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

    Command on camera device:
      $ gst-launch-1.0 videotestsrc ! video/x-raw,format=NV12,width=1920,height=1080 ! xcamfilter copy-mode=1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

##### 10.2 Preview with filesrc plugin
    Command on linux PC:
      $ gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

    Command on camera device:
      1) Normal preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      2) Haar-Wavelet preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 wavelet-mode=5 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      3) Haar-BayesShrink preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 wavelet-mode=6 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      4) Retinex preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 defog-mode=retinex ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      5) Dcp preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 defog-mode=dcp ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      6) Wireframe preview (need face detection plugin)
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 enable-wireframe=true ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      7) 3D-Denoise preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 denoise-3d=yuv ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      8) DVS preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 buffercount=32 enable-warp=1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      9) Stitch preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 enable-stitch=true stitch-scale=local stitch-fisheye-map=true stitch-lsc=true stitch-fm-ocl=true stitch-res-mode=1080p ! video/x-raw, foramt=NV12, width=1920, height=960 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

##### 10.3 Record videos
    Command on camera device:
      1) Normal preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 enable-wireframe=true ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      2) Haar-Wavelet preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 wavelet-mode=5 ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      3) Haar-BayesShrink preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 wavelet-mode=6 ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      4) Retinex preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 defog-mode=retinex ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      5) Dcp preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 defog-mode=dcp ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      6) Wireframe preview (need face detection plugin)
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 enable-wireframe=true ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      7) 3D-Denoise preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 denoise-3d=yuv ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      8) DVS preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 buffercount=32 enable-warp=1 ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4

      9) Stitch preview
       $ gst-launch-1.0 filesrc location=input.nv12 ! videoparse width=1920 height=1080 format=nv12 ! xcamfilter copy-mode=1 enable-stitch=true stitch-scale=local stitch-fisheye-map=true stitch-lsc=true stitch-fm-ocl=true stitch-res-mode=1080p ! video/x-raw, foramt=NV12, width=1920, height=960 ! queue ! vaapiencode_h264 rate-control=cbr ! qtmux ! filesink location=test.mp4


### 11. Install 3a/smart plugins
> Install 3a/smart plugins if needed, libxcam will load the dynamic libraries automatically.

    # cp libxcam_3a_xxx.so /usr/lib/xcam/plugins/3a/
    # cp libxcam_smart_xxx.so /usr/lib/xcam/plugins/smart/


### 12. xcamsrc plugin

##### 12.1 Preview tests
    Command on linux PC:
      $ gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

    Command on camera device:
      Cl feature tests:
        1) CL preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        2) Haar-Wavelet preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 sync=false

        3) Haar-BayesShrink preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=6 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 sync=false

        4) Haleq-WDR preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        5) Retinex preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 defog-mode=retinex ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        6) Dcp preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 defog-mode=dcp ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        7) Wireframe preview (need face detection plugin)
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 enable-wireframe=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        8) 3D-Denoise preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 denoise-3d=yuv ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      ISP feature tests:
        1) ISP preview
         $ gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="<host_ip>" port=3000 blocksize=1024000 sync=false

        2) Retinex preview
         $ gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 defog-mode=retinex ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        3) Dcp preview
         $ gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 defog-mode=dcp ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        4) Wireframe preview (need face detection plugin)
         $ gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 enable-wireframe=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

##### 12.2 Preview with raw-file tests
    Command on linux PC:
      $ gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

    Command on camera device:
      Cl feature tests:
        1) CL preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        2) Haar-Wavelet preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        3) Haar-BayesShrink preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 wavelet-mode=6 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        4) Haleq-WDR preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA12" pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        5) Retinex preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=1 defog-mode=retinex ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        6) Dcp preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=1 defog-mode=dcp ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        7) Wireframe preview (need face detection plugin)
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer_face.raw" input-format="BA10" pipe-profile=1 enable-wireframe=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        8) 3D-Denoise preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer_face.raw" input-format="BA10" pipe-profile=1 denoise-3d=yuv ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

        9) Fakesink
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr ! fakesink

##### 12.3 Record videos
    Command on linux PC:
      $ gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! h264parse ! video/x-h264, stream-format=byte-stream ! tee name=rec ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false rec. ! queue ! h264parse ! video/x-h264, stream-format=avc ! qtmux faststart=false ! filesink location=video.mp4

    Command on camera device:
      Cl feature tests:
        1) CL preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        2) Haar-Wavelet preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        3) Haar-BayesShrink preview
         $ export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=6 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        4) Haleq-WDR preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        5) Retinex preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 defog-mode=retinex ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        6) Dcp preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 defog-mode=dcp ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        7) Wireframe preview (need face detection plugin)
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 enable-wireframe=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        8) 3D-Denoise preview
         $ gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 denoise-3d=yuv ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

      ISP feature tests:
        1) ISP preview
         $ gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        2) Retinex preview
         $ gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 defog-mode=retinex ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        3) Dcp preview
         $ gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 defog-mode=dcp ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

        4) Wireframe preview (need face detection plugin)
         $ gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 enable-wireframe=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false


### 13. Test-device-manager
    Usage: test-device-manager [-a analyzer] [-m mem_type] [-f pixel_fmt] ...
      -a analyzer        specify a analyzer
                         select from [simple, aiq, dynamic], default is [simple]
      -m mem_type        specify video memory type
                         mem_type select from [dma, mmap], default is [mmap]
      -s                 save file to capture_buffer
      -n interval        save file on every [interval] frame
      -c                 process image with cl kernel
      -f pixel_fmt       specify output pixel format
                         pixel_fmt select from [NV12, YUYV, BA10, BA12], default is [NV12]
      -W image_width     specify image width, default is [1920]
      -H image_height    specify image height, default is [1080]
      -d cap_mode        specify capture mode
                         cap_mode select from [video, still], default is [video]
      -b brightness      specify brightness level
                         brightness level select from [0, 256], default is [128]
      -i frame_save      specify the frame count to save, default is 0 which means endless
      -p preview on      local display
      --usb              specify node for usb camera device, enables capture path through USB camera 
                         specify [/dev/video4, /dev/video5] depending on which node USB camera is attached
      -e display_mode    preview mode
                         select from [primary, overlay], default is [primary]
      --sync             set analyzer in sync mode
      -r raw_input       specify the path of raw image as fake source instead of live camera
      --capture          capture_stage specify the capture stage of image
                         capture_stage select from [bayer, tonemapping], default is [tonemapping]
      --wdr-mode         specify wdr mode. select from [gaussian, haleq]
      --defog-mode mode  enable defog
                         select from [disabled, retinex, dcp], default is [disabled]
      --wavelet-mode     specify wavelet denoise mode, default is off
                         select from [0:disable, 1:Hat Y, 2:Hat UV, 3:Haar Y, 4:Haar UV, 5:Haar YUV, 6:Haar Bayes Shrink]
      --3d-denoise       specify 3D Denoise mode
                         select from [disabled, yuv, uv], default is [disabled]
      --enable-wireframe enable wire frame
      --pipeline         pipe mode
                         select from [basic, advance, extreme], default is [basic]
      --disable-post     disable cl post image processor
      -h                 help

##### 13.1 Local preview with primary mode
    Cl feature tests:
      1) CL preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme

      2) Haar-Wavelet preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5

      3) Haar-BayesShrink preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=6

      4) Haleq-WDR preview
       # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq

      5) Retinex preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=retinex

      6) Dcp preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=dcp

      7) Wireframe preview (need face detection plugin)
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-wireframe

      8) 3D-Denoise preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --3d-denoise=yuv

    ISP feature tests:
      1) ISP preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq

      2) Retinex preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --defog-mode=retinex

      3) Dcp preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --defog-mode=dcp

      4) Wireframe preview (need face detection plugin)
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --enable-wireframe

##### 13.2 Local preview with overlay mode
    Cl feature tests:
      1) CL preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme -e overlay

      2) Haar-Wavelet preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5 -e overlay

      3) Haar-BayesShrink preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=6 -e overlay

      4) Haleq-WDR preview
       # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq -e overlay

      5) Retinex preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=retinex -e overlay

      6) Dcp preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=dcp -e overlay

      7) Wireframe preview (need face detection plugin)
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-wireframe  -e overlay

      8) 3D-Denoise preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --3d-denoise=yuv -e overlay

    ISP feature tests:
      1) ISP preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq -e overlay

      2) Retinex preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --defog-mode=retinex -e overlay

      3) Dcp preview
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --defog-mode=dcp -e overlay

      4) Wireframe preview (need face detection plugin)
       # test-device-manager -m dma -f NV12 -d video -p -a aiq --enable-wireframe -e overlay

##### 13.3 Local preview with raw file
    Cl feature tests:
      1) CL preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme -r capture_buffer_ba10.raw

      2) Haar-Wavelet preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5 -r capture_buffer_ba10.raw

      3) Haar-BayesShrink preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=6 -r capture_buffer_ba10.raw

      4) Haleq-WDR preview
       # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq -r capture_buffer_ba12.raw

      5) Retinex preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=retinex -r capture_buffer_ba10.raw

      6) Dcp preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --defog-mode=dcp -r capture_buffer_ba10.raw

      7) Wireframe preview (need face detection plugin)
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-wireframe -r capture_buffer_ba10_face.raw

      8) 3D-Denoise preview
       # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --3d-denoise=yuv -r capture_buffer_ba10.raw

##### 13.4 Raw file grabbing tests
    1) BA10 format: 
     # test-device-manager -f BA10 -m mmap -d still -s -i 100 -n 10 --disable-post

    2) BA12 format: 
     # test-device-manager -f BA12 -m mmap -d still -s -i 100 -n 10 --disable-post

##### 10.5 Capture a raw video stream
    # test-device-manager -m mmap -s -n 30 -f NV12 -d video --disable-post
    # test-device-manager -m mmap -s -n 30 -f BA10 -d still --disable-post
    # test-device-manager -m dma -c -s -n 30 -f BA10 -d still --disable-post


### 14. USB camera
    720P:
      # test-device-manager -m dma -f YUYV -W 1280 -H 960 -d video -e overlay -p --disable-post --usb /dev/videoX
      or: # test-device-manager -m dma -f NV12 -W 1280 -H 960 -d video -e overlay -p --disable-post --usb /dev/videoX

    1080P:
      # test-device-manager -m dma -f YUYV -W 1280 -H 960 -d video -e overlay -p --disable-post --usb /dev/videoX
      or: # test-device-manager -m dma -f NV12 -W 1280 -H 960 -d video -e overlay -p --disable-post --usb /dev/videoX