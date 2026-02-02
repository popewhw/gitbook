# Centos安装ElasticSearch和kibana

## Centos安装ElasticSearch

## 1.下载和安装

```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.15.2-linux-x86_64.tar.gz
tar -vvxf elasticsearch-7.15.2-linux-x86_64.tar.gz
```

## 2.启动

```
cd elasticsearch-7.15.2
./bin/elasticsearch -d -p pid

# （1）elasticsearch之can not run elasticsearch as root排错
# 解决方法：
# 1.创建es用户组及es用户
# groupadd es
# useradd es -g es
# passwd es
# 2.更改es文件夹及内部文件的所属用户组为es:es（在elasticsearch根目录执行此命令）
# chown -R es:es elasticsearch-7.15.2
# 3.切换到es用户再启动
# su es

#（2）elasticsearch警告Future versions of Elasticsearch will require Java 11; your Java version from [/opt/soft/application/jdk1.8.0_221/jre] does not meet this requirement. Consider switching to a distribution of Elasticsearch with a bundled JDK. If you are already using a distribution with a bundled JDK, ensure the JAVA_HOME environment variable is not set.
# 解决方法：
# vim /etc/profile
#
# 加入ES_JAVA_HOME，配置为自带jdk11
# export ES_JAVA_HOME=/opt/soft/application/elasticsearch-7.15.2/jdk
# 修改完毕后，执行命令，source /etc/profile,设置环境变量生效（注：此时只是对当前终端生效，若要永久生效，需要重启reboot）

# （3）elasticsearch默认只能本机访问，外网访问，需要修改config/elasticsearch.yml
#  network.host: 0.0.0.0

# （4）报错：max file descriptors [4096] for elasticsearch process is too low, increase to at least [65535]
# 解决办法：
# 编辑 /etc/security/limits.conf
# vi /etc/security/limits.conf,添加下面内容：
# * soft nofile   65535
# * hard nofile 131072
# * soft nproc  65535
# * hard nproc 65535
# 之后重新登录生效，使用ulimit -n命令校验。

# （5）报错：max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
# 解决办法：
# 在/etc/sysctl.conf文件最后添加一行
# vm.max_map_count=262144
# 执行/sbin/sysctl -p 立即生效
# 
# （6）报错：the default discovery settings are unsuitable for production use; at least one of [discovery.seed_hosts, discovery.seed_providers, cluster.initial_master_nodes] must be configured
# 解决方法：
# 修改elasticsearch.yml  找到discovery那一块，做如下修改
# cluster.initial_master_nodes: ["node-1","node-2"]修改为：cluster.initial_master_nodes: ["node-1"]
```

## 3.停止

```
pkill -F pid
```

## 4.开机脚本

(1) 编制开机脚本

```
vim /etc/init.d/elasticsearch
```

```
#!/bin/bash
#chkconfig: 345 63 37
#description: elasticsearch
#processname: elasticsearch

export ES_HOME=/usr/local/elasticsearch-7.0.0

case $1 in
        start)
                su es<<!
                cd $ES_HOME
                ./bin/elasticsearch -d -p pid
                exit
!
                echo "elasticsearch is started"
                ;;
        stop)
                pid=`cat $ES_HOME/pid`
                kill -9 $pid
                echo "elasticsearch is stopped"
                ;;
        restart)
                pid=`cat $ES_HOME/pid`
                kill -9 $pid
                echo "elasticsearch is stopped"
                sleep 1
                su es<<!
                cd $ES_HOME
                ./bin/elasticsearch -d -p pid
                exit
!
                echo "elasticsearch is started"
        ;;
    *)
        echo "start|stop|restart"
        ;;
esac
exit 0
```

(2)给脚本设置执行权限和加入开机服务项

```
cd /etc/init.d/
#设置执行权限
chomd +x elasticsearch
#设置开机启动
chkconfig --add elasticsearch
chkconfig elasticsearch on
chkconfig --list elasticsearch

#启动
systemctl start elasticsearch
#停止
systemctl stop elasticsearch
#重启
systemctl restart elasticsearch
```

## Centos安装kibana

### 1.下载

```
 wget https://artifacts.elastic.co/downloads/kibana/kibana-7.15.2-linux-x86_64.tar.gz ​ tar -xzvf kibana-7.15.2-linux-x86_64.tar.gz
```

### 2.修改配置文件/kibana-7.15.2-linux-x86\_64/config/kibana.yml

```
 server.port: 5601 server.host: "0.0.0.0" server.name: "Elasticsearch-Kibana" elasticsearch.hosts: ["http://localhost:9200"] # 设置为简体中文 i18n.locale: "zh-CN"
```

### 3.修改/kibana-7.15.2-linux-x86\_64用户为es

```
 chown -R es:es kibana-7.15.2-linux-x86_64
```

### 4.启动kibana

```
 ./bin/kibana -p pid
```

### 5.停止

```
 pkill -f pidfile
```

### 6.注册服务项

```
 vim /usr/lib/systemd/system/kibana.service
```

```
 [Unit] Description=kibana After=network.target ​ [Service] Type=simple User=elasticsearch ExecStart=/usr/local/kibana-7.10.1/bin/kibana PrivateTmp=true ​ [Install] WantedBy=multi-user.target
```

设置开机启动

```
 systemctl enable kibana.service
```

<br>
