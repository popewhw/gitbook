# Centos微服务开机脚本制作

## 1.编制开机脚本(vim /etc/init.d/\[微服务名称])

```
#!/bin/bash
# chkconfig: 2345 10 90
# description: xyj-eurekaserver
# 其中2345是默认启动级别，级别有0-6共7个级别
# 　　等级0表示：表示关机
# 　　等级1表示：单用户模式
# 　　等级2表示：无网络连接的多用户命令行模式
# 　　等级3表示：有网络连接的多用户命令行模式
# 　　等级4表示：不可用
# 　　等级5表示：带图形界面的多用户模式
# 　　等级6表示：重新启动
# 10是启动优先级，90是停止优先级，优先级范围是0－100，数字越大，优先级越低
#这里可替换为你自己的执行程序，其他代码无需更改
APP_NAME=xyj-eurekaserver-1.1.0.jar
APP_PATH=/opt/xyjsoft/jar/eureka/
CONFIG_PATH=/opt/xyjsoft/jar/eureka/application-xikai.yml
str_ent=$"\n"
sstr_ent=$(echo -e $str_ent)

cd ${APP_PATH}
#使用说明，用来提示输入参数

usage() {
    echo "Usage: sh 执行脚本.sh [start|stop|restart|status]"
    exit 1
}

#检查程序是否在运行
is_exist(){
  pid=`ps -ef|grep $APP_NAME|grep -v grep|awk '{print $2}' `
  #如果不存在返回1，存在返回0
  if [ -z "${pid}" ]; then
   return 1
  else
    return 0
  fi
}

#启动方法
start(){
  is_exist
  if [ $? -eq "0" ]; then
    echo "${APP_NAME} is already running. pid=${pid} ." 1>&2
    exit 1
  else
    echo ${APP_PATH}${APP_NAME} --spring.config.location=${CONFIG_PATH}
    source /etc/profile
    nohup java -jar ${APP_NAME} --spring.config.location=${CONFIG_PATH} > /dev/null 2>&1 &
    echo $sstr_ent
  fi
}
 
#停止方法
stop(){
  is_exist
  if [ $? -eq "0" ]; then
    kill -9 $pid
  else
    echo "${APP_NAME} is not running"
  fi
}
 
#输出运行状态
status(){
  is_exist
  if [ $? -eq "0" ]; then
    echo "${APP_NAME} is running. Pid is ${pid}"
  else
    echo "${APP_NAME} is NOT running."
  fi
}
 
#重启
restart(){
  stop
  start
}
 
#根据输入参数，选择执行对应方法，不输入则执行使用说明
case "$1" in
  "start")
    start
    exit 0
    ;;
  "stop")
    stop
    exit 0
    ;;
  "status")
    status
    exit 0
    ;;
  "restart")
    restart
    exit 0
    ;;
  *)
    usage
    ;;
esac
```

## 2.授予可执行权限

```
chmod +x [微服务名称]
```

## 3.添加服务“\[微服务名称]”到开机自启中,并设置开机自启

```
   chkconfig --add [微服务名称]
   chkconfig [微服务名称] on
   chkconfig --list [微服务名称]
```
