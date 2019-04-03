* **`Prerequisite`**
  * install gcc/g++, automake, autoconf, libtool, gawk, pkg-config
  * Linux kernel > 3.10
  * install ocl-icd-dev, ocl-icd-opencl-dev, opencl-header(>=2.0)
  * If --enable-libcl, need compile [OpenCL](https://www.freedesktop.org/wiki/Software/Beignet) driver
  * If --enable-gles, --enable-vulkan, or --enable-render, need compile [Mesa](https://www.mesa3d.org)
  * If --enable-opencv, need compile [OpenCV](http://opencv.org) (or: [OpenCV Wiki](https://github.com/opencv/opencv/wiki))
     - bug-fix dependencies.
         - apply commit [opencv 65be9e1](https://github.com/opencv/opencv/commit/65be9e1978eecd51c86725ec185148069fb1d053)
         - apply commit [opencv 1fc60e6](https://github.com/opencv/opencv/commit/1fc60e6d64dc8ffec72891d9ca73c8fe6bba1b8e)
  * If --enable-gst, need install libgstreamer1.0-dev, libgstreamer-plugins-base1.0-dev
  * If --enable-aiq, need get ia_imaging lib which we don't support.

* **`$ ./autogen.sh [options]`**

        --prefix=PREFIX         install architecture-independent files in PREFIX
                                [default=/usr/local]
        --enable-debug          enable debug, [default=no]
        --enable-profiling      enable profiling, [default=no]
        --enable-drm            enable drm buffer, [default=no]
        --enable-aiq            enable Aiq 3A algorithm build, [default=no]
        --enable-gst            enable gstreamer plugin build, [default=no]
        --enable-libcl          enable libcl image processor, [default=yes]
        --enable-gles           enable gles, [default=no]
        --enable-vulkan         enable vulkan, [default=no]
        --enable-opencv         enable opencv library, [default=no]
        --enable-capi           enable libxcam-capi library, [default=no]
        --enable-render         enable texture render with OpenSceneGraph library,
                                [default=no]
        --enable-dnn            enable dnn with OpenVino library, [default=no]
        --enable-docs           build Doxygen documentation, [default=no]
        --enable-3alib          enable 3A lib build, [default=no]
        --enable-smartlib       enable smart analysis lib build, [default=no]

   *Example:*

        $ ./autogen.sh --prefix=/usr --enable-gst --enable-libcl --enable-opencv \
           --enable-gles --enable-vulkan --enable-render --enable-smartlib \
           --enable-profiling

* **`$ make`**

* **`$ sudo make install`**
