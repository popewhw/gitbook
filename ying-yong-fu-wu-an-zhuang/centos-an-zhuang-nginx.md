# Centos安装Nginx

## 一.nginx安装&#x20;

### 1.关闭防火墙&#x20;

systemctl stop firewalld&#x20;

systemctl disable firewalld&#x20;

setenforce 0&#x20;

### 2.上传安装包指opt目录下&#x20;

cd /opt&#x20;

rz -E&#x20;

nginx-1.12.2.tar.gz&#x20;

### 3.安装依赖包&#x20;

yum -y install pcre-devel zlib-devel gcc gcc-c++ make&#x20;

yum -y install openssl openssl-devel

### 4.创建运行用户、组&#x20;

useradd -M -s /sbin/nologin nginx&#x20;

### 5.编译安装&#x20;

{% code lineNumbers="true" %}
```bash
cd /opt 
tar zxvf nginx-1.12.0.tar.gz -C /opt/

cd nginx-1.12.0/
./configure --prefix=/opt/soft/application/nginx \
--with-http_stub_status_module \
--with-http_ssl_module \
--with-http_sub_module \
--with-http_auth_request_module \
--user=nginx \
--group=nginx
make && make install
ln -s /opt/soft/application/nginx/sbin/nginx /usr/local/sbin/ #让系统识别nginx的操作命令 
```
{% endcode %}

### 6.检查、启动、重启、停止nginx服务&#x20;

```bash
nginx -t								#检查配置文件是否配置正确
nginx									#启动		
cat /usr/local/nginx/logs/nginx.pid		   #先查看nginx的PID号
kill -3 <PID号>
kill -s QUIT <PID号>						 #停止
killall -3 nginx
killall -s QUIT nginx
 
kill -1 <PID号>						     #重载
kill -s HUP <PID号>
killall -1 nginx
killall -s HUP nginx					  #日志分隔，重新打开日志文件
kill -USR1 <PID号>						 #平滑升级
kill -USR2 <PID号>
```

### &#x20;7.添加Nginx系统服务&#x20;

```bash
vim /lib/systemd/system/nginx.service
[Unit]
Description=nginx
After=network.target
[Service]
Type=forking
PIDFile=/usr/local/nginx/logs/nginx.pid
ExecStart=/usr/local/nginx/sbin/nginx
ExecrReload=/bin/kill -s HUP $MAINPID
ExecrStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true
[Install]
WantedBy=multi-user.target
 
chmod 754 /lib/systemd/system/nginx.service		#赋权，除了root以外的用户都不能修改
systemctl start nginx.service
systemctl enable nginx.service
```

## 二、编制开机脚本

## 1.编辑脚本（vim /etc/int.d/nginx）

> \#!/bin/bash&#x20;
>
> \#&#x20;
>
> \# nginx - this script starts and stops the nginx daemon&#x20;
>
> \#&#x20;
>
> \# chkconfig: - 85 15&#x20;
>
> \# description: Nginx is an HTTP(S) server, HTTP(S) reverse &#x20;
>
> \# proxy and IMAP/POP3 proxy server&#x20;
>
> \# processname: nginx&#x20;
>
> \# config: /opt/xyjsoft/application/nginx/conf/nginx.conf&#x20;
>
> \# pidfile: /opt/xyjsoft/application/nginx/logs/nginx.pid
>
>
>
> \# Source function library.
>
> &#x20;. /etc/rc.d/init.d/functions
>
> \# Source networking configuration.&#x20;
>
> . /etc/sysconfig/network
>
> \# Check that networking is up.
>
> &#x20;\[ "$NETWORKING" = "no" ] && exit 0
>
> nginx="/opt/xyjsoft/application/nginx/sbin/nginx"\
> prog=$(basename $nginx)\
> NGINX\_CONF\_FILE="/opt/xyjsoft/application/nginx/conf/nginx.conf"\
> lockfile=/var/lock/subsys/nginx
>
> start(){\
> &#x20;      \[ -x $nginx ] || exit 5\
> &#x20;      \[ -f $NGINX\_CONF\_FILE ] || exit 6\
> &#x20;      echo -n $"Starting $prog: "\
> &#x20;      daemon $nginx -c $NGINX\_CONF\_FILE\
> &#x20;      retval=$?\
> &#x20;      echo\
> &#x20;      \[ $retval -eq 0 ] && touch $lockfile\
> &#x20;      return $retval\
> }
>
> stop() {\
> &#x20;       echo -n $"Stopping $prog: "\
> &#x20;       killproc $prog -QUIT\
> &#x20;       retval=$?\
> &#x20;       echo\
> &#x20;       \[ $retval -eq 0 ] && rm -f $lockfile\
> &#x20;       return $retval\
> }
>
> restart() {\
> &#x20;       configtest || return $?\
> &#x20;       stop\
> &#x20;       start\
> }
>
> reload() {\
> &#x20;        configtest || return $?\
> &#x20;        echo -n $"Reloading $prog: "\
> &#x20;        killproc $nginx -HUP\
> &#x20;        RETVAL=$?\
> &#x20;        echo\
> }
>
> force\_reload() {\
> &#x20;        restart\
> }
>
> configtest() {\
> &#x20;        $nginx -t -c $NGINX\_CONF\_FILE\
> }
>
> rh\_status() {\
> &#x20;         status $prog\
> }
>
> rh\_status\_q() {\
> &#x20;        rh\_status >/dev/null 2>&1\
> }
>
> case "$1" in\
> &#x20;        start)\
> &#x20;        rh\_status\_q && exit 0\
> &#x20;        start\
> &#x20;        ;;
>
> &#x20;        stop)\
> &#x20;        rh\_status\_q || exit 0\
> &#x20;        stop\
> &#x20;         ;;\
> &#x20;         restart|configtest)\
> &#x20;         restart\
> &#x20;          ;;\
> &#x20;          reload)\
> &#x20;          rh\_status\_q || exit 7\
> &#x20;          reload\
> &#x20;          ;;\
> &#x20;         force-reload)\
> &#x20;         force\_reload\
> &#x20;         ;;\
> &#x20;         status)\
> &#x20;         rh\_status\
> &#x20;         ;;\
> &#x20;         condrestart|try-restart)\
> &#x20;         rh\_status\_q || exit 0\
> &#x20;         ;;\
> &#x20;         \*)\
> &#x20;         echo $"Usage: $0 {start|stop|status|restart|condrestart|try-restart|reload|force-reload|configtest}"\
> &#x20;         exit 2\
> &#x20;         ;;\
> esac

## 2.脚本加权限和加入开机启动项

&#x20;       chmod +x nginx

&#x20;       chkconfig --add nginx

&#x20;       chkconfig nginx on

&#x20;       chkconfig --list on

## 三、配置参数疑问点解答

1、root和alias

root：root指定的目录是上级目录，path匹配的整个路径会追加，即root+path；

alias：alias指定的目录必须带/，path匹配后面的内容会在alias指定的目录下查找，即alias+匹配到path路径后面的部分。

例：

location /www/ {

root /home/data;

}

访问路径：http://www.abc.com/www/a.html，实际上是访问/home/data/www/a.html。

location /www/ {

alias /home/data;

}

访问路径：http://www.abc.com/www/a.html，实际上是访问/home/data/a.html。

2、proxy\_pass的斜杠问题

1）path没有斜杠

location /api1 { proxy\_pass http://localhost:8080; }

\# http://localhost/api1/xxx -> http://localhost:8080/api1/xxx

location /api2 { proxy\_pass http://localhost:8080/; }

\# http://localhost/api2/xxx -> http://localhost:8080/xxx

location /api5 { proxy\_pass http://localhost:8080/haha; }

\# http://localhost/api5/xxx -> http://localhost:8080/haha/xxx，请注意这里的这里的双斜线。

2）path有斜杠

location /api1/ { proxy\_pass http://localhost:8080; }

\# http://localhost/api1/xxx -> http://localhost:8080/api1/xxx

location /api2/ { proxy\_pass http://localhost:8080/; }

\# http://localhost/api2/xxx -> http://localhost:8080/xxx

location /api5/ { proxy\_pass http://localhost:8080/haha; }

\# http://localhost/api5/xxx -> http://localhost:8080/hahaxxx，请注意这里的haha和xxx之间没有斜杠。

3）index 选项

index后面可以跟多个设置，如果访问的时候没有指定具体访问的资源，则会依次进行查找，找到第一个为止。

举例：

location / {\
root /usr/local/nginx/html;\
index index.html index.htm;\
}\
访问该location的时候，可以通过 http://ip:port/，地址后面如果不添加任何内容，\
则默认依次访问index.html和index.htm，找到第一个来进行返回

4\) proxy\_set\_header Host

1.不设置 proxy\_set\_header Host 时，浏览器直接访问 [nginx](https://so.csdn.net/so/search?q=nginx\&spm=1001.2101.3001.7020)，获取到的 Host 是 proxy\_pass 后面的值，即 $proxy\_host 的值

![](<../.gitbook/assets/image (13).png>)

结果如下：`返回proxy_pass 后面的值`

&#x20;![](<../.gitbook/assets/image (20).png>)

2.设置proxy\_set\_header Host $host

![](<../.gitbook/assets/image (12).png>)

&#x20;结果如下：`不再是 proxy_pass代理的ip地址了, 不包含端口`

![](<../.gitbook/assets/image (34).png>)

3.设置proxy\_set\_header Host $http\_host

![](<../.gitbook/assets/image (41).png>)

&#x20;结果如下：`不再是 proxy_pass代理的ip地址了, 包含端口`

![](<../.gitbook/assets/image (60).png>)

总结：

1\. path有无斜杠无影响，主要看proxy\_pass有没有斜杠。proxy\_pass没有的话，proxy\_pass+path；有的话（包括端口和上下文都是一样的），proxy\_pass+匹配到path路径后面的部分。



