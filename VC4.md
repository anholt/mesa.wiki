This is the Mesa driver for Broadcom VC4.  It is notably used in the Raspberry Pi hardware, and the driver is included as an option as of the 2016-02-09 Rasbpian release.

## Enabling the driver (raspbian)

Enabling the driver is controlled using `raspi-config`.  Select `Advanced Options` option and then `GL Driver`.

Raspbian only supports vc4 on the Raspberry PI 2 and later.  The driver supports Raspberry Pi 1, but raspi-config refuses to do it.

## Enabling the driver (other distributions)

There should be nothing specific to do to enable the driver on current Debian or Fedora.

## Building Mesa yourself

If you're interested in hacking on VC4, you'll need to build your own copy of Mesa.

    sudo apt-get build-dep libgl1-mesa-dri

    sudo apt-get install \
        autoconf \
        bison \
        flex \
        gettext \
        libdrm-dev \
        libexpat1-dev \
        libtool \
        libudev-dev \
        libx11-xcb-dev \
        libxcb-dri2-0-dev \
        libxcb-glx0-dev \
        libxcb-xfixes0-dev \
        libxdamage-dev \
        libxext-dev \
        libxfixes-dev \
        python-mako \
        x11proto-dri2-dev \
        x11proto-gl-dev

    git clone git://anongit.freedesktop.org/mesa/mesa
    cd mesa

    ./autogen.sh \
         --prefix=$HOME/prefix \
         --with-gallium-drivers=vc4 \
         --with-dri-drivers= \
         --with-egl-platforms=x11,drm

    make install

Once you've built your local copy of the driver, you can run an application with it by prefixing your command with the following script:

    exec env \
        LD_LIBRARY_PATH=$HOME/prefix/lib \
        LIBGL_DRIVERS_PATH=$HOME/lib \
        GBM_DRIVERS_PATH=$HOME/lib \
        $@
