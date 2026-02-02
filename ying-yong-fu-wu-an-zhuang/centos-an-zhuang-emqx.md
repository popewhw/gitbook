# Centos安装Emqx

## 0.下载EMQX开源版（EMQX Broker）

下载链接：[https://www.emqx.com/zh/downloads?product=broker](https://www.emqx.com/zh/downloads?product=broker)

**1. 下载** [**emqx-centos7-v4.0.13.zip**](https://www.emqx.com/zh/downloads/broker/4.0.13/emqx-centos7-v4.0.13.zip)**SHA256**

`wget https://www.emqx.com/zh/downloads/broker/4.0.13/emqx-centos7-v4.0.13.zip`

**2. 安装**

`unzip emqx-centos7-v4.0.13.zip`

**3. 配置端口**

配置TCP端口：修改emqx/etc/emqx.conf 中&#x20;

```
listener.tcp.external = 0.0.0.0:9002
```

配置Websocket端口：修改 emqx/etc/emqx.conf 中&#x20;

```
listener.ws.external = 8083
```

配置DashBoard端口：修改 emqx/etc/plugins/emqx\_dashboard.conf 中

```
dashboard.listener.http = 18083
```

**4. 运行**

`./bin/emqx start`

{% embed url="https://www.emqx.com/zh/downloads-and-install?os=Centos7&oslabel=CentOS+7&product=broker&version=4.0.13" %}

## 1.编制开机脚本（vim /etc/init.d/emqx）

```
#!/bin/sh
#
# emqx
#
# Startup script for emqx
#
# chkconfig: 2345 90 10
# description: emqx is mqtt broker.
#
# source function library
. /etc/rc.d/init.d/functions
 
export HOME=/root
 
start() {
    echo "starting emqx..."
    # 此处根据实际安装目录修改下面的路径
    cd /opt/xyjsoft/application/emqx && ./bin/emqx start
}
 
stop() {
    echo "stopping emqx..."
    # 此处根据实际安装目录修改下面的路径
    cd /opt/xyjsoft/application/emqx && ./bin/emqx stop
}
 
restart() {
    stop
    start
}
 
case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    restart)
        restart
        ;;
    *)
        echo $"Usage: $0 {start|stop}"
        RETVAL=2
esac

```

## 2.脚本加权限和加入开机启动项

&#x20;       chmod +x emqx

&#x20;       chkconfig --add emqx

&#x20;       chkconfig emqx on

&#x20;       chkconfig --list on
