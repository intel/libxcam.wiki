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

1. **Cl feature tests**  <BR>
   Options:

        ./test-cl-image [-f format] -t type -i input -o output
            -t type      specify image handler type
                         select from [demo, blacklevel, defect, demosaic, csc, hdr]
            -f format    specify a format
                         select from [NV12, BA10]
            -i input     specify input file path
            -o output    specify output file path
            -h           help
   Example:

        ./test-cl-image -f BA10 -t demosaic -i capture_buffer.grbg  -o capture_buffer.rgba


        