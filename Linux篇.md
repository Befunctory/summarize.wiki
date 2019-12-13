## centos7设置好静态IP地址之后无法上网的解决方案
注意修改 ifcfg-eno6767676767 的DNS

`TYPE=Ethernet`
`OXY_METHOD="none"`
`BROWSER_ONLY="no"`
`BOOTPROTO="static"`
`IPADDR="192.168.232.100"`
`NETMASK="255.255.255.0"`
`GATEWAY="192.168.232.2"`
`DEFROUTE="yes"`
`IPV4_FAILURE_FATAL="no"`
`IPV6INIT="yes"`
`IPV6_AUTOCONF="yes"`
`IPV6_DEFROUTE="yes"`
`IPV6_FAILURE_FATAL="no"`
`IPV6_ADDR_GEN_MODE="stable-privacy"`
`NAME="eno16777736"`
`UUID="4f40dedc-031b-4b72-ad4d-ef4721947439"`
`DEVICE="eno16777736"`
`ONBOOT="yes"`

`DNS1="114.114.114.114"`
`DNS2="8.8.8.8"`




## 关于Centos7中常用命令的记录
1.升级操作系统（docker在低版本的centos会有莫名其妙的错误，升级操作系统是最好的办法）
`yum update`

2.公网拉取MySQL镜像
`docker pull mysql`

3.创建一个MySQL容器
`sudo docker run --name=mysql -it -p 3306:3306 -e MYSQL_ROOT_PASSWORD=emc123123 -d mysql`

4.加上了 -f 就是强制删除一个容器
`docker rm -f 容器的名字或ID`

5.Mysql创建用户
`CREATE USER 'username'@'host' IDENTIFIED BY 'password';`
username:表示用户名
host:表示用户在哪个主机上可以登录
password:设置账号的密码
#### 修改SQL_MODE
1. select @@sql_mode;
1. set sql_mode=(select replace(@@sql_mode,'ONLY_FULL_GROUP_BY',''));

6.配置navicat可以访问mysql*
`ALTER USER 'root'@'%' IDENTIFIED BY 'yourpassword' PASSWORD EXPIRE NEVER;`
`ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'yourpassword';`
`FLUSH PRIVILEGES;`

7.查看正在运行的容器
`docker ps `
查看所有的容器
`docker ps -a`

8.docker进入一个正在运行的容器
`docker exec -it mysql /bin/bash`

9.退出一个容器
`ctrl+p+q(同时按)`

10.docker启动一个存在的容器
docker start CONTAINER_ID

11.centos配置开机自动执行脚本
centos下找到这个文件： `/etc/rc.d/rc.local`
设置该文件可执行：`chmod +x /etc/rc.d/rc.local`
往这个文件写入你要执行的脚本。
（遇到的问题，当我配置hadoop的start-all.sh在rc.local中启动时，centos的/var/log/messages系统核心日志文件总是提示找不到start-all.sh这个命令，后来用hadoop的sbin下start-all.sh命令替换，就能成功启动，原因可能是linux在启动系统中，还未加载完某些配置，所以使用相对路径的命令不能成功启动，所以记住，在配置开机自动启动的命令时，最好用绝对路径）

12. Linux启动日志 /var/log/messages


## docker创建redis容器

docker pull redis

在 /docker/redis 下创建 run.sh 

将 
#!/bin/sh
docker run -p 6379:6379 --privileged=true --name redis -e TZ="Asia/Shanghai" -v $PWD/data:/data  -d redis  --requirepass "123456" --appendonly yes

拷入run.sh

执行  sh run.sh   docker中的redis创建成功 (密码为123456) 

## docke安装rabbitMq

拉取镜像文件

docker pull rabbitmq

根据下载的镜像创建和启动容器

`docker run -d --name rabbitmq3.7.7 -p 5672:5672 -p 15672:15672 -v 'pwd'/data:/var/lib/rabbitmq --hostname myRabbit -e RABBITMQ_DEFAULT_VHOST=my_vhost  -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin df80af9ca0c9`

进入rabbitmq容器

docker exec -it rabbitmq3.7.7 sh

安装rabbitmqWEB端管理插件(不安装，无法访问WEB端)

rabbitmq-plugins enable rabbitmq_management





