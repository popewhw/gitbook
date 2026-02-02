# Centos Docker使用

* centos7下卸载docker

> 1. 首先停止docker运行：systemctl stop docker
> 2. 搜索已经安装的docker安装包 yum list installed|grep docker 和rpm -qa|grep docker
> 3. 删除所有2中搜索到的 yum -y remove xxx
> 4. 删除docker的镜像:rm -rf /var/lib/docker
> 5. 测试docker是否卸载成功：再次执行命令rm -rf /var/lib/docker,执行后如果没有搜索到就是删除成功了

*   Centos7安装docker

    > 1.  卸载旧版本 &#x20;
    >
    >     sudo yum remove docker  &#x20;
    >
    >     ```
    >              docker-client \  
    >                docker-client-latest \  
    >                docker-common \  
    >                docker-latest \  
    >                docker-latest-logrotate \  
    >                docker-logrotate \  
    >                docker-engine  
    >     ```
    > 2. yum install -y yum-utils
    > 3. yum-config-manager --add-repo [https://download.docker.com/linux/centos/docker-ce.repo](https://download.docker.com/linux/centos/docker-ce.repo)
    > 4. yum install -y yum-utils\
    >    device-mapper-persistent-data\
    >    lvm2 --skip-broken
    > 5.  ## 设置docker镜像源
    >
    >     yum-config-manager\
    >     \--add-repo\
    >     https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
    >
    >     sed -i 's/download.docker.com/mirrors.aliyun.com/docker-ce/g' /etc/yum.repos.d/docker-ce.repo
    >
    >     yum makecache fast
    > 6. yum-config-manager --disable docker-ce-nightly
    > 7. yum-config-manager --disable docker-ce-test
    > 8.  安装最新的docker &#x20;
    >
    >     yum install docker-ce docker-ce-cli containerd.io &#x20;
    >
    >     或安装指定版本的docker &#x20;
    >
    >     yum list docker-ce --showduplicates | sort -r &#x20;
    >
    >     yum install docker-ce- docker-ce-cli- containerd.io
    > 9.  启动docker &#x20;
    >
    >     systemctl start docker
*   Docker常用命令

    > 1. 开机启动docker\
    >    systemctl enable docker.service
    > 2. 启动docker\
    >    systemctl start docker\
    >    重启docker\
    >    systemctl restart docker
    > 3. docker创建并运行,例如srs\
    >    docker run -tid --name=srs3 -p 1935:1935 -p 1985:1985 -p 8080:8080 --restart=always ossrs/srs:3
    > 4. &#x20;docker创建并运行,例如srs\
    >    docker run -tid --name=srs3 -p 1935:1935 -p 1985:1985 -p 8080:8080 --restart=always ossrs/srs:3
    > 5. 查看docker是否运行成功 &#x20;
    >    * docker ps 或 docker ps -a
    > 6.  进入docker内部&#x20;
    >
    >     docker exec -it <容器id/容器名称> /bin/bash
    > 7.  docker上传文件&#x20;
    >
    >     docker cp <宿主电脑文件> <容器id/容器名称>:/usr/local/目标路径
    > 8.  docker下载文件&#x20;
    >
    >     docker cp <容器id/容器名称>:/目标路径 <宿主电脑文件>
    > 9.  docker停止&#x20;
    >
    >     docker stop srs3<容器id/容器名>
    > 10. docker启动&#x20;
    >
    >     docker start srs3<容器id/容器名>
    > 11. docker重启&#x20;
    >
    >     docker restart srs3<容器id/容器名>
