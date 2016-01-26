* `./autogen.sh`
* `./configure [options]`

        --prefix=PREFIX         install architecture-independent files in PREFIX
                                [/usr/local]
        --enable-debug          enable debug, [default=no]
        --enable-profiling      enable profiling, [default=no]
        --enable-drm            enable drm buffer, [default=yes]
        --enable-aiq            enable Aiq 3A algorithm build, [default=no]
        --enable-gst            enable gstreamer plugin build, [default=no]
        --enable-libcl          enable libcl image processor, [default=no]
        --enable-docs           build Doxygen documentation [default=no]
        --enable-3alib          enable 3A lib build, [default=no]
        --enable-smartlib       enable smart analysis lib build, [default=no

   *Example:*

        OCL:
        ./configure --prefix=/usr --enable-3alib --enable-aiq --enable-gst --enable-drm \
              --enable-libcl --enable-profiling --enable-smartlib

        ISP:
        ./configure --prefix=/usr --enable-3alib --enable-aiq --enable-gst --enable-drm \
              --enable-libcl --enable-profiling --enable-smartlib

* `make && make install`