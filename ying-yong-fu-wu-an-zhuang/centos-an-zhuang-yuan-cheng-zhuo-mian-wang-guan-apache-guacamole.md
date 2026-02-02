---
description: Apache guacamole远程桌面堡垒机
---

# Centos安装远程桌面网关Apache guacamole

## 1. guacamole-server安装

guacamole-server，提供guacd代理和相关库。

guacamole-server包含Guacamole连接到远程桌面所需的所有本机服务器端组件。它提供了一个通用的C库， libguac，所有其他本机组件都依赖它，以及每个支持的协议的单独库，以及guacam，Guacamole的核心。

guacd是在Guacamole服务器上运行的代理守护程序，接受通过Guacamole Web应用程序进行隧道传输的用户连接，然后代表他们连接到远程桌面。构建guacd 会创建一个可执行文件guacd，可以手动运行，或者，如果您愿意，可以在计算机启动时自动运行。

### 1.1 安装所需依赖

* libguac使用Cairo进行图形渲染。如果没有安装Cairo，鳄梨酱就无法运作。
* libguac使用libjpeg-turbo来提供JPEG支持
* libgung使用libpng来编写PNG图像
* libguac使用OSSP UUID为每个Guacamole连接分配唯一ID。

```
yum install cairo-devel libjpeg-turbo-devel libjpeg-devel libpng-devel uuid-devel wget gcc gcc-c++
```

**可选安装**

Guacamole的可选依赖项决定了guacamole-server的哪些部分 将被构建。这包括对各种远程桌面协议的支持，以及这些协议的任何其他功能：

* VNC支持取决于libvncclient库，它是libVNCServer的一部分。\
  pulseaudio 提供VNC的实验性音频功能

```undefined
yum -y install crypt*
yum install libvncserver-devel pulseaudio-libs-devel 
```

* RDP支持取决于最新版本的FreeRDP（1.0或更高版本，但请不要使用git的非发行版本）。

```undefined
yum install freerdp-devel
```

* SSH支持依赖于\
  libssh2 SSH支持。\
  OpenSSL 提供对SSL和TLS的支持。\
  Pango 一种字体渲染和文本布局库，由Guacamole的内置终端仿真器使用。

```undefined
yum install libssh2-devel openssl-devel pango-devel
```

* Telnet依赖于libtelnet和 Pango。（libtelnet-devel不在CentOS7官方yum源内，可先安装epel-release源)

```undefined
yum install epel-release
yum install libtelnet-devel pango-devel
```

* guacenc（将屏幕录制转换为视频）实用程序 依赖于FFmpeg，并且仅在安装了FFmpeg提供的libavcodec，libavutil和 libswscale库时才构建 。(ffmpeg-devel不在CentOS7官方yum源内，可先安装DEXTOP源) 不需要屏幕录制功能时，可不安装。

```ruby
rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-1.el7.nux.noarch.rpm
yum install ffmpeg-devel

```

* libvorbis支持Ogg Vorbis - 一种免费且开放的声音压缩标准。如果安装了libguac，将支持Ogg Vorbis，支持音频的协议将尽可能使用Ogg Vorbis压缩。否则，声音将仅编码为WAV（未压缩），并且仅在您的浏览器也支持WAV时才可用。

```undefined
yum install libvorbis-devel
```

libgubp由libgub用于编写WebP图像。尽管Guacamole协议并未强制支持WebP，但如果浏览器和libguac都支持WebP图像，则会使用WebP图像。

```undefined
yum install libwebp-devel
```

为了体验完整功能，以上全部安装。

### 1.2 下载guacamole-server

从[http://guacamole.apache.org/releases/](http://guacamole.apache.org/releases/)获取最新版本，当前：guacamole-server-1.5.4.tar.gz\
下载后，解压

```css
tar -xzvf guacamole-server-1.5.4.tar.gz
cd guacamole-server-1.5.4
```

编译源码

```
./configure --with-init-dir=/etc/init.d
```

运行结果如下

```dart
------------------------------------------------

   Library status:

     freerdp ............. yes
     pango ............... yes
     libavcodec .......... yes
     libavutil ........... yes
     libssh2 ............. yes
     libssl .............. yes
     libswscale .......... yes
     libtelnet ........... yes
     libVNCServer ........ yes
     libvorbis ........... yes
     libpulse ............ yes
     libwebp ............. yes
     wsock32 ............. no

   Protocol support:

      RDP ....... yes
      SSH ....... yes
      Telnet .... yes
      VNC ....... yes

   Services / tools:

      guacd ...... yes
      guacenc .... yes

   Init scripts: /etc/init.d

Type "make" to compile 
```

继续进行编译安装

```
make
make install
ldconfig
```

### 1.3 启动Guacamole服务并设置开机自启

```
systemctl start guacd #启动服务
chkconfig --add guacd #添加开机启动
chkconfig  guacd on
```

## 2. Guacamole客户端安装

附：安装jdk8+Tomcat9

官方已经提供了打包好的war包（需要用到Tomcat），可以直接下载使用（如果你不嫌麻烦就自己去mvn打包）

### 2.1 下载Guacamole官方打包好的war包

[https://guacamole.apache.org/releases/1.5.4/](https://guacamole.apache.org/releases/1.5.4/)下载guacamole-1.5.4.war，将其放入Tomcat的 webapp目录下

### 2.2 配置Guacamole

```
mkdir -p /etc/guacamole/
mkdir -p /etc/guacamole/guacamole/extensions
mkdir -p /etc/guacamole/lib
```

* 配置环境变量

```shell
vim /etc/bashrc
 
export GUACAMOLE_HOME=/etc/guacamole
 
source /etc/bashrc
 
echo $GUACAMOLE_HOME 查看是否正常显示
```

A 配置guacamole

```
vi /etc/guacamole/guacd.conf
```

```
[server]
bind_host = 0.0.0.0
bind_port = 4822
```

B 配置guacamole启动方式&#x20;

（1）方式1、使用数据库方式(数据库方式启动相比配置文件支持更多功能，如用户管理、终端管理等)

```
vi /etc/guacamole/guacamole.properties
```

```
####guacamole.properties#### 
guacd-hostname: localhost 
guacd-port: 4822

# MySQL properties
mysql-hostname: localhost
mysql-port: 3306
mysql-database: guacamole_db
mysql-username: guacamole
mysql-password: guacamole
####guacamole.properties####
```

（2）方式2：配置文件方式启动

```
####guacamole.properties####
guacd-hostname: localhost
guacd-port:     4822
user-mapping: /etc/guacamole/user-mapping.xml
enable-clipboard-integration: true
####guacamole.properties####
```

同时，在同一目录下 vi /etc/guacamole/user-mapping.xml

```
<user-mapping>
        <authorize password="123456" username="admin">
               <connection name="Windows server">
                         <protocol>rdp</protocol>
                         <param name="hostname">xxx.xx.xx.123</param>
                         <param name="port">3389</param>
                         <param name="username">xxxxx</param>
                         <param name="password">XXXXXX</param>
               </connection>
         </authorize>
</user-mapping>
当然，上面的密码也可以不使用明文
<authorize username="admin" password="e10adc3949ba59abbe56e057f20f883e" encoding="md5">
```

获取123456的加密密码，linxu控制台输入如下 printf '%s' "123456" | md5sum

1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 开启guacamole debug 日志 vi $GUACAMOLE\_HOME/logback.xml 编辑内容如下

```
<!-- Appender for debugging -->
<appender name="GUAC-DEBUG" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
</appender>

<!-- Log at DEBUG level -->
<root level="debug">
    <appender-ref ref="GUAC-DEBUG"/>
</root>                   
```

开启guacamole debug 日志 vi $GUACAMOLE\_HOME/logback.xml 编辑内容如下

```
<!-- Appender for debugging -->
<appender name="GUAC-DEBUG" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
</appender>

<!-- Log at DEBUG level -->
<root level="debug">
    <appender-ref ref="GUAC-DEBUG"/>
</root>
```

* guacmole安装数据库扩展驱动（如果使用的配置文件启动，那么下面配置数据库可以不必操作，但是java环境还是必须要的）
* 官网[https://guacamole.apache.org/releases/1.5.4/](https://guacamole.apache.org/releases/1.5.4/) 下载数据库扩展和mysql驱动

```
cd $GUACAMOLE_HOME/sqlauth
wget https://mirrors.tuna.tsinghua.edu.cn/apache/guacamole/1.0.0/binary/guacamole-auth-jdbc-1.0.0.tar.gz
tar -zxvf guacamole-auth-jdbc-1.0.0.tar.gz
cp guacamole-auth-jdbc-1.0.0/mysql/guacamole-auth-jdbc-mysql-1.0.0.jar $GUACAMOLE_HOME/extensions/
 
 
wget http://ftp.ntu.edu.tw/MySQL/Downloads/Connector-J/mysql-connector-java-5.1.46.tar.gz
tar -xzvf mysql-connector-java-5.1.46.tar.gz
cp mysql-connector-java-5.1.46/mysql-connector-java-5.1.46-bin.jar $GUACAMOLE_HOME/lib/
 
wget如果拉不了安装包，可直接复制地址在本地下载，再拉到服务器
 
mysql -uroot -p
 
mysql> CREATE DATABASE guacamole_db;
mysql> CREATE USER 'guacamole'@'localhost' IDENTIFIED BY 'guacamole';
mysql> CREATE USER 'guacamole'@'127.0.0.1' IDENTIFIED BY 'guacamole';
mysql> GRANT SELECT,INSERT,UPDATE,DELETE ON guacamole_db.* TO 'guacamole'@'localhost';
mysql> GRANT SELECT,INSERT,UPDATE,DELETE ON guacamole_db.* TO 'guacamole'@'127.0.0.1';
或者（grant all privileges on guacamole_db.* to guacamole;）
mysql> FLUSH PRIVILEGES;
mysql> quit
 
cat /etc/guacamole/sqlauth/guacamole-auth-jdbc-1.0.0/mysql/schema/*.sql | mysql -uroot -p{密码} guacamole_db
 
连接查看是否正常能读取数据
mysql -u guacamole -D guacamole_db -p
```

### 2.3 启动Tomcat

## 3 访问Apache guacamole

#### 使用chrome firefox 等最新浏览器访问 [http://ip:8080/guacamole](http://ip:8080/guacamole) 即可查看到效果（防火墙关闭或添加允许）

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

## 4 Nginx反向代理

Nginx反向代理Guacamole-client（即Tomcat）的访问。

注：Guacamole-client-api访问不允许跨域访问，集成时反向代理到同域名网站。且guacamole远程桌面用的是websocket，若websocket访问不通，会自动降级到http通道，故需要同时反向代理http和ws。

```
#Nginx 反向代理配置 将HTTP和WS同时反向代理
location /guacamole {
                # 反向代理Tomcat上部署的Guacamole-client访问地址
		proxy_pass http://hnxyjwork.kmdns.net:15280/guacamole-1.5.4;
		proxy_buffering off;
		proxy_http_version 1.1;
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header Upgrade "websocket";  #最重要
		proxy_set_header Connection "Upgrade"; #最重要
		client_max_body_size 1g; # 调整文件上传限制，Nginx 对文件上传默认限制为1M
}
```

同时，需在Tomcat的 conf/server.xml中的《host》标签中加入

```
<Valve className="org.apache.catalina.valves.RemoteIpValve"
               internalProxies="172.17.0.1" #nginx所在服务器的ip地址
               remoteIpHeader="x-forwarded-for"
               remoteIpProxiesHeader="x-forwarded-by"
               protocolHeader="x-forwarded-proto" />
```

如果不进行这一步配置，那么guacamole中，所有关于ip地址的记录(如每次浏览器中发起连接就会记录浏览器的ip)，都会是[nginx](https://so.csdn.net/so/search?q=nginx\&spm=1001.2101.3001.7020)服务器的地址，而不是浏览器客户端的实际地址

## 5 前端集成guacamole

### 方式1-集成guacamole-common-js API到自己的页面：

```
<!DOCTYPE html>
<html>
    <head>
	    <meta http-equiv=Content-Type content="text/html; charset=utf-8"> 
        <title>guacamole集成演示页面</title>
        <script src="https://cdn.bootcss.com/jquery/2.2.4/jquery.js"></script>
		<link rel="stylesheet" href="1.guacamole.6f7b293d2dba5a891aa5.css">
		<!-- Guacamole JavaScript API -->
	    <script type="text/javascript" src="guacamole-common-js/all.min.js"></script>
    </head>
    <body>
		<div id="mainapp">
			<!-- Display -->
			<div id="display"></div>
		</div>
		<script type="text/javascript">
			let display = document.getElementById("display");
			let guac = new Guacamole.Client(
				// new Guacamole.HTTPTunnel("http://localhost/tunnel")
				new Guacamole.WebSocketTunnel('ws://127.0.0.1/guacamole/websocket-tunnel'),
			);
			display.appendChild(guac.getDisplay().getElement());

			guac.onerror = function (error) {
				alert(error);
			};
			$.ajax({
				type: "POST",
				async: false,
				url: "http://127.0.0.1/guacamole/api/tokens",
				data: "username=guacadmin&password=guacadmin"
			}).done(function (result) {
			    window.localStorage['GUAC_AUTH']=JSON.stringify(result);
				var urlParams = new URLSearchParams(window.location.search);
				var id = 1;
				if(urlParams.has('id')){
				   id = urlParams.get('id');
				}
				guac.connect("token=" + result.authToken 
				                      + '&GUAC_DATA_SOURCE='+ result.dataSource
						      + '&GUAC_ID=' + id
						      + '&GUAC_TYPE=c');
			}).fail(function (result) {
				console.error("token error: ", result.status, result.statusText)
			});
			window.onunload = function () {
				guac.disconnect();
			}
			// Mouse  鼠标事件
			let mouse = new Guacamole.Mouse(guac.getDisplay().getElement());
			mouse.onmousedown =
					mouse.onmouseup   =
							mouse.onmousemove = function(mouseState) {
								guac.sendMouseState(mouseState);
							};
			// Keyboard 键盘事件
			let keyboard = new Guacamole.Keyboard(document);
			keyboard.onkeydown = function (keysym) {
				guac.sendKeyEvent(1, keysym);
			};
			keyboard.onkeyup = function (keysym) {
				guac.sendKeyEvent(0, keysym);
			};
		</script>
    </body>
</html>
```

### 方式2-iframe嵌入guacamole-client到自己的页面：

```
<!DOCTYPE html>
<html>
    <head>
	    <meta http-equiv=Content-Type content="text/html; charset=utf-8"> 
        <title>guacamole iframe集成演示页面</title>
        <script src="https://cdn.bootcss.com/jquery/2.2.4/jquery.js"></script>
		<style>
		    body, html {
				margin: 0;
				padding: 0;
				height: 100%;
			}

			iframe {
				position: absolute;
				top: 0;
				left: 0;
				width: 100%;
				height: 100%;
				border: none;
			}
		</style>
    </head>
    <body>
		<script type="text/javascript">
			$.ajax({
				type: "POST",
				async: false,
				url: "http://127.0.0.1/guacamole/api/tokens",
				data: "username=guacadmin&password=guacadmin"
			}).done(function (result) {
			    window.localStorage['GUAC_AUTH']=JSON.stringify(result);
				var urlParams = new URLSearchParams(window.location.search);
				var a = [];
				
				if(urlParams.has('id')){
				  a.push(urlParams.get('id'));
				}else{
				  a.push('1');
				}
				a.push('c');
				a.push(result.dataSource);
				// 其中1 表示identifier 就是链接里的那个
				// c表示的是connections，这个是固定的不用改，查看源码可以看到
				// mysql 表示数据源， 这个也是固定的 还有的会用到mysql-shard 通过查看network可以看到这些
				var client = window.btoa(a.join('\0')).replace(/[+/=]/g,
											(str) => ({
											  '+': '-',
											  '/': '_',
											  '=': ''
											})[str]);
				var url = 'http://127.0.0.1/guacamole' + '/#/client/'+client;								
				var iframe = $('<iframe>');

				// 设置iframe的属性，包括src和其他必要属性
				iframe.attr('src', url);
				//iframe.attr('width', '100vw');
				//iframe.attr('height', '100vh');
				//iframe.attr('height', (window.innerHeight-30) + 'px');

				// 将iframe添加到页面中的某个元素中
				$('body').append(iframe);
				iframe.focus();
				//以上转换完就是那串加密后的字符了 然后拼接上/client/ 就可以给前台嵌入到iframe里了

			}).fail(function (result) {
				console.error("token error: ", result.status, result.statusText)
			});
		</script>
    </body>
</html>
```

## 6 常见问题

### 6.1 SSH连接中文乱码

在安装guacamole的机器上安装中文字体，即可解决。

### 6.2 VNC SERVER

UltraVNC：[https://uvnc.com/downloads/ultravnc.html](https://uvnc.com/downloads/ultravnc.html)

### 6.3 Myrtille

一款部署在Windows上利用IIS进行部署的服务，支持RDP和SSH H5。

开源地址：[https://github.com/cedrozor/myrtille](https://github.com/cedrozor/myrtille)

下载地址：[https://github.com/cedrozor/myrtille/releases](https://github.com/cedrozor/myrtille/releases)
