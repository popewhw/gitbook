# Git Server

## 一、GitLab-CE

（1）RPM安装：[https://packages.gitlab.com/gitlab/gitlab-ce](https://packages.gitlab.com/gitlab/gitlab-ce)

（2）VMware安装（直接下载已经配置好的虚拟机）：[https://bitnami.com/stack/gitlab/virtual-machine](https://bitnami.com/stack/gitlab/virtual-machine)

附：Bitnami Debian（Linux）虚拟机系统root密码修改：

1.当系统启动进入GNU GRUB界面，按esc停留在此页面，按上下的方向键可以进行选择。

![](<../.gitbook/assets/image (51).png>)

2.选中要修改的系统，按e进入编辑状态，在linux开头的这一行末尾加上 init=/bin/bash ,按Ctrl+X保存。

![](<../.gitbook/assets/image (61).png>)

![](<../.gitbook/assets/image (23).png>)

3.进入shell命令界面，进行密码修改（密码输入不显示）

![](<../.gitbook/assets/image (35).png>)

密码修改完毕，重启生效

sync

mount -no remount,rw /

reboot&#x20;

附：开启ssh

```
sudo rm -f /etc/ssh/sshd_not_to_be_run
sudo systemctl enable ssh
sudo systemctl start ssh
vim /etc/ssh/sshd_config
```

sshd\_config中设置PasswordAuthentication yes

&#x20;                         设置PermitRootLogin yes

![](<../.gitbook/assets/image (56).png>)



*   重启SSH服务器使新配置生效：

    ```
    sudo /etc/init.d/ssh force-reload
    ```

## 二、Gogs

（1）官网地址：[https://gogs.io/](https://gogs.io/)

附：windows下安装Gogs为服务项：

1.nssm安装（用来执行windows下的添加服务功能 也是自行下载并添加到环境变量中：[http://www.nssm.cc/](http://www.nssm.cc/)&#x20;

2.在Gogs解压目录的scripts目录下的windows目录下找到install-as-service.bat（进行局部修改），这个脚本，右键管理员身份运行，自动添加服务。

![](<../.gitbook/assets/image (25).png>)

![](<../.gitbook/assets/image (26).png>)

![](<../.gitbook/assets/image (63).png>)

![修改完后，管理员身份执行该bat程序进行服务安装](<../.gitbook/assets/image (38).png>)
