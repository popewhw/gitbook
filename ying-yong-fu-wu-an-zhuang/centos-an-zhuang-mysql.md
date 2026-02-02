# Centos安装MySQL

## 1.下载MySQL5.7

```
wget https://cdn.mysql.com//Downloads/MySQL-5.7/mysql-5.7.42-linux-glibc2.12-x86_64.tar.gz
```

## **2.检查系统是否安装过MySQL用户组，没有就创建**

* ### **检查mysql 用户组是否存在**

```
cat /etc/group | grep mysql
cat /etc/passwd |grep mysql
```

* ### **创建mysql 用户组和用户**

```
groupadd mysql
useradd -r -g mysql mysql
```

## 3.**卸载CentOS7系统自带的数据库**

* ### **查看系统自带的Mariadb**

```
rpm -qa|grep mariadb
```

* ### **卸载系统自带的Mariadb**

```
rpm -e --nodeps mariadb-libs-5.5.68-1.el7.x86_64
```

&#x20;   **此时再执行查询就没有这个数据库了。**

&#x20;&#x20;

* ### **删除etc目录下的my.cnf ，后面再重新建。**

&#x20;    **这里的etc目录在根目录下面。**

```
rm /etc/my.cnf
```

## 4.安装mysql

* **解压安装mysql安装包到目录下**

```
tar -zxvf mysql-5.7.36-linux-glibc2.12-x86_64.tar.gz
```

* ### **修改mysql-5.7.36-linux-glibc2.12-x86\_64名称为mysql5.7**

```
mv mysql-5.7.36-linux-glibc2.12-x86_64 mysql5.7
```

* ### **更改mysql5.7 目录下所有文件夹所属的用户组、用户以及权限**

```
chown -R mysql:mysql /usr/software/mysql5.7
chmod -R 755 /usr/software/mysql5.7
```

*   ### **进入/usr/software/mysql5.7/bin/目录，编译安装并初始化mysql,务必记住数据库管理员临时密码。在最后一行。**



    ```
    ./mysqld --initialize --user=mysql --datadir=/usr/software/mysql5.7/data --basedir=/usr/software/mysql5.7
    ```



    * ### **编写etc目录下的my.cnf 配置文件，并添加配置**

    &#x20;**上面将my.cnf删除了，这里也可以新建一个然后进入。**

    ```
    vim /etc/my.cnf
    ```



```
[mysqld]
bind-address=0.0.0.0
port=3306
user=mysql
basedir=/home/mysql/mysql
datadir=/home/mysql/mysql/data
socket=/tmp/mysql.sock
max_connections=512
log-error=/home/mysql/mysql/log/mysql.err
pid-file=/home/mysql/mysql/run/mysql.pid
#character config
character_set_server=utf8mb4
explicit_defaults_for_timestamp=true
lower_case_table_names=1
max_allowed_packet=67108864
sql-mode = NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
# Settings user and group are ignored when systemd is used.
# If you need to run mysqld under a different user or group,
# customize your systemd unit file for mariadb according to the
# instructions in http://fedoraproject.org/wiki/Systemd

[mysqld_safe]
#log-error=/var/log/mariadb/mariadb.log
#pid-file=/var/run/mariadb/mariadb.pid

```

<br>

* ### **授予my.cnf 配置文件775权限，如下：**

```
chmod -R 775 /etc/my.cnf
```

* ### **修改/usr/software/mysql5.7/support-files/目录下的mysql.server文件，如下图中5个位置的/usr/local/mysql全部修改成/usr/software/mysql5.7。**
*   ### **因为没有安装在默认的/usr/local/mysq目录下，所以需要修改成自己安装的路径。**





    <figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>



    * ### **启动mysql 服务器**

    **1、查询服务**

    ```
    ps -ef|grep mysql
    ps -ef|grep mysqld
    ```



    <figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>



    * ### **添加软连接，并重启mysql 服务**

    ```
    ln -s /usr/software/mysql5.7/support-files/mysql.server /etc/init.d/mysql
    ln -s /usr/software/mysql5.7/bin/mysql /usr/bin/mysql
    service mysql restart
    ```



    * ### **登录mysql ，密码就是初始化时生成的临时密码**

    ```
     mysql -u root -p
    ```



    * ### **修改初始密码为自己的密码**

    ```
    set password for root@localhost = password('xxxxxxx');
    ```



    * ### **开放远程连接**

    ```
    use mysql;
    update user set user.Host='%' where user.User='root';
    flush privileges;
    ```



    * ### **设置开机自启**

    ```

    cp /usr/software/mysql5.7/support-files/mysql.server /etc/init.d/mysqld
    chmod +x /etc/init.d/mysqld
    chkconfig --add mysqld
    chkconfig mysqld on
    systemctl status mysql
    ```



    * ### **开放3306端口，测试本地客户端是否连接成功**

    ```
    打开3306端口
    firewall-cmd --zone=public --add-port=3306/tcp --permanent
    配置立即生效
    firewall-cmd --reload
    ```

## 5.安装问题

如题，Centos下的MySQL配置过 /etc/my.cnf 后， service mysqld start 启动时抛： Starting MySQL.2018-06-25T01:34:24.931194Z mysqld\_safe error: log-error set to '/usr/local/mysql/logs/mysqld.log', however file don't exists. Create writable for user 'mysql'.

解决方法:

\[root@aerchi.com \~]# cd /usr/local/mysql

\[root@aerchi.com mysql]# mkdir logs

\[root@aerchi.com mysql]# echo "" > /usr/local/mysql/logs/mysqld.log \[root@aerchi.com mysql]# chown -R mysql:mysql /usr/local/mysql/logs/mysqld.log \[root@aerchi.com mysql]# service mysqld start
