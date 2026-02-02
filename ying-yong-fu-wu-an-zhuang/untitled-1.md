# Centos安装OracleJDK

**1.卸载自带openjdk**(若没有安装过openjdk，则忽略)&#x20;

(1)yum -y remove java

(2)删除OpenJDK安装目录

&#x20;   rm -rf /usr/bin/java

**2.安装OracleJDK**&#x20;

（1）上传tar包&#x20;

（2）解压tar tar -zxvf ./jdk-8u221-linux-x64.tar.gz&#x20;

（3）将解压后的文件移动到本地安装目录&#x20;

&#x20;   mv ./jdk1.8.0\_221/ /usr/local/jdk&#x20;

（4）添加环境变量，并使生效&#x20;

&#x20;   vim /etc/profile

&#x20;   在文件最末尾添加&#x20;

&#x20;        export JAVA\_HOME=/usr/local/jdk&#x20;

&#x20;        export PATH=$PATH:$JAVA\_HOME/bin

&#x20;    tail /etc/profile,确认并编译&#x20;

&#x20;    source /etc/profile&#x20;

（5）验证jdk安装是否成功

&#x20;    java -version
