安装tomcat java 帮助文档地址：
https://help.aliyun.com/document_detail/52806.html?spm=5176.product25365.3.3.ufEoDb

因为帮助文档中操作系统版本是 CentOS 7.3， 而申请的服务器默认版本是6.8， 所以停止实例，做了一个更换系统的操作。牵扯到 
systemctl 这个linux命令。

基本用法如下：

https://linux.cn/article-5926-1.html

重要命令：
查看systemd 版本
systemctl --version
systemd-analyze blame 分析各个进程启动所需要的时间
systemctl is-enabled crond.service
systemctl status firewalld.serivce
stop start ...

tar命令详解：
http://man.linuxde.net/tar

把指定的文件解压到指定目录
tar xzf jdk-8u121-linux-x64.tar.gz -C /usr/java

source命令也称为“点命令”，也就是一个点符号（.）。source命令通常用于重新执行刚修改的初始化文件，使之立即生效，而不必注销并重新登录。
用法： 

source filename 或 . filename
例如  source /etc/profile

本来打算在tomcat下启动一个web应用
后来了解到了spring-boot， spring-boot内嵌tomcat， 开发部署简单很多，决定不安装tomcat，直接部署一个spring-boot程序。
从git上下载打包。 所以需要安装 git maven

git maven部署完毕，但是问题是maven依赖的pom在阿里的环境和外界环境不一致。
折中方案是在本机打包成war包后，上传到服务器，用java -jar命令运行。
java -jar命令运行后，过一段时间java进程小时。 网上查询得知用 nohup java -jar命令运行。 避免类似问题。


