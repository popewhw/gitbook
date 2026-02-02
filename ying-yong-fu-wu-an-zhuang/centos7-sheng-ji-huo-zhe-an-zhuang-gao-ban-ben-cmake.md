# centos7升级或者安装高版本Cmake

### 下载解压

```shell
shell复制代码#下载
wget https://cmake.org/files/v3.27/cmake-3.27.0-rc2-linux-x86_64.tar.gz
#解压
tar -xvf cmake-3.27.0-rc2-linux-x86_64.tar.gz
```

### 卸载CMAKE

方法一：

```
yum remove cmake -y
```

方法二：

<figure><img src="../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

### 安装高版本CMAKE

```
cp -r bin/* /usr/local/bin/
cp -r doc/* /usr/local/doc/
cp -r share/* /usr/local/share/
cp -r man /usr/local/share/
```

### 是否安装成功

```
#输入版本
cmake -version
#提示以下结果就已安装成功
cmake version 3.27.0-rc2
CMake suite maintained and supported by Kitware (kitware.com/cmake).
```
