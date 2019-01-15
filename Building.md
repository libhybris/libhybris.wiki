Some of this is borrowed from or inspired by [this forum thread](https://archlinuxarm.org/forum/viewtopic.php?f=33&t=5951#p33543). The following succeeded on both Ubuntu 14.04 x86_64 and Debian Jessie ARM 32-bit.

1. Install required packages.
    ```
    sudo apt-get install make automake autoconf libtool pkg-config
    ```
1. Get Android headers. Download the tar.gz directly from the package repository page, select the correct Android API level (23 in my case for Android 6.0.1) and put the headers in `usr/include/android-headers`.
    ```
    wget https://launchpad.net/ubuntu/+archive/primary/+files/android-headers_23.orig.tar.gz
    tar -xvzf android-headers_23.orig.tar.gz
    sudo mv -f android-headers-23/23 /usr/include/android-headers
    rm -rf android-headers_23.orig.tar.gz android-headers-23
    ```
1. Get libhybris source and enter the directory
    ```
    git clone git@github.com:libhybris/libhybris.git
    cd libhybris/hybris
    ```
1. Run the auto configuration
    ```
    sudo ./autogen.sh --with-android-headers=/usr/include/android-headers --prefix=/opt/libhybris
    ```
1. Build
    ```
    sudo make
    ```
1. Install
    ```
    sudo make install
    ```