
```bash
[root@localhost ffmpeg-bundle]# pwd
/root/ffmpeg-bundle
[root@localhost ffmpeg-bundle]# ls -l
total 24540
drwxr-xr-x. 15 root root     4096 May  8 10:27 fdk-aac
drwx------. 18 1000 1000     4096 Apr 20 06:04 ffmpeg-4.0
-rw-r--r--.  1 root root 12997797 May  8 10:23 ffmpeg-4.0.tar.gz
-rw-r--r--.  1 root root  1524133 May  8 11:47 lame-3.100.tar.gz
-rw-r--r--.  1 root root   579853 May  8 11:48 libogg-1.3.3.tar.gz
-rw-r--r--.  1 root root  1638779 May  8 11:48 libvorbis-1.3.5.tar.gz
-rw-r--r--.  1 root root   969707 May  8 10:25 nasm-2.13.02.tar.bz2
-rw-r--r--.  1 root root  1011070 May  8 11:48 opus-1.2.1.tar.gz
dr-xr-x---. 11 1001  513     4096 May  6 07:53 x264
-rw-r--r--.  1 root root  4886180 May  8 10:23 x264.tar.gz
-rw-r--r--.  1 root root  1492156 May  8 10:29 yasm-1.3.0.tar.gz
[root@localhost ffmpeg-bundle]#

## Topmost level directory for this build with the example content shown above.
TOP_BUILD_DIR=/tmp/ffmpeg_build

### All binaries and libraries will be generated and installed in this folder.
PREFIX=$TOP_BUILD_DIR/ffmpeg_build
BIN_DIR=$TOP_BUILD_DIR/bin
FFMPEG_SOURCE_DIR=$(pwd)
TOP_SOURCE_DIR=$(dirname $FFMPEG_SOURCE_DIR)

## NASM
cd $TOP_SOURCE_DIR/nasm-2.13.02
./autogen.sh
./configure --prefix="$PREFIX" --bindir="$BIN_DIR"
make
make install

## Yasm
cd $TOP_SOURCE_DIR/yasm-1.3.0
./configure --prefix="$PREFIX" --bindir="$BIN_DIR"
make
make install

## libx264
cd $TOP_SOURCE_DIR/x264
PKG_CONFIG_PATH="$PREFIX/lib/pkgconfig" 
#-- Before run the below configure command, put the path to nasm into the env variable PATH.(BIN_DIR)
./configure --prefix="$PREFIX" --bindir="$BIN_DIR" --enable-static --enable-shared
make
make install

## libfdk_aac
cd $TOP_SOURCE_DIR/fdk-aac
autoreconf -fiv
./configure --prefix="$PREFIX" --disable-shared
make
make install

## FFMPEG V4.0
cd $TOP_SOURCE_DIR/ffmpeg-4.0
PATH="$BIN_DIR/bin:$PATH"
PKG_CONFIG_PATH="$PREFIX/lib/pkgconfig" 
./configure \
  --prefix="$PREFIX" \
  --pkg-config-flags="--static" \
  --extra-cflags="-I$PREFIX/include" \
  --extra-ldflags="-L$PREFIX/lib" \
  --extra-libs=-lpthread \
  --extra-libs=-lm \
  --bindir="$BIN_DIR" \
  --enable-gpl \
  --enable-libfdk_aac \
  --enable-libx264 \
  --enable-nonfree
make
make install
hash -r

---------------
--enable-libfreetype \
  --enable-libmp3lame \
  --enable-libopus \
  --enable-libvorbis \
  --enable-libvpx \
  --enable-libx265 \
---------------


```