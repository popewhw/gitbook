# Centos安装MinIO服务器

## 一、安装MinIO

**1.创建minio安装相关目录**

\# mkdir /opt/xyjsoft/application/minio

\# mkdir /opt/xyjsoft/application/minio/bin （应用程序minio的存储目录）

\# mkdir /opt/xyjsoft/application/minio/etc （配置文件存放目录）

\# mkdir /opt/xyjsoft/application/minio/data （图片存储文件目录）

**2. 创建minio运行用户**

\# groupadd -g 2021 minio （创建用户组）

\# useradd -r -u 2021 -g 2021 -c "Minio User" -s /sbin/nologin minio （创建用户）

\# id minio （测试用户是否新建成功）

\# cat /etc/passwd （测试用户组和用户是否新建成功）

**3.下载minio的二进制文件**

\# cd /opt/xyjsoft/application/minio/bin （第一步中创建的minio应用程序存储目录）

\# wget [http://dl.minio.org.cn/server/minio/release/linux-amd64/minio](http://dl.minio.org.cn/server/minio/release/linux-amd64/minio)

\# chmod +x minio

**4.创建minio配置文件**

\# vim /opt/xyjsoft/application/minio/etc/minio.conf

### ###################################################\#

MINIO\_VOLUMES="/opt/xyjsoft/application/minio/data"

MINIO\_OPTS="-C /opt/xyjsoft/application/minio/etc --address 192.168.0.224:9000"

### ###################################################\#

**5.创建服务项**

\# vim /etc/systemd/system/minio.service

\######################################################################

\[Unit]

Description=MinIO

Documentation=[https://docs.min.io](https://docs.min.io)

Wants=network-online.target

After=network-online.target

AssertFileIsExecutable=/opt/xyjsoft/application/minio/bin/minio

\[Service]

\# User and group

User=minio

Group=minio

EnvironmentFile=/opt/xyjsoft/application/minio/etc/minio.conf

ExecStart=/opt/xyjsoft/application/minio/bin/minio server $MINIO\_OPTS $MINIO\_VOLUMES

\#Let systemd restart this service always

Restart=always

\# Specifies the maximum file descriptor number that can be opened by this process

LimitNOFILE=65536

\# Disable timeout logic and wait until process is stopped

TimeoutStopSec=infinity

SendSIGKILL=no

\[Install]

WantedBy=multi-user.target

### #################################################################\#

**5. 更改文件、目录属主属组**

\# chown -R minio:minio /opt/xyjsoft/application/minio

**6.启动服务**

\# systemctl daemon-reload

\# systemctl enable minio.service （设置开机自启）

\# systemctl start minio.service （开启程序）

\# systemctl status minio.service （验证查看程序状态）

**7.设置防火墙（最好关闭防火墙）**

\# firewall-cmd --zone=public --add-port=900&#x30;**/tcp** --permanent

\# firewall-cmd --reload

\# sudo systemctl stop firewalld （关闭防火墙）

\# sudo systemctl status firewalld（查看防火墙状态）

**8.访问minio，访问前如果是云主机，请先到云服务器对应厂商控制台安全组的组策略入口规则中加入开启的端口9000**

[http://192.168.0.224:9000/](http://192.168.0.224:9000/)

**access\_key**：minioadmin

**secret\_key**：minioadmin

**9.获取AccessKey和SecretKey**

\# cat /opt/xyjsoft/application/minio/data/.minio.sys/config/config.json

10.修改默认的**AccessKey和SecretKey**&#x20;

vim /opt/xyjsoft/application/minio/data/.minio.sys/config/config.json，修改其中的`access_key` 和 `secret_key值，然后重启minio服务即可。`

## 二、MC设置永久访问桶(公有通)

1.下载 minio客户端：**mc**

```
wget http://dl.minio.org.cn/client/mc/release/linux-amd64/mc
chmod +x mc
```

**2.**&#x5C06;mc 连接到你的minio服务器

```
alias mc="./mc"
mc config host add minio http://ip:9000 minio服务器用户名 minio服务器密码 --api S3v4
```



如果执行上述步骤没有报错信息，会有成功的信息显示

```
Added `minio` successfully.
```

3.设置永久访问桶

执行命令：

```
mc policy set public minio/桶名
```

这个桶名就是你要设置永久链接的桶名，成功会有提示：

```
Access permission for `minio/桶名` is set to `public`
```

4.最终目的 但是问题来了，我们的目的是希望minioclient api生成的链接能永久访问：

String url = client.presignedGetObject(bucketName, objectName, expires); 1 虽然我们把桶设置了public，但此时通过api生成的访问链接还是有过期时间的，取决于expires的设置，最大7天

所以我们需要把api生成的链接进行改造：

[http://ip:9000/test/timg.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256\&X-Amz-Credential=minioadmin%2F20201110%2F%2Fs3%2Faws4\_request\&X-Amz-Date=20201110T154002Z\&X-Amz-Expires=432000\&X-Amz-SignedHeaders=host\&X-Amz-Signature=925543f3a113f52362c5160ed7aa1cdf2c22d9104724d1153278592a1bae86a5](http://ip:9000/test/timg.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256\&X-Amz-Credential=minioadmin%2F20201110%2F%2Fs3%2Faws4_request\&X-Amz-Date=20201110T154002Z\&X-Amz-Expires=432000\&X-Amz-SignedHeaders=host\&X-Amz-Signature=925543f3a113f52362c5160ed7aa1cdf2c22d9104724d1153278592a1bae86a5)&#x20;

1 把生成的链接通过?切割，得到前面的部分，就是可访问的永久链接。&#x20;

## 参考文章：

## 1.[https://blog.csdn.net/michaelwoshi/article/details/95815353](https://blog.csdn.net/michaelwoshi/article/details/95815353)

## 2.[https://blog.csdn.net/instanceof\_zjl/article/details/109601131?utm\_medium=distribute.pc\_relevant.none-task-blog-2\~default\~BlogCommendFromMachineLearnPai2\~default-1.no\_search\_link\&depth\_1-utm\_source=distribute.pc\_relevant.none-task-blog-2\~default\~BlogCommendFromMachineLearnPai2\~default-1.no\_search\_link](https://blog.csdn.net/instanceof_zjl/article/details/109601131?utm_medium=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromMachineLearnPai2~default-1.no_search_link\&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2~default~BlogCommendFromMachineLearnPai2~default-1.no_search_link)

## 3.[http://docs.minio.org.cn/docs/master/minio-client-complete-guide](http://docs.minio.org.cn/docs/master/minio-client-complete-guide)
