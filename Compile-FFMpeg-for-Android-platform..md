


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
./configure --disable-x86asm 
#--disable-ffserver \

# NDK的路径，根据自己的安装位置进行设置 
export NDK_HOME=/root/android-ndk-r16b
export PATH=$NDK_HOME:$PATH
# 编译针对的平台，可以根据自己的需求进行设置 
# 这里选择最低支持android-14, arm架构，生成的so库是放在。
============================
#!/bin/bash
make clean
# NDK的路径，根据自己的安装位置进行设置 
export NDK_HOME=/root/android-ndk-r16b
export PATH=$NDK_HOME:$PATH
# 编译针对的平台，可以根据自己的需求进行设置 
# 这里选择最低支持android-14, arm架构，生成的so库是放在。
export NDK=$NDK_HOME

export SYSROOT=$NDK/platforms/android-14/arch-arm/
export TOOLCHAIN=$NDK/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64
export CPU=arm
export PREFIX=$(pwd)/android/$CPU
export ADDI_CFLAGS="-marm"

./configure --target-os=linux \
--prefix=$PREFIX --arch=arm \
--enable-shared \
--disable-static \
--disable-yasm \
--disable-symver \
--enable-gpl \
--enable-ffmpeg \
--disable-ffplay \
--disable-ffprobe \
--disable-doc \
--disable-symver \
--cross-prefix=$TOOLCHAIN/bin/arm-linux-androideabi- \
--enable-cross-compile \
--sysroot=$SYSROOT \
--enable-shared \--enable-runtime-cpudetect \
--enable-gpl \
--enable-small \
--enable-cross-compile \
--extra-cflags="-Os -fpic $ADDI_CFLAGS" \
--extra-ldflags="$ADDI_LDFLAGS" \
$ADDITIONAL_CONFIGURE_FLAG
make clean
make
make install
