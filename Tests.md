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





1. **Test-device-manager parameters interpret：**  <BR>
   Options:

        Usage: test-device-manager [-a analyzer] [-m mem_type] [-f pixel_fmt] ...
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
             --usb         specify node for usb camera device, enables capture path through USB camera 
                           specify [/dev/video4, /dev/video5] depending on which node USB camera is attached
             --resolution  specify the resolution of usb camera
                           select from [1920x1080, 1280x720 ...], default is [1920x1080]
             -e display_mode    preview mode
                           select from [primary, overlay], default is [primary]
             --sync        set analyzer in sync mode
             -r raw_input  specify the path of raw image as fake source instead of live camera
             -h            help
             --capture capture_stage      specify the capture stage of image
                           capture_stage select from [bayer, tonemapping], default is [tonemapping]
             --tnr         specify temporal noise reduction type, default is tnr off
                           select from [rgb, yuv, both]
             --wdr-mode    specify wdr mode. select from [gaussian, haleq]
             --enable-retinex  enable retinex
             --wavelet-mode  specify wavelet mode
             --pipeline    pipe mode
                           select from [basic, advance, extreme], default is [basic]
             --disable-post disable cl post image processor

    1.1 Local preview test  <BR>

        1.1.1 Primary mode:
          Cl feature tests:
            1) CL preview
             # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme

            2) haar-Wavelet preview
             # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5

            3) hat-Wavelet preview
             # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=2

            4) WDR-gaussian preview
             # test-device-manager -m dma -c -f BA12 -d still -p -a dynamic --pipeline=extreme --wdr-mode=gaussian

            5) WDR-haleq preview
             # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq

            6) Retinex preview
             # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-retinex

          ISP feature tests:
            1) ISP preview
             # test-device-manager -m dma -f NV12 -d video -p -a aiq

            2) Retinex preview
             # test-device-manager -m dma -f NV12 -d video -p -a aiq --enable-retinex


       Overlay mode:
         1) CL preview
           # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme -e overlay

         2) haar-Wavelet preview
           # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5 -e overlay

         3) hat-Wavelet preview
           # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=2 -e overlay

         4) WDR-gaussian preview
           # test-device-manager -m dma -c -f BA12 -d still -p -a dynamic --pipeline=extreme --wdr-mode=gaussian -e overlay

         5) WDR-haleq preview
           # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq -e overlay

         6) Retinex preview
           # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-retinex -e overlay

         ISP feature tests:
         1) ISP preview
           # test-device-manager -m dma -f NV12 -d video -p -a aiq -e overlay

         2) Retinex preview
           # test-device-manager -m dma -f NV12 -d video -p -a aiq --enable-retinex -e overlay


       Preview with raw file:
         1) CL preview
           # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme -r capture_buffer_ba10.raw

         2) haar-Wavelet preview
           # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=5 -r capture_buffer_ba10.raw

         3) hat-Wavelet preview
           # export OCL_TILING=0 && test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=extreme --wavelet-mode=2 -r capture_buffer_ba10.raw

         4) WDR-gaussian preview
           # test-device-manager -m dma -c -f BA12 -d still -p -a dynamic --pipeline=extreme --wdr-mode=gaussian -r capture_buffer_ba12.raw

         5) WDR-haleq preview
           # test-device-manager -m dma -c -d still -p -a dynamic --pipeline=extreme --wdr-mode=haleq -r capture_buffer_ba12.raw

         6) Retinex preview
           # test-device-manager -m dma -c -f BA10 -d still -p -a dynamic --pipeline=advance --enable-retinex -r capture_buffer_ba10.raw


    5.24.3 Raw file grabbing test
         1) BA10 format: 
           # test-device-manager -f BA10 -m mmap -d still -s -i 100 -n 10 --disable-post
         2) BA12 format: 
           # test-device-manager -f BA12 -m mmap -d still -s -i 100 -n 10 --disable-post

    5.24.4 Capture a raw video stream
         ./test-device-manager -m mmap -s -n 30 -f NV12 -d video --disable-post
         ./test-device-manager -m mmap -s -n 30 -f BA10 -d still --disable-post
         ./test-device-manager -m dma -c -s -n 30 -f BA10 -d still --disable-post

5.25. **Test-cl-image parameter interpret：**  <BR>
  Usage: test-cl-image [-t type] [-f format] ... [-i input] [-o output]
         -t type      specify image handler type
                      select from [demo, blacklevel, defect, demosaic, tonemapping, csc, hdr, wb, denoise, gamma, snr, bnr, macc, ee, bayerpipe, yuvpipe, retinex, gauss, wavelet-hat, wavelet-haar]
         -f input_format    specify a input format
         -W image width     specify input image width
         -H image height    specify input image height
         -g output_format   specify a output format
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

    5.25.1 Image processing test
       1) Demo test
         # test-cl-image -t demo -f BA10 -i <inputfile> -o <outputfile>
           e.g.: # test-cl-image -t demo -f BA10 -i capture.raw -o demo.raw

       2) BLC(blacklevel) test
         # test-cl-image -t blacklevel -f BA10 -i <inputfile> -o <outputfile>
           e.g.: # test-cl-image -t blacklevel -f BA10 -i capture.raw -o blc.raw

       3) DPC test
         # test-cl-image -t defect -f BA10 -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t defect -f BA10 -i blc.raw -o dpc.raw

       4) WB(white balance) test
         # test-cl-image -t wb -f BA10 -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t wb -f BA10 -i dpc.raw -o wb.raw

       5) Gamma test
         # test-cl-image -t gamma -f BA10 -i <inputfile> -o <outputfile>
           e.g.: # test-cl-image -t gamma -f BA10 -i wb.raw -o gamma.raw

       6) HDR test
         a. RGBA mode:
           # test-cl-image -t hdr -f BA10 -i <inputfile> -o <outputfile>
             e.g.: # test-cl-image -t hdr -f BA10 -i gamma.raw -o hdr.raw
         b. LAB mode
           # test-cl-image -t hdr -f RGBA -d lab -i <inputfile> -o <outputfile>
             e.g.: # test-cl-image -t hdr -f RGBA -d lab -i gamma.rgba -o hdr.lab

       7) BNR test
         # test-cl-image -t bnr -f BA10 -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t bnr -f BA10 -i hdr.raw -o bnr.raw

       8) Demosaic test
         a. Raw to RGBA (32-bit)
           # test-cl-image -t demosaic -f BA10 -i <inputfile> -o <outputfile>
             e.g.: # test-cl-image -t demosaic -f BA10 -i hdr.raw -o demosaic.rgba
         b. Raw to RGBA64 (64-bit)
           # test-cl-image -t demosaic -f BA10 -g RGBA64 -i <inputfile> -o <outputfile>
             e.g.: # test-cl-image -t demosaic -f BA10 -g RGBA64 -i hdr.raw -o demosaic.rgba64

       9) MACC test
         # test-cl-image -t macc -f RGBA -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t macc -f RGBA -i demosaic.rgba -o macc.rgba

       10) SNR test
         # test-cl-image -t snr -f RGBA -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t snr -f RGBA -i macc.rgba -o snr.rgba

       11) Bilateral(denoise) test
         # test-cl-image -t denoise -f RGBA -i <inputfile> -o <outputfile>
           e.g.: # test-cl-image -t denoise -f RGBA -i macc.rgba -o bilateral.rgba

       12) Color conversion test
         a. RGBA to NV12
           # test-cl-image -t csc -f RGBA -i <inputfile> -o <outputfile> -c rgbatonv12
             e.g.: # test-cl-image -t csc -f RGBA -i macc.rgba -o csc.nv12 -c rgbatonv12

         b. RGBA to LAB
           # test-cl-image -t csc -f RGBA -i <inputfile> -o <outputfile> -c rgbatolab
             e.g.: # test-cl-image -t csc -f RGBA -i macc.rgba -o macc.lab -c rgbatolab

         c. NV12 to RGBA
           # test-cl-image -t csc -f NV12 -i <inputfile> -o <outputfile> -c nv12torgba
             e.g.: # test-cl-image -t csc -f NV12 -i macc.nv12 -o macc.rgba -c nv12torgba

         d. 64-bit to 32-bit
           # test-cl-image -t csc -f RGBA64 -g RGBA -i <inputfile> -o <outputfile> -c rgba64torgba
             e.g.: # test-cl-image -t csc -f RGBA64 -g RGBA -i hdr.rgba64 -o hdr.rgba64to32 -c rgba64torgba

       13) YEENR test
         # test-cl-image -t ee -f NV12 -i <inputfile> -o <inputfile>
           e.g.: # test-cl-image -t ee -f NV12 -i csc.nv12 -o ee.nv12

       14) Retinex test
         # test-cl-image -t retinex -f NV12 -i <inputfile> -o <outputfile> -c rgba64torgba
           e.g.: # test-cl-image -t retinex -f NV12 -i input.nv12 -o output.nv12

       15) Tonemapping test
         # test-cl-image -t tonemapping -f NV12 -i <inputfile> -o <outputfile> -c rgba64torgba
           e.g.: # test-cl-image -t tonemapping -f NV12 -i input.nv12 -o output.nv12

       16) Gauss test
         # test-cl-image -t gauss -f NV12 -i <inputfile> -o <outputfile> -c rgba64torgba
           e.g.: # test-cl-image -t gauss -f NV12 -i input.nv12 -o output.nv12

       17) Wavelet test
         # test-cl-image -t wavelet-haar -f NV12 -i <inputfile> -o <outputfile> -c rgba64torgba
           e.g.: # test-cl-image -t wavelet-haar -f NV12 -i input.nv12 -o output.nv12

         # test-cl-image -t wavelet-hat -f NV12 -i <inputfile> -o <outputfile> -c rgba64torgba
           e.g.: # test-cl-image -t wavelet-hat -f NV12 -i input.nv12 -o output.nv12

5.25. **Gstreamer tests**  <BR>
       Preview tests:
         Command on linux PC:
           # gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

         Command on camera device:
         Cl feature tests:
         1) CL preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         2) haar-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 sync=false

         3) hat-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 sync=false

         4) WDR-gaussian preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         5) WDR-haleq preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         6) Retinex preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 enable-retinex=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         ISP feature tests:
         1) ISP preview
           # gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="<host_ip>" port=3000 blocksize=1024000 sync=false

         2) Retinex preview
           # gst-launch-1.0 xcamsrc sensor-id=3 io-mode=4 analyzer=1 enable-retinex=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false


       Preview with raw-file tests:
         Command on linux PC:
           # gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false

         Command on camera device:
         Cl feature tests:
         1) CL preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         2) haar-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         3) hat-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 wavelet-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         4) WDR-gaussian preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA12" pipe-profile=2 wdr-mode=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         5) WDR-haleq preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA12" pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         6) Retinex preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=1 enable-retinex=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000

         7) Fakesink
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr ! fakesink

       Record videos:
         Command on linux PC:
           # gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! h264parse ! video/x-h264, stream-format=byte-stream ! tee name=rec ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false rec. ! queue ! h264parse ! video/x-h264, stream-format=avc ! qtmux faststart=false ! filesink location=video.mp4

         Command on camera device:
         Cl feature tests:
         1) CL preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         2) haar-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         3) hat-Wavelet preview
           # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wavelet-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         4) WDR-gaussian preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         5) WDR-haleq preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=2 wdr-mode=2 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         6) Retinex preview
           # gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 pipe-profile=1 enable-retinex=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         ISP feature tests:
         1) ISP preview
           # gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

         2) Retinex preview
           # gst-launch-1.0 xcamsrc io-mode=4 sensor-id=3 io-mode=4 analyzer=1 enable-retinex=true ! video/x-raw, format=NV12, width=1920, height=1080, framerate=25/1 ! queue ! vaapiencode_h264 rate-control=cbr ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000 sync=false

5.25. **SOC USB test**  <BR>
    720P:
     # test-device-manager -m dma -f YUYV -d video -e overlay -p --disable-post --usb /dev/videoX --resolution 1280x960
     or: # test-device-manager -m dma -f NV12 -d video -e overlay -p --disable-post --usb /dev/videoX --resolution 1280x960

    1080P:
     # test-device-manager -m dma -f YUYV -d video -e overlay -p --disable-post --usb /dev/videoX --resolution 1920x1080
     or: # test-device-manager -m dma -f NV12 -d video -e overlay -p --disable-post --usb /dev/videoX --resolution 1920x1080


5.25. **Performance tests**  <BR>
      Please refer to: Gstreamer tests --> Preview with raw-file tests

      e.g.: performance test for haar-Wavelet
        a. On linux PC, run command:
          # gst-launch-1.0 -v tcpserversrc host=0.0.0.0 port=3000 ! queue max-size-bytes=0 ! h264parse ! queue ! avdec_h264 ! videoconvert ! video/x-raw, format=BGRx ! ximagesink sync=false
        b. On camera device, run command:
          # export OCL_TILING=0 && gst-launch-1.0 xcamsrc io-mode=4 imageprocessor=1 analyzer=2 fake-input="capture_buffer.raw" input-format="BA10" pipe-profile=2 wavelet-mode=5 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=100/1 ! queue ! vaapiencode_h264 rate-control=cbr cabac=true ! tcpclientsink host="192.168.1.3" port=3000 blocksize=1024000
        c. Record Current fps

        