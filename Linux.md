 内容来自网络，版权归原作者所有。(^_^)

# SSH
1. [CentOS 7 SSH使用证书登录](https://blog.csdn.net/long690276759/article/details/53535464)  
1. [Ssh 证书验证登录](https://www.cnblogs.com/alex-note/p/6844117.html)  
1. [HowTo: Configure Linux To Track and Log Failed Login Attempt Records](https://www.cyberciti.biz/tips/rhel-centos-fedora-linux-log-failed-login.html)  
1. [There were X failed login attempts since the last successful login](http://www.cnblogs.com/lizhaoxian/p/4860913.html)  
1. [Kickstart 全自动安装部署RHEL 7.0](https://www.linuxidc.com/Linux/2015-09/123312.htm)  
1. [kickstart配置文件详解和system-config-kickstart](https://blog.csdn.net/taiyang1987912/article/details/42176709)  
1. [Kickstart配置文件超详细解析](https://www.linuxidc.com/Linux/2017-08/146168.htm)  
1. [redhat用kickstart.cfg自动安装后,挂载ISO镜像并从中拷贝文件](https://blog.csdn.net/loveaborn/article/details/11321263)  



# My own practice
To make a file system on the usb stick using ext4:
```bash
mke2fs -t ext4 -L "eric_sdb1" -O ^has_journal /dev/sdb1
```
To check the file system information of a partition:
```bash
file -s /dev/sdb1
```
