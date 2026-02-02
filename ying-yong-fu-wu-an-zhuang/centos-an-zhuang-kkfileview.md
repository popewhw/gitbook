# Centos安装kkfileview

[官网文档](https://kkfileview.keking.cn/zh-cn/docs/home.html)

[下载地址](https://gitee.com/kekingcn/file-online-preview/releases)

## **0.下载**

```
#下载
wget https://kkfileview.keking.cn/kkFileView-4.0.0.tar.gz
#解压
tar -zxvf kkFileView-4.0.0.tar.gz
```

## **1.安装**

```
./kkFileView-4.0.0/bin/install.sh
```

出现下面的信息说明安装成功

![安装成功](https://gsh456-gallery.oss-cn-hangzhou.aliyuncs.com/pic/20200731144153.png)

## **2.字体安装(解决中文字体乱码)**

进入本地电脑的 `C:\Windows\Fonts`,打包字体到 linux服务器的`/usr/share/fonts`目录。然后依次执行mkfontscale 、mkfontdir 、fc-cache使字体生效，然后进入kkfileview的bin目录执行 `./shutdown.sh`,再执行`./startup.sh` 重启服务就好了。

<pre><code><strong>> mkfontscale
</strong>> mkfontdir
> fc-cache
</code></pre>

`find . -name "*.fon" -exec rm -rf {} \;` 删除已.fon结尾的文件，要不然字体报错

如果提示找不到 `mkfontscale: 未找到命令`可以先安装，安装命令 `yum install mkfontscale` `yum install fontconfig`

## **`3.检测`kkfileview`软件运行需要的Office组件是否已自动安装成功`**

```
> libreoffice --version
```

若已安装成功，则会显示

![](<../.gitbook/assets/image (53).png>)

若未安装成功，则

```
#下载
cd /tmp
wget https://kkfileview.keking.cn/LibreOffice_7.1.4_Linux_x86-64_rpm.tar.gz -cO LibreOffice_7_rpm.tar.gz
#解压
tar -zxf /tmp/LibreOffice_7_rpm.tar.gz
#安装LibreOffice
cd /tmp/LibreOffice_7.1.4.2_Linux_x86-64_rpm/RPMS
yum -y localinstall *.rpm
#安装libreoffice-headless
yum install -y libreoffice-headless
#验证LibreOffice是否可用
libreoffice --version

```

## **4.启动kkfileview**

```
./kkFileView-4.0.0/bin/startup.sh
```

注：配置文件和日志在

![](<../.gitbook/assets/image (21).png>)



## 5.运行成功后

访问 http://127.0.0.1:8012,如图

<img src="../.gitbook/assets/image (8).png" alt="" data-size="original">

## 6若kkfileview存在代理访问时需要修改kkfileview的配置文件

![](<../.gitbook/assets/image (3).png>)

![](<../.gitbook/assets/image (59).png>)

## 常见问题：

1.反向代理超时：

&#x20;调整Nginx反向代理配置

```
proxy_connect_timeout 75s;
proxy_read_timeout 300s;
proxy_send_timeout 300s;
proxy_max_temp_file_size 4096m;
```

2.运行内存溢出：

调整startup.sh

```
nohup java -Xmx3800m -Xms3800m -Xmn2g -Xss256k -XX:+UseParallelGC -XX:ParallelGCThreads=20 -Dfile.encoding=UTF-8 -Dspring.config.location=../config/application.properties -jar kkFileView-4.0.0.jar > ../log/kkFileView.log 2>&1 &
```
