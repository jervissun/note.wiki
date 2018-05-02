

[FFmpeg之一编译ForAndroid](https://blog.csdn.net/xiaoru5127/article/details/51524795)

##-- Modify 4 lines with the number from 3565 to 3568 in the configure script in ffmpeg folder.
#SLIBNAME_WITH_MAJOR='$(SLIBNAME).$(LIBMAJOR)'  
#LIB_INSTALL_EXTRA_CMD='$$(RANLIB) "$(LIBDIR)/$(LIBNAME)"'  
#SLIB_INSTALL_NAME='$(SLIBNAME_WITH_VERSION)'  
#SLIB_INSTALL_LINKS='$(SLIBNAME_WITH_MAJOR) $(SLIBNAME)'  

SLIBNAME_WITH_MAJOR='$(SLIBPREF)$(FULLNAME)-$(LIBMAJOR)$(SLIBSUF)'  
LIB_INSTALL_EXTRA_CMD='$$(RANLIB)"$(LIBDIR)/$(LIBNAME)"'  
SLIB_INSTALL_NAME='$(SLIBNAME_WITH_MAJOR)'  
SLIB_INSTALL_LINKS='$(SLIBNAME)' 

------------- 
Below is the script for compilation.
Go to the ffmpeg-4.0 source folder, then run the script.

```bash
#!/bin/bash

make clean

export CPU=arm
export NDK=/root/android-ndk-r16b
export PREBUILT=$NDK/toolchains/arm-linux-androideabi-4.9/prebuilt
export SYSROOT=$NDK/sysroot
export PREFIX=/tmp/ffmpeg4.0-install/android/$CPU

build_one(){
./configure --target-os=linux --prefix=$PREFIX   --enable-cross-compile     --enable-runtime-cpudetect     --disable-asm     --arch=arm     --cc=$PREBUILT/linux-x86_64/bin/arm-linux-androideabi-gcc     --cross-prefix=$PREBUILT/linux-x86_64/bin/arm-linux-androideabi-     --disable-x86asm  --disable-stripping     --nm=$PREBUILT/linux-x86_64/bin/arm-linux-androideabi-nm --sysroot=$SYSROOT --enable-gpl --enable-shared --disable-static --enable-small     --disable-ffprobe --disable-ffplay --disable-ffmpeg --disable-debug     --extra-cflags="-fPIC -DANDROID -D__thumb__ -mthumb -Wfatal-errors -Wno-deprecated -mfloat-abi=softfp -marm -march=armv7-a"
}

build_one

make
#make -B OS=android ARCH=arm64 TARGET=android-21 NDKLEVEL=21
make install


```