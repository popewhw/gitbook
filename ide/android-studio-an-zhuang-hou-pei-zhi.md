---
description: Android studio安装后配置
---

# Android studio安装后配置

### 0.配置sdk安装路径：

Appearance & Behavior — System Settings — Android SDK中配置路径

Android SDK Locations为：新的指定空文件夹

### 1.Android Studio Build窗口出现中文乱码问题解决

解决方法 在Android Studio中双击Shift或者点击顶部全局搜索"Edit Custom VM Options"

或者点击Help—>Edit Custom VM Options

然后在打开的文件中添加一句

-Dfile.encoding=UTF-8

![img](https://img-blog.csdnimg.cn/2020022715455515.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzIwMzI4MTgx,size_16,color_FFFFFF,t_70)

## 然后重启Android Studio

### 2.设置编辑器UTF-8编码

Settings—Editor—File Encodings中都设置为UTF-8。

### 3.设置svn忽略上传文件

Settings—Editor—File Types中，Ignore files and folders为：

_.hprof;_.iml;_.pyc;_.pyo;_.rbc;_.yarb;\*\~;.D&#x53;_&#x53;tore;.git;.gradle;.hg;.idea;.svn;CVS;\_pycache_;\_svn;build;debug;local.properties;release;vssver.scc;vssver2.scc;

### 4.更改.gradle文件夹位置

Settings搜索gradle，进行相关设置

![](<../.gitbook/assets/image (52).png>)

### 5.设置阿里云镜像地址

(1) **全局配置(对所有项目生效，不建议使用)**

在"用户目录/.gradle"目录下新增文件init.gradle.**(如图)**

![init.gradle](<../.gitbook/assets/image (32).png>)



* init.gradle文件内容

```
allprojects{
    repositories {
        def ALIYUN_REPOSITORY_URL = 'http://maven.aliyun.com/nexus/content/groups/public'
        def ALIYUN_JCENTER_URL = 'http://maven.aliyun.com/nexus/content/repositories/jcenter'
        all { ArtifactRepository repo ->
            if(repo instanceof MavenArtifactRepository){
                def url = repo.url.toString()
                if (url.startsWith('https://repo1.maven.org/maven2') || url.startsWith('http://repo1.maven.org/maven2')) {
                    project.logger.lifecycle "Repository ${repo.url} replaced by $ALIYUN_REPOSITORY_URL."
                    remove repo
                }
                if (url.startsWith('https://jcenter.bintray.com/') || url.startsWith('http://jcenter.bintray.com/')) {
                    project.logger.lifecycle "Repository ${repo.url} replaced by $ALIYUN_JCENTER_URL."
                    remove repo
                }
            }
        }
        maven {
            url ALIYUN_REPOSITORY_URL
            url ALIYUN_JCENTER_URL
        }
    }
 
 
    buildscript{
        repositories {
            def ALIYUN_REPOSITORY_URL = 'http://maven.aliyun.com/nexus/content/groups/public'
            def ALIYUN_JCENTER_URL = 'http://maven.aliyun.com/nexus/content/repositories/jcenter'
            all { ArtifactRepository repo ->
                if(repo instanceof MavenArtifactRepository){
                    def url = repo.url.toString()
                    if (url.startsWith('https://repo1.maven.org/maven2') || url.startsWith('http://repo1.maven.org/maven2')) {
                        project.logger.lifecycle "Repository ${repo.url} replaced by $ALIYUN_REPOSITORY_URL."
                        remove repo
                    }
                    if (url.startsWith('https://jcenter.bintray.com/') || url.startsWith('http://jcenter.bintray.com/')) {
                        project.logger.lifecycle "Repository ${repo.url} replaced by $ALIYUN_JCENTER_URL."
                        remove repo
                    }
                }
            }
            maven {
                url ALIYUN_REPOSITORY_URL
                url ALIYUN_JCENTER_URL
            }
        }
    }
}
```

(**2**)  **对指定项目配置**

修改项目根目录下的build.gradle文件内容,增加如下信息:

```
maven { url 'http://maven.aliyun.com/nexus/content/groups/public/' }
maven { url 'http://maven.aliyun.com/nexus/content/repositories/jcenter' }
maven { url 'http://maven.aliyun.com/nexus/content/repositories/google' }
maven { url 'http://maven.aliyun.com/nexus/content/repositories/gradle-plugin' }
```

完整样例:

```
buildscript {
    repositories {
        maven { url 'http://maven.aliyun.com/nexus/content/groups/public/' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/jcenter' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/google' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/gradle-plugin' }
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.2.1'
    }
}
 
allprojects {
    repositories {
        maven { url 'http://maven.aliyun.com/nexus/content/groups/public/' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/jcenter' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/google' }
        maven { url 'http://maven.aliyun.com/nexus/content/repositories/gradle-plugin' }
    }
}
```

