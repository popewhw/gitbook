# Centos安装turnserver-coturn

## 0.安装依赖环境

```
##ssl 需要yum安装
yum install openssl openssl-libs libevent libevent-devel
```

## 1.下载RPM

([https://pkgs.org/download/coturn](https://pkgs.org/download/coturn))

```
# wget https://download-ib01.fedoraproject.org/pub/epel/7/x86_64/Packages/c/coturn-4.5.2-6.el7.x86_64.rpm
```

## 2.安装RPM

```
# rpm -Uvh coturn-4.5.2-6.el7.x86_64.rpm
```

若出现安装依赖缺失，安装即可，如下

```
yum install hiredis
yum install perl-DBI
yum install perl-HTTP-Message
```

## 3.安装Coturn

```
# yum install coturn
```

安装后文件位置，如图

```
Files
Path
/etc/coturn/turnserver.conf
/etc/logrotate.d/coturn
/etc/pki/coturn/
/etc/pki/coturn/private/
/etc/pki/coturn/public/
/run/coturn/
/usr/bin/turnadmin
/usr/bin/turnserver
/usr/lib/systemd/system/coturn.service
/usr/lib/tmpfiles.d/coturn.conf
/usr/share/coturn/schema.mongo.sh
/usr/share/coturn/schema.sql
/usr/share/coturn/schema.stats.redis
/usr/share/coturn/schema.userdb.redis
/usr/share/coturn/testmongosetup.sh
/usr/share/coturn/testredisdbsetup.sh
/usr/share/coturn/testsqldbsetup.sql
/usr/share/doc/coturn/README.turnadmin
/usr/share/doc/coturn/README.turnserver
/usr/share/doc/coturn/etc/turnserver.conf
/usr/share/doc/coturn/scripts/oauth.sh
/usr/share/doc/coturn/scripts/pack.sh
/usr/share/doc/coturn/scripts/peer.sh
/usr/share/doc/coturn/scripts/readme.txt
/usr/share/doc/coturn/scripts/basic/dos_attack.sh
/usr/share/doc/coturn/scripts/basic/relay.sh
/usr/share/doc/coturn/scripts/basic/tcp_client.sh
/usr/share/doc/coturn/scripts/basic/tcp_client_c2c_tcp_relay.sh
/usr/share/doc/coturn/scripts/basic/udp_c2c_client.sh
/usr/share/doc/coturn/scripts/basic/udp_client.sh
/usr/share/doc/coturn/scripts/loadbalance/master_relay.sh
/usr/share/doc/coturn/scripts/loadbalance/slave_relay_1.sh
/usr/share/doc/coturn/scripts/loadbalance/slave_relay_2.sh
/usr/share/doc/coturn/scripts/loadbalance/tcp_c2c_tcp_relay.sh
/usr/share/doc/coturn/scripts/loadbalance/udp_c2c.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_dos_attack.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_dtls_client.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_dtls_client_cert.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_relay.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_relay_cert.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_sctp_client.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_tcp_client.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_tcp_client_c2c_tcp_relay.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_tls_client.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_tls_client_c2c_tcp_relay.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_tls_client_cert.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_udp_c2c.sh
/usr/share/doc/coturn/scripts/longtermsecure/secure_udp_client.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_mongo.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_mysql.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_mysql_ssl.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_psql.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_redis.sh
/usr/share/doc/coturn/scripts/longtermsecuredb/secure_relay_with_db_sqlite.sh
/usr/share/doc/coturn/scripts/mobile/mobile_dtls_client.sh
/usr/share/doc/coturn/scripts/mobile/mobile_relay.sh
/usr/share/doc/coturn/scripts/mobile/mobile_tcp_client.sh
/usr/share/doc/coturn/scripts/mobile/mobile_tls_client_c2c_tcp_relay.sh
/usr/share/doc/coturn/scripts/mobile/mobile_udp_client.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret_with_db_mongo.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret_with_db_mysql.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret_with_db_psql.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret_with_db_redis.sh
/usr/share/doc/coturn/scripts/restapi/secure_relay_secret_with_db_sqlite.sh
/usr/share/doc/coturn/scripts/restapi/secure_udp_client_with_secret.sh
/usr/share/doc/coturn/scripts/restapi/shared_secret_maintainer.pl
/usr/share/doc/coturn/scripts/selfloadbalance/secure_dos_attack.sh
/usr/share/doc/coturn/scripts/selfloadbalance/secure_relay.sh
/usr/share/licenses/coturn-4.5.2/LICENSE
/usr/share/man/man1/coturn.1.gz
/usr/share/man/man1/turnadmin.1.gz
/usr/share/man/man1/turnserver.1.gz
/var/lib/coturn/
/var/log/coturn/
```

## 4.开机自启

（因rpm安装已自动安装服务项和设置环境变量，直接开启服务项开机自启即可）

```
# systemctl enable coturn.service
```

## 5.  **openssl生成证书和添加coturn用户**

```
# openssl req -x509 -newkey rsa:2048 -keyout /etc/coturn/turn_server_pkey.pem -out /etc/coturn/turn_server_cert.pem -days 99999 -nodes  
```

```
# turnadmin -A -u xyjsoft -p 密码 -r [realm]
# turnadmin -k -u xyjsoft -p 密码 -r [realm]
# turnadmin  -L //小l查看普通用户  
xyjsoft[realm]  
```

## 6.修改配置文件(/etc/coturn/turnserver.conf)

```
log-file=/var/log/coturn/turnserver.log
simple-log
alt-listening-port=0
relay-device=eth0(内网网卡)
listening-ip=192.168.0.64(内网网卡ip)
listening-port=3478
tls-listening-port=5349
relay-ip=192.168.0.64(内网网卡ip)
external-ip=139.9.142.XXX(外网ip)
relay-threads=50
fingerprint
min-port=49152
max-port=65535
#user=xyjsoft:0x3d76e2a36e90d58bf60c92560420ca55
lt-cred-mech
user=xyjsoft:密码
realm=stun.xyjsoft.xxx(对应域名或随便填)
cert=/etc/coturn/turn_server_cert.pem
pkey=/etc/coturn/turn_server_pkey.pem
```

## 7.启动coturn

```
# systemctl start coturn  【开启】
# systemctl status coturn 【查看状态】
# lsof -i:3478 【查看端口开放即服务正常启动】
```

附言：

（1）若启动日志中出现无法打开日志，请先停止服务，删除“/var/log/coturn/turnserver.log”文件后，再次打开服务即可。（因为此时的turnserver.log的权限组是root/root，而rpm安装后服务是以用户组coturn运行的）

（2）若是云主机，首先关闭iptables和Firewall，然后开启云主机控制台上的安全策略中加入3478的tcp和udp端口。
