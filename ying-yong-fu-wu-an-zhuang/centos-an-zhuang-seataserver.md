# Centos安装seata-server

1.[下载seata](https://github.com/seata/seata/releases)

访问GitHub（[https://github.com/seata/seata/releases](https://github.com/seata/seata/releases)），下载指定版本（例如[https://github.com/seata/seata/releases/download/v1.4.2/seata-server-1.4.2.tar.gz](https://github.com/seata/seata/releases/download/v1.4.2/seata-server-1.4.2.tar.gz)）

2.上传到服务器指定位置并解压

```
tar -xvf seata-server-1.4.2.tar.gz
```

3.设置seata-server开机自启

```
vim /etc/init.d/seata-server
```

```
#!/bin/bash
#
# chkconfig: 345 63 37
# description: seata-server
# processname: seata-server
# 其中2345是默认启动级别，级别有0-6共7个级别
# 　　等级0表示：表示关机
# 　　等级1表示：单用户模式
# 　　等级2表示：无网络连接的多用户命令行模式
# 　　等级3表示：有网络连接的多用户命令行模式
# 　　等级4表示：不可用
# 　　等级5表示：带图形界面的多用户模式
# 　　等级6表示：重新启动
# 10是启动优先级，90是停止优先级，优先级范围是0－100，数字越大，优先级越低

SEATA_HOME=/opt/xyjsoft/application/seata/seata-server-1.4.2

case $1 in
  start)
    nohup sh $SEATA_HOME/bin/seata-server.sh -p 8091 > seata.out 2>&1 &
        echo $! > $SEATA_HOME/bin/seata.pid
    echo "seata is started"
    ;;
  stop)
    pid=`cat $SEATA_HOME/bin/seata.pid`
    kill -9 $pid
    echo "seata is stopped"
    ;;
  restart)
    pid=`cat $SEATA_HOME/bin/seata.pid`
    kill -9 $pid
    echo "seata is stopped"
    sleep 1
    nohup sh $SEATA_HOME/bin/seata-server.sh -p 8091 > seata.out 2>&1 &
        echo $! > $SEATA_HOME/bin/seata.pid
    echo "seata is started"
    ;;
  *)
    echo "start|stop|restart"
    ;;
esac
exit 0
                    
```

设置开机自启

```
chmod +x seata-server
chkconfig --add seata-server
chkconfig seata-server on 
chkconfig --list seata-server
```

3.配置seata-server，修改/seata-server-1.4.2/conf/registry.conf,修改eureka为注册中心

```
registry {
  # file 、nacos 、eureka、redis、zk、consul、etcd3、sofa
  type = "eureka"

  nacos {
    application = "seata-server"
    serverAddr = "127.0.0.1:8848"
    group = "SEATA_GROUP"
    namespace = ""
    cluster = "default"
    username = ""
    password = ""
  }
  eureka {
    serviceUrl = "http://127.0.0.1:7000/eureka"
    application = "default"
    weight = "1"
  }
  redis {
    serverAddr = "localhost:6379"
    db = 0
    password = ""
    cluster = "default"
    timeout = 0
  }
  zk {
    cluster = "default"
    serverAddr = "127.0.0.1:2181"
    sessionTimeout = 6000
    connectTimeout = 2000
    username = ""
    password = ""
  }
  consul {
    cluster = "default"
    serverAddr = "127.0.0.1:8500"
    aclToken = ""
  }
  etcd3 {
    cluster = "default"
    serverAddr = "http://localhost:2379"
  }
  sofa {
    serverAddr = "127.0.0.1:9603"
    application = "default"
    region = "DEFAULT_ZONE"
    datacenter = "DefaultDataCenter"
    cluster = "default"
    group = "SEATA_GROUP"
    addressWaitTime = "3000"
  }
  file {
    name = "file.conf"
  }
}

config {
  # file、nacos 、apollo、zk、consul、etcd3
  type = "file"

  nacos {
    serverAddr = "127.0.0.1:8848"
    namespace = ""
    group = "SEATA_GROUP"
    username = ""
    password = ""
    dataId = "seataServer.properties"
  }
  consul {
    serverAddr = "127.0.0.1:8500"
    aclToken = ""
  }
  apollo {
    appId = "seata-server"
    ## apolloConfigService will cover apolloMeta
    apolloMeta = "http://192.168.1.204:8801"
    apolloConfigService = "http://192.168.1.204:8080"
    namespace = "application"
    apolloAccesskeySecret = ""
    cluster = "seata"
  }
  zk {
    serverAddr = "127.0.0.1:2181"
    sessionTimeout = 6000
    connectTimeout = 2000
    username = ""
    password = ""
    nodePath = "/seata/seata.properties"
  }
  etcd3 {
    serverAddr = "http://localhost:2379"
  }
  file {
    name = "file.conf"
  }
}

```

4.启动

```
systemctl start seata-server
```

5.解决Centos有java环境，但seata-server还是报错java配置有问题，解决方法:

```
ln -s /home/xyjsoft/application/jdk8/bin/java /usr/bin/java
```
