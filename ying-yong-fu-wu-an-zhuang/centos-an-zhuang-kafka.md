# Centos安装Kafka

**1.下载Kafka**

\# cd /opt/backup/kafka

\# wget [https://archive.apache.org/dist/kafka/2.8.0/kafka\_2.13-2.8.0.tgz](https://archive.apache.org/dist/kafka/2.8.0/kafka_2.13-2.8.0.tgz)

**2.安装Kafka**

\# tar -xzf kafka\_2.13-2.8.0.tgz

\# mv kafka\_2.13-2.8.0 /opt/soft/application

\# cd /opt/soft/application/kafka\_2.13-2.8.0

**3.编制开机启动项**

\# vim /usr/lib/systemd/system/zookeeper.service

> \[Unit]&#x20;
>
> Description=Zookeeper service&#x20;
>
> After=network.target
>
> \[Service]&#x20;
>
> Type=simple Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/soft/application/jdk1.8.0\_221/bin"&#x20;
>
> User=root&#x20;
>
> Group=root&#x20;
>
> ExecStart=/opt/soft/application/kafka\_2.13-2.8.0/bin/zookeeper-server-start.sh /opt/soft/application/kafka\_2.13-2.8.0/config/zookeeper.properties ExecStop=/opt/soft/application/kafka\_2.13-2.8.0/bin/zookeeper-server-stop.sh&#x20;
>
> Restart=on-failure
>
> \[Install]&#x20;
>
> WantedBy=multi-user.target

\# vim /usr/lib/systemd/system/kafka.service

> \[Unit]&#x20;
>
> Description=Apache Kafka Server&#x20;
>
> After=network.target zookper.service
>
> \[Service]&#x20;
>
> Type=simple Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/soft/application/jdk1.8.0\_221/bin"&#x20;
>
> User=root&#x20;
>
> Group=root&#x20;
>
> ExecStart=/opt/soft/application/kafka\_2.13-2.8.0/bin/kafka-server-start.sh /opt/soft/application/kafka\_2.13-2.8.0/config/server.properties&#x20;
>
> ExecStop=/opt/soft/application/kafka\_2.13-2.8.0/bin/kafka-server-stop.sh&#x20;
>
> Restart=on-failure
>
> \[Install]&#x20;
>
> WantedBy=multi-user.target

**4.刷新配置**

\# systemctl daemon-reload

**5.将zookeeper、kafka服务加入开机启动**

\# systemctl enable zookeeper

\# systemctl enable kafka

**6.使用systemctl启动/关闭/重启 zookeeper、kafka服务systemctl start/stop/restart zookeeper/kafka**

\# systemctl start zookeeper（将开启端口号：2181）

\# systemctl start kafka（将开启端口号：9092）

**7.查看状态**（netstat -lnpt |grep 9092）

\# systemctl status zookeeper

\# systemctl status kafka

**8.开启外网端口号Kafka9092**

1关闭本机防火墙

2登录到相应云主机，设置安全策略，增加入口规则



#### ######疑难问题解决：#####\#

**1.外网无法访问时，Connection to node 0 could not be established. Broker may not be available.解决**

/opt/soft/application/kafka\_2.13-2.8.0/config/server.properties配置文件修改

> advertised.listeners=PLAINTEXT://\[公网ip]:9092
