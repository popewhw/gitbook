# Centos安装Chrome

## 1.配置yum源

在目录 /etc/yum.repos.d/ 下新建文件 google-chrome.repo

&#x20;            cd /etc/yum.repos.d/&#x20;

&#x20;            vim google-chrome.repo&#x20;

写入如下内容:

\[google-chrome]

name=google-chrome

baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch

enabled=1

gpgcheck=1

gpgkey=https://dl-ssl.google.com/linux/linux\_signing\_key.pub



## 2. 安装google chrome浏览器：

&#x20;        yum -y install google-chrome-stable

Google官方源可能在中国无法使用，导致安装失败或者在国内无法更新，可以添加以下参数来安装：

&#x20;        yum -y install google-chrome-stable --nogpgcheck

运行chrome 找到chrome路径，并做个软连接，方便使用:

&#x20;        which google-chrome-stable

&#x20;        ln -s xxx /bin/chrome

使用root用户启动chrome示例时会提示添加参数–no-sandbox flag

&#x20;        chrome --no-sandbox flag&#x20;
