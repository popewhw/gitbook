# Centos挂载数据盘

**一、查看服务器数据库情况**

```shell
fdisk -l
```

<br>

**二、挂载数据盘**

```shell
fdisk /dev/vdb
# 命令执行后，根据交互提示，依次输入 n、p、1、enter、enter、w。
```

![](<../.gitbook/assets/image (16).png>)

<br>

**三、格式化数据盘（可选）**

```shell
mkfs.ext4 /dev/vdb1
```

\
<br>

![](<../.gitbook/assets/image (57).png>)



**四、执行挂载操作**

```shell
# 配置临时挂载点
mount /dev/vdb1 /alidata

# 或配置永久挂载点（即开机自动挂载）
echo '/dev/vdb1 /alidata ext4 defaults 0 0' >> /etc/fstab
```

<br>

**五、查看挂载结果**

```shell
df -Th
```

![](<../.gitbook/assets/image (48).png>)

**六、卸载挂载点**

```
umount /dev/vdb1
```

