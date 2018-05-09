[Linux---nginx+ffmpeg搭建流媒体服务器](Linux---nginx+ffmpeg搭建流媒体服务器)  
[使用nginx+nginx-rtmp-module+ffmpeg搭建流媒体服务器笔记（一）](https://blog.csdn.net/xdwyyan/article/details/43198985)
[nginx+ffmpeg搭建流媒体服务器](https://blog.csdn.net/ygm_linux/article/details/49978119)  
[使用FFMPEG和FFSERVER来搭建流媒体服务器](https://blog.csdn.net/hk627989388/article/details/53838533)  
[手把手教你搭建Nginx-rtmp流媒体服务器+使用ffmpeg推流](https://www.jianshu.com/p/06c2025edcd3)  

=======  
[利用nginx与ffmpeg搭建流媒体服务器过程详解](http://www.jb51.net/article/107405.htm)  

### 安装Nginx
这里采用了编译安装的方式，需要注意的是：一定要添加nginx-rtmp-module模块  
git clone https://github.com/arut/nginx-rtmp-module.git  
编译的时候添加nginx-rtmp-module模块:
--add-module=path_of_/nginx-rtmp-module  
#### nginx编译参数
 ./configure --prefix=/opt/nginx --user=nginx --group=nginx --with-http_ssl_module --with-http_gzip_static_module --with-http_stub_status_module --with-pcre=/opt/software/pcre-8.35 --with-zlib=/opt/software/zlib-1.2.8 --with-openssl=/opt/software/openssl-1.0.1i --add-module=/opt/software/nginx-1.8.1/modules/nginx-rtmp-module  

./configure --prefix=/opt/nginx --user=nginx --group=nginx --with-http_ssl_module --with-http_gzip_static_module --with-http_stub_status_module --with-pcre --with-zlib --with-openssl --add-module/root/nginx-rtmp-module  





