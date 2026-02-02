# Centos常用命令

## 1.关闭Iptables防火墙

> （1）永久关闭Iptables防火墙：
>
> &#x20;            chkconfig iptables off
>
> （2）立即关闭Iptables防火墙：
>
> &#x20;           service iptables stop

## 2.关闭firewall防火墙

> （1）禁止firewall开机启动:
>
> &#x20;           systemctl disable firewalld.service
>
> （2）关闭firewall：
>
> &#x20;           systemctl stop firewalld.service

## 3.查看指定端口占用情况

> &#x20;netstat -lnpt |grep XXX（端口号）
>
> 或
>
> lsof -i:端口号

## 4.防火墙开启时添加开放端口

```
#查询端口是否开放: 
firewall-cmd --query-port=80/tcp

#开放80端口:
firewall-cmd --permanent --add-port=80/tcp

#移除端口:
firewall-cmd --permanent --remove-port=8080/tcp

#查看开放了那些端口:
firewall-cmd --list-ports

#重启防火墙(修改配置后要重启防火墙):
firewall-cmd --reload
```

&#x20;
