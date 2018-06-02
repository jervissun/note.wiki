
1. [在Android下编译ffmpeg+x264+libfdk-aac的常见问题和解决方法](https://blog.csdn.net/x5_miao/article/details/72629448)  
1. [Compile FFMPEG with x264 supported](https://www.jianshu.com/p/8cad10df3470)   
1. [Blog of MaBeiJianXi](https://blog.csdn.net/mabeijianxi) 
1. [MaBeiJianXi's Github](https://github.com/mabeijianxi)   
1. [编译Android下可执行命令的FFmpeg](https://blog.csdn.net/mabeijianxi/article/details/72904694)  
1. [Android最简单的基于FFmpeg的例子(三)---编译FFmpeg成一个SO库](http://www.ihubin.com/blog/android-ffmpeg-demo-3/)  
1. [Android平台下编译FFmpeg用于视频压缩处理](https://blog.csdn.net/tijjyire/article/details/78287790?locationNum=2&fps=1)  
[FFmpeg之一编译ForAndroid](https://blog.csdn.net/xiaoru5127/article/details/51524795)  
1. [linux下ffmpeg库 ARM交叉编译](https://blog.csdn.net/tgww88/article/details/51393570)  
1. [ffmpeg ./configure参数说明](http://www.cnblogs.com/azraelly/archive/2012/12/31/2840541.html)  

##-- Modify 4 lines with the number from 3565 to 3568 in the configure script in ffmpeg folder.
#SLIBNAME_WITH_MAJOR='$(SLIBNAME).$(LIBMAJOR)'  
#LIB_INSTALL_EXTRA_CMD='$$(RANLIB) "$(LIBDIR)/$(LIBNAME)"'  
#SLIB_INSTALL_NAME='$(SLIBNAME_WITH_VERSION)'  
#SLIB_INSTALL_LINKS='$(SLIBNAME_WITH_MAJOR) $(SLIBNAME)'  

SLIBNAME_WITH_MAJOR='$(SLIBPREF)$(FULLNAME)-$(LIBMAJOR)$(SLIBSUF)'  
LIB_INSTALL_EXTRA_CMD='$$(RANLIB)"$(LIBDIR)/$(LIBNAME)"'  
SLIB_INSTALL_NAME='$(SLIBNAME_WITH_MAJOR)'  
SLIB_INSTALL_LINKS='$(SLIBNAME)' 

**Below script works in NDK r13b Linux version.**
```bash
#!/bin/bash
## The path to the NDK.
# export NDK=/root/android-ndk-r16b
export NDK=/root/android-ndk-r13b

## Version of the targeted NDK platform.
#export SYSROOT=$NDK/platforms/android-14/arch-arm/
export SYSROOT=$NDK/platforms/android-14/arch-arm

## The cross-compile toolchain
export TOOLCHAIN=$NDK/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64

## The cross-compile toolchain gcc
export GCC=$TOOLCHAIN/bin/arm-linux-androideabi-gcc-4.9

export PATH=$TOOLCHAIN/bin:$PATH

## The CPU architecture.
export CPU=arm

## Where to install the compiled libraries and binaries.
## We'll use the sub folder android in the current directory for this purpose.
export PREFIX=./android/$CPU
mkdir -p $PREFIX

## --------------------------------
export ADDI_CFLAGS="-marm"

config_para()
{
./configure  --prefix=$PREFIX  --enable-shared  --disable-static  --disable-doc  --disable-ffmpeg  --disable-ffplay  --disable-ffprobe  --disable-avdevice  --disable-doc  --disable-symver  --cross-prefix=$TOOLCHAIN/bin/arm-linux-androideabi-  --target-os=linux  --arch=arm  --enable-cross-compile  --sysroot=$SYSROOT  --extra-cflags="-Os -fpic $ADDI_CFLAGS "  --extra-ldflags="$ADDI_LDFLAGS"  $ADDITIONAL_CONFIGURE_FLAG
}
#config_para

make clean
make
make install

```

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