# Centos安装phpMyadmin

## 1.安装apache和phpmyadmin&#x20;

```
yum install httpd
yum install phpmyadmin php-mcrypt
```

## 2.修改apache默认端口

```
vim /etc/httpd/conf/httpd.conf
```

```
// 修改监听端口
#Listen 12.34.56.78:80 
Listen 80
```

## 3.在CentOS 7上配置phpMyAdmin

默认情况下，CentOS 7上的phpMyAdmin只允许从回环地址(127.0.0.1)访问。为了能远程连接，你需要改动它的配置。

用文本编辑器打开phpMyAdmin的配置文件(路径：/etc/httpd/conf.d/phpMyAdmin.conf)，找出并注释掉带有"Require ip XXXX"字样的代码行。会有四处这样的代码行，用"Require all granted"取而代之。重新改动过的配置文件如下所示。

```
$ sudo vi /etc/httpd/conf.d/phpMyAdmin.conf 
 
. . . . .
<Directory /usr/share/phpMyAdmin/>
  AddDefaultCharset UTF-8
  
  <IfModule mod_authz_core.c>
   # Apache 2.4
   <RequireAny>
    #Require ip 127.0.0.1
    #Require ip ::1
    Require all granted
   </RequireAny>
  </IfModule>
  <IfModule !mod_authz_core.c>
   # Apache 2.2
   Order Deny,Allow
   Deny from All
   Allow from 127.0.0.1
   Allow from ::1
  </IfModule>
</Directory>
  
<Directory /usr/share/phpMyAdmin/setup/>
  <IfModule mod_authz_core.c>
   # Apache 2.4
   <RequireAny>
    #Require ip 127.0.0.1
    #Require ip ::1
    Require all granted
   </RequireAny>
  </IfModule>
  <IfModule !mod_authz_core.c>
   # Apache 2.2
   Order Deny,Allow
   Deny from All
   Allow from 127.0.0.1
   Allow from ::1
  </IfModule>
</Directory>
. . . . .

```

## 4.启动apache

```
systemctl start httpd
```

## 5.修改phpMyadmin配置，以防出现无法登陆

```
vim /usr/share/phpMyAdmin/libraries/config.default.php
```
