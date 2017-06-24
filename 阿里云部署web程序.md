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
