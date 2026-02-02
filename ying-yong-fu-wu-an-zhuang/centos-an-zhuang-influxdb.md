# Centos安装InfluxDb

## 前言

InfluxDb已发布2.0（OSS），其中查询语法由sql转为flux，且加入了oss存储的相关概念【bucket】和token验证；鉴于2.0中查询语法的不熟悉，本篇主要描述1.x的安装和使用。

1.YUM安装

```
# wget https://repos.influxdata.com/centos/7Server/x86_64/stable/influxdb-1.8.6.x86_64.rpm
# sudo yum localinstall influxdb-1.8.6.x86_64.rpm
```

2.更改默认的数据库目录

```
# mkdir /opt/soft/application/influxdb
# sudo chown influxdb:influxdb influxdb
# vim /etc/influxdb/influxdb.conf
```

编辑influxdb.conf文件，如下

```
[meta] 
dir = "/opt/soft/application/influxdb/meta" 

[data] 
dir = "/opt/soft/application/influxdb/data" 
wal-dir = "/opt/soft/application/influxdb/wal" 
```

3.InfluxDB添加用户认证步骤

* [InfluxDB添加用户认证步骤](https://blog.csdn.net/yannanxiu/article/details/88284107#InfluxDB_1)
*
  * [一、首先创建一个admin用户](https://blog.csdn.net/yannanxiu/article/details/88284107#admin_4)
  * [二、默认情况下，认证在配置文件是禁用的](https://blog.csdn.net/yannanxiu/article/details/88284107#_22)
  * [三、重启进程](https://blog.csdn.net/yannanxiu/article/details/88284107#_43)

(1)InfluxDBStudio连接InfluxDb（ip+端口8086）；

![InfluxDBStudio连接InfluxDb](<../.gitbook/assets/image (39).png>)

(2)创建一个admin用户

```
influx 

# 显示用户
SHOW USERS

# 创建用户
CREATE USER "username" WITH PASSWORD 'password'

# 赋予用户管理员权限
GRANT ALL PRIVILEGES TO username

# 创建管理员权限的用户
CREATE USER <username> WITH PASSWORD '<password>' WITH ALL PRIVILEGES

# 修改用户密码
SET PASSWORD FOR username = 'password'

# 撤消权限
REVOKE ALL ON mydb FROM username

# 查看权限
SHOW GRANTS FOR username

# 删除用户
DROP USER "username"
```

或

![](<../.gitbook/assets/image (31).png>)

（3）修改InfluxDb认证配置文件（默认 认证是禁用的）

```
vim /etc/influxdb/influxdb.conf
```

```
[http]
auth-enabled = true
```

(4)重启进程

```
systemctl stop influxdb
systemctl start influxdb
```

(5)重新连接数据库时用密码登陆

```
influx -username 用户名 -password 密码
```
