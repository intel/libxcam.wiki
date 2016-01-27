1. **ISP/3A tests**  <BR>
   Options:

          ./test-device-manager [-a analyzer] -m [mem_type] [-s] [-f format] ......
             -a analyzer   specify a analyzer
                           select from [simple, aiq, dynamic], default is [simple]
             -m mem_type   specify video memory type
                           mem_type select from [dma, mmap], default is [mmap]
             -s            save file to capture_buffer
             -n interval   save file on every [interval] frame
             -c            process image with cl kernel
             -f pixel_fmt  specify output pixel format
                           pixel_fmt select from [NV12, YUYV, BA10, BA12], default is [NV12]
             -d cap_mode   specify capture mode
                           cap_mode select from [video, still], default is [video]
             -b brightness specify brightness level
                           brightness level select from [0, 256], default is [128]
             -i frame_save specify the frame count to save, default is 0 which means endless
             -p            preview on local display
             --usb         specify node for usb camera device, enables capture path through USB camera 
                           specify [/dev/video4, /dev/video5] depending on which node USB camera is attached
             --resolution  specify the resolution of usb camera
                           select from [1920x1080, 1280x720 ...], default is [1920x1080]
             -e display_mode    preview mode
                           select from [primary, overlay], default is [primary]
             --sync        set analyzer in sync mode
             -r raw_input  specify the path of raw image as fake source instead of live camera
             -h            help
   Example:
     1. Capture a raw video stream

             ./test-device-manager -m mmap -s -n 30 -f NV12 -d video
             ./test-device-manager -m mmap -s -n 30 -f BA10 -d still
             ./test-device-manager -m dma -c -s -n 30 -f BA10 -d still
     2. Local display with CL image process

             ./test-device-manager -f BA10 -m dma -c -d still -p -a dynamic
     3. Local display with isp process

             ./test-device-manager -f YUYV -m dma -d video -p -a aiq
     4. Local display with WDR on CL pipeline

             ./test-device-manager -m dma -c -f BA12 -d still -p -a dynamic --enable-wdr

2. **Gstreamer tests**  <BR>

             gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 fake-input="capture_buffer.raw" \
                 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 \
                 rate-control=cbr ! fakesink

3. **Cl feature tests**  <BR>
   Options:

        ./test-cl-image [-f format] -t type -i input -o output
             -t type      specify image handler type
                          select from [demo, blacklevel, demosaic, tonemapping, csc, denoise, bayerpipe, yuvpipe]
             -f input_format    specify a input format
             -g output_format    specify a output format
                          select from [NV12, BA10, RGBA, RGBA64]
             -i input     specify input file path
             -o output    specify output file path
             -c csc_type  specify csc type, default:rgba2nv12
                          select from [rgbatonv12, rgbatolab, rgba64torgba, yuyvtorgba, nv12torgba]
             -b           enable bayer-nr, default: disable
             -h           help
   Example:

        ./test-cl-image -f BA10 -t demosaic -i capture_buffer.grbg  -o capture_buffer.rgba


        