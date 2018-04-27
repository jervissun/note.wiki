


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

===
#!/bin/bash  

## Install 32-bit compatible glibc package.
yum -y install glibc-devel.i686
yum -y install libstdc++-devel.i686

sed -i "s/HAVE_LLRINT 0/HAVE_LLRINT 1/g" config.h
sed -i "s/HAVE_LRINT 0/HAVE_LRINT 1/g" config.h
sed -i "s/HAVE_LRINTF 0/HAVE_LRINTF 1/g" config.h
sed -i "s/HAVE_ROUND 0/HAVE_ROUND 1/g" config.h
sed -i "s/HAVE_ROUNDF 0/HAVE_ROUNDF 1/g" config.h
sed -i "s/HAVE_HYPOT 0/HAVE_HYPOT 1/g" config.h
sed -i "s/HAVE_ERF 0/HAVE_ERF 1/g" config.h
sed -i "s/HAVE_CBRTF 0/HAVE_CBRTF 1/g" config.h


sed -i  's/HAVE_LRINT 0/HAVE_LRINT 1/g' config.h 
sed -i  's/HAVE_LRINTF 0/HAVE_LRINTF 1/g' config.h 
sed -i  's/HAVE_ROUND 0/HAVE_ROUND 1/g' config.h 
sed -i  's/HAVE_ROUNDF 0/HAVE_ROUNDF 1/g' config.h 
sed -i  's/HAVE_TRUNC 0/HAVE_TRUNC 1/g' config.h 
sed -i  's/HAVE_TRUNCF 0/HAVE_TRUNCF 1/g' config.h 
sed -i  's/HAVE_CBRT 0/HAVE_CBRT 1/g' config.h 
sed -i  's/HAVE_RINT 0/HAVE_RINT 1/g' config.h 


make clean  
export NDK=/root/android-ndk-r16b
export PATH=$NDK:$PATH
export SYSROOT=$NDK/platforms/android-27/arch-arm/  
export TOOLCHAIN=$NDK/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64  
export CPU=arm  
export PREFIX=$(pwd)/android/$CPU  
export ADDI_CFLAGS="-marm"  

## Avoid the .h file including error. (stdint.h, stdio.h)
export C_INCLUDE_PATH=/usr/include
export CPLUS_INCLUDE_PATH=/usr/include


./configure --target-os=linux \
  --prefix=$PREFIX \ --arch=arm \
  --enable-shared \
  --disable-static \
  --disable-yasm  \
  --disable-symver \
  --enable-gpl \ 
  --enable-ffmpeg \
  --disable-ffplay \ 
  --disable-ffprobe \
  --disable-ffserver \
  --disable-doc \ 
  --disable-symver \
  --cross-prefix=$TOOLCHAIN/bin/arm-linux-androideabi- \ 
  --enable-cross-compile  --sysroot=$SYSROOT  \
  --extra-cflags="-Os -fpic $ADDI_CFLAGS" \
  --extra-ldflags="$ADDI_LDFLAGS" \ 
  $ADDITIONAL_CONFIGURE_FLAG  

## Unknown options: --disable-ffserver 

./configure --target-os=linux --prefix=$PREFIX --arch=arm --enable-shared --disable-static --disable-yasm --disable-symver --enable-gpl --enable-ffmpeg --disable-ffplay --disable-ffprobe --disable-doc --disable-symver --cross-prefix=$TOOLCHAIN/bin/arm-linux-androideabi- --enable-cross-compile --sysroot=$SYSROOT --extra-cflags="-Os -fpic $ADDI_CFLAGS" --extra-ldflags="$ADDI_LDFLAGS" $ADDITIONAL_CONFIGURE_FLAG 


make clean  
make  
make install

# Error & Debug
[libavformat/cache.c:103:5: error: implicit declaration of function 'lseek64' [-Werror=implicit-function-declaration]](https://www.itstrike.cn/Question/7bdd5003-ff75-4e9e-8e08-481455a937f1.html)


