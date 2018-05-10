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


安装Nginx时报错

./configure: error: the HTTP rewrite module requires the PCRE library.

安装pcre-devel解决问题
yum -y install pcre-devel

 

错误提示：./configure: error: the HTTP cache module requires md5 functions
 from OpenSSL library.   You can either disable the module by using
 --without-http-cache option, or install the OpenSSL library into the system,
 or build the OpenSSL library statically from the source with nginx by using
 --with-http_ssl_module --with-openssl=<path> options.

解决办法：

yum -y install openssl openssl-devel

./configure --prefix=/opt/nginx --user=nginx --group=nginx --with-http_ssl_module --with-http_gzip_static_module --with-http_stub_status_module --with-pcre --with-zlib --with-openssl --add-module/root/nginx-rtmp-module  

# A Nginx configuration file supporting RTMP  
user nginx;
worker_processes 2;
error_log logs/error.log;
#error_log logs/error.log notice;
#error_log logs/error.log info;
#pid  logs/nginx.pid;
events {
 use epoll;
 worker_connections 1024;
}
#切换自动推送(多 worker 直播流)模式。默认为 off
rtmp_auto_push on;
#当 worker 被干掉时设置自动推送连接超时时间。默认为 100 毫秒
rtmp_auto_push_reconnect 1s;
rtmp { 
 server { 
  listen 1935; 
   
  #直播流配置
  application myapp { 
   live on; 
  } 
  
  # hls切片
  application hls { 
   live on; 
   hls on; 
   hls_path /tmp/hls; 
  } 
  
  # 拉流
  application qiniu {
   live on;
   push rtmp://拉流地址;
  }
  
  # 转推
  application pull {
   live on;
   pull rtmp://转推地址;
  }
   
  # rtmp日志设置
  access_log logs/rtmp_access.log ;
 } 
}
http {
 include  mime.types;
 default_type application/octet-stream;
  
 log_format main '$remote_addr - $remote_user [$time_local] "$request" '
      '$status $body_bytes_sent "$http_referer" '
      '"$http_user_agent" "$http_x_forwarded_for"';
       
 access_log logs/access.log main;
  
 sendfile  on;
 #tcp_nopush  on;
 keepalive_timeout 65;
 gzip on;
  
 server {
  listen  80;
  server_name localhost;
  charset utf-8;
  access_log logs/host.access.log main;
   
  location /stat {
  rtmp_stat all;
   rtmp_stat_stylesheet stat.xsl;
  }
   
  location /stat.xsl {
   root /opt/software/nginx-rtmp-module/;
  }
   
  location / {
   root /opt/www/html;
   index index.html index.htm;
  }
   
  location /hls { 
   types { 
    application/vnd.apple.mpegurl m3u8; 
    video/mp2t ts; 
   } 
   root /tmp; 
   add_header Cache-Control no-cache; 
  } 
   
  #error_page 404    /404.html;
  # redirect server error pages to the static page /50x.html
  
  error_page 500 502 503 504 /50x.html;
  location = /50x.html {
   root html;
  }
 }
include vhosts/*.conf;
}


===  

Not good quality:
ffmpeg -i JiSuWoNiu.mp4 -acodec aac -strict experimental -ar 44100 -ac 2 -b:a 96k -b:v 800k -r 25 -s 768*326 -f flv rtmp://192.168.1.101/myapp/jswn

Good quality, with the -re parameter:
以本地文件为源，推流到NGINX：
ffmpeg -re -i JiSuWoNiu.mp4 -acodec aac -ar 44100 -ac 2 -b:a 96k -b:v 800k -r 25 -s 768*326 -f flv rtmp://192.168.1.101:1935/myapp/jswn
播放地址: VLC中打开串流：rtmp://192.168.1.101/myapp/jswn

推流到HLS：
ffmpeg -re -i JiSuWoNiu.mp4 -f flv rtmp://192.168.1.101:1935/hls/jswn
播放地址：http://192.168.1.101/hls/jswn.m3u8


本地文件推流到hls上：
ffmpeg -re -i JiSuWoNiu.mp4 -f flv rtmp://192.168.1.101:1935/hls/jswn
播放地址: http://192.168.1.101/hls/jswn.m3u8


使用ffmpeg推流到nginx
推一个本地的mp4到上面配置的myapp上：
ffmpeg -re -i /tmp/ffmpeg_test.mp4 -vcodec copy -acodec copy -f flv "rtmp://192.168.1.101:1935/myapp/test1"
流播放地址为(10.0.0.6是我本地的IP)：rtmp://10.0.0.6:1935/myapp/test1

推一个本地的mp4到hls上:
ffmpeg -re -i /tmp/JiSuWoNiu.mp4 -vcodec copy -acodec copy -f flv "rtmp://192.168.1.101:1935/hls/jswn"
流播放地址为： http://10.0.0.6/hls/jiswn.m3u8



