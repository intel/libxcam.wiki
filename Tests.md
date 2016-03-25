1. **ISP/3A tests**  <BR>
   Options:

        ./test-device-manager -m [mem_type] [-f format] -c -d [cap_mode] -a [analyzer] -p ...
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
             -p preview on local display
             --usb          specify node for usb camera device, enables capture path through USB camera 
                           specify [/dev/video4, /dev/video5] depending on which node USB camera is attached
             --resolution   specify the resolution of usb camera
                           select from [1920x1080, 1280x720 ...], default is [1920x1080]
             -e display_mode    preview mode
                           select from [primary, overlay], default is [primary]
             --sync        set analyzer in sync mode
             -r raw_input  specify the path of raw image as fake source instead of live camera
             -h            help

             --capture capture_stage      specify the capture stage of image
                           capture_stage select from [bayer, tonemapping], default is [tonemapping]
             --hdr         specify hdr type, default is hdr off
                           select from [rgb, lab]
             --tnr         specify temporal noise reduction type, default is tnr off
                           select from [rgb, yuv, both]
             --wdr-mode    specify wdr mode. select from [gaussian, haleq]
             --bilateral   enable bilateral noise reduction
             --enable-snr  enable simple noise reduction
             --enable-ee   enable YEENR
             --enable-bnr  enable bayer noise reduction
             --enable-dpc  enable defect pixel correction
             --enable-retinex  enable retinex
             --wavelet-mode  specify wavelet mode
             --pipeline    pipe mode
                           select from [basic, advance, extreme], default is [basic]
             --disable-post disable cl post image processor

   Example:

             1). Capture a raw video stream
                 ./test-device-manager -m mmap -s -n 30 -f NV12 -d video --disable-post
                 ./test-device-manager -m mmap -s -n 30 -f BA10 -d still --disable-post
                 ./test-device-manager -m dma -c -s -n 30 -f BA10 -d still --disable-post

             2). Local display with CL + CL-post image process
                 ./test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme

             3). Local display with isp + CL-post image process
                 ./test-device-manager -m dma -f NV12 -d video -p -a aiq

             4). Local display with WDR on CL pipeline
                 ./test-device-manager -m dma -c -d still -f BA12 -p -a dynamic --pipeline=extreme --wdr-mode=gaussian
                 ./test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq

2. **Gstreamer tests**  <BR>

             1). Fakesink
                 # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 fake-input="capture_buffer.raw" ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! fakesink

             2). preview with raw file
                 Command on Linux PC:
                 # gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false
                 Command on IPCamera device:
                 # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.1" port=3000 blocksize=1024000

3. **Cl feature tests**  <BR>
   Options:

        ./test-cl-image [-f format] -t type -i input -o output
             -t type      specify image handler type
	              select from [demo, blacklevel, defect, demosaic, tonemapping, csc, hdr, wb, denoise, gamma, snr, bnr, macc, ee, bayerpipe, yuvpipe, retinex, gauss, wavelet]
             -f input_format    specify a input format
             -g output_format    specify a output format
                          select from [NV12, BA10, RGBA, RGBA64]
             -i input     specify input file path
             -o output    specify output file path
             -p count     specify cl kernel loop count
             -c csc_type  specify csc type, default:rgba2nv12
                          select from [rgbatonv12, rgbatolab, rgba64torgba, yuyvtorgba, nv12torgba]
             -d hdr_type  specify hdr type, default:rgb
                          select from [rgb, lab]
             -b           enable bayer-nr, default: disable
             -h           help

   Example:

        ./test-cl-image -f BA10 -t demosaic -i capture_buffer.grbg  -o capture_buffer.rgba


        