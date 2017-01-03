* **`Prerequisite`**

        * install gcc/g++, automake, autoconf, libtool
 * Linux kernel > 3.10
 * install libdrm-dev
 * If --enable-libcl, need compile ocl driver <beignet> https://www.freedesktop.org/wiki/Software/Beignet/
 * If --enable-gst, need install libgstreamer1.0-dev, libgstreamer-plugins-base1.0-dev
 * If --enable-aiq, need get ia_imaging lib which we don't support.

* **`./autogen.sh`**

* **`./configure [options]`**

        --prefix=PREFIX         install architecture-independent files in PREFIX
                                [/usr/local]
        --enable-debug          enable debug, [default=no]
        --enable-profiling      enable profiling, [default=no]
        --enable-drm            enable drm buffer, [default=yes]
        --enable-aiq            enable Aiq 3A algorithm build, [default=no]
        --enable-gst            enable gstreamer plugin build, [default=no]
        --enable-libcl          enable libcl image processor, [default=no]
        --enable-opencv         enable opencv library, [default=no]
        --enable-docs           build Doxygen documentation [default=no]
        --enable-3alib          enable 3A lib build, [default=no]
        --enable-smartlib       enable smart analysis lib build, [default=no]

   *Example:*

        ./configure --prefix=/usr --enable-3alib --enable-aiq --enable-gst --enable-drm \
              --enable-libcl --enable-opencv --enable-profiling --enable-smartlib

* **`make && make install`**
