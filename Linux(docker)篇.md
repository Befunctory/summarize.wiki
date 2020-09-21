## 安装docker 

docker version报下面这个错的解决方案

Cannot connect to the Docker daemon at tcp://0.0.0.0:2375. Is the docker dae


* vi ~/.bashrc

* # 在最下面添加一行：
* export DOCKER_HOST='unix:///var/run/docker.sock'
* source .bashrc





## centos7设置好静态IP地址之后无法上网的解决方案
注意修改 ifcfg-eno6767676767 的DNS

####  修改地址    /etc/sysconfig/network-scripts

1. `TYPE=Ethernet`
1. `OXY_METHOD="none"`
1. `BROWSER_ONLY="no"`
1. `BOOTPROTO="static"`
1. `IPADDR="192.168.232.100"`
1. `NETMASK="255.255.255.0"`
1. `GATEWAY="192.168.232.2"`
1. `DEFROUTE="yes"`
1. `IPV4_FAILURE_FATAL="no"`
1. `IPV6INIT="yes"`
1. `IPV6_AUTOCONF="yes"`
1. `IPV6_DEFROUTE="yes"`
1. `IPV6_FAILURE_FATAL="no"`
1. `IPV6_ADDR_GEN_MODE="stable-privacy"`
1. `NAME="eno16777736"`
1. `UUID="4f40dedc-031b-4b72-ad4d-ef4721947439"`
1. `DEVICE="eno16777736"`
1. `ONBOOT="yes"`

1. `DNS1="114.114.114.114"`
1. `DNS2="8.8.8.8"`


## 改完IP地址之后修改vwware的网络编辑器

### windows查看IPO地址以及DNS   
ipconfig /all

1. 无线局域网适配器 WLAN:

1.    连接特定的 DNS 后缀 . . . . . . . :
1.    描述. . . . . . . . . . . . . . . : Intel(R) Dual Band Wireless-AC 3165
1.    物理地址. . . . . . . . . . . . . : 98-54-1B-D8-8B-7D
1.    DHCP 已启用 . . . . . . . . . . . : 是
1.    自动配置已启用. . . . . . . . . . : 是
1.    本地链接 IPv6 地址. . . . . . . . : fe80::24fd:5d05:e6a4:fb52%3(首选)
1.    IPv4 地址 . . . . . . . . . . . . : 172.16.100.208(首选)
1.    子网掩码  . . . . . . . . . . . . : 255.255.254.0
1.    获得租约的时间  . . . . . . . . . : 2019年12月13日 13:19:24
1.    租约过期的时间  . . . . . . . . . : 2019年12月13日 15:42:54
1.    默认网关. . . . . . . . . . . . . : 172.16.100.1
1.    DHCP 服务器 . . . . . . . . . . . : 172.16.100.1
1.    DHCPv6 IAID . . . . . . . . . . . : 43537435
1.    DHCPv6 客户端 DUID  . . . . . . . : 00-01-00-01-22-E0-76-B8-54-AB-3A-CD-BA-C1
1.    DNS 服务器  . . . . . . . . . . . : 114.114.114.114
1.                                        8.8.8.8
1.    TCPIP 上的 NetBIOS  . . . . . . . : 已启用

#### 根据关键字查询文件
yum list installed | grep docker

#### 卸载安装包
yum -y remove  docker.x86_64

#### 模糊查找关键字
find / -name "*docker*"

## 关于Centos7中常用命令的记录
1.升级操作系统（docker在低版本的centos会有莫名其妙的错误，升级操作系统是最好的办法）
`yum update`

2.公网拉取MySQL镜像
`docker pull mysql`

3.创建一个MySQL容器
`sudo docker run --name=mysql -it -p 3306:3306 -e MYSQL_ROOT_PASSWORD=emc123123 -d mysql`

#### 指定了容器卷
docker run -it -v /root/training/mysql_slow_log/:/var/lib/mysql/ --name=mysql20200118_2   -e MYSQL_ROOT_PASSWORD=asdf123 -p 3306:3306 -d  mysql:5.7.29

#### 未指定容器卷
docker run --name=mysql20200118 -it -p 3336:3306 -e MYSQL_ROOT_PASSWORD=asdf123 -d   mysql:5.7.29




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

### 进入mysql
mysql -u root -p

## 重点:配置navicat可以访问mysql
1. 修改root用户可以远程登录
1. update user set host='%' where user='root';
1. `ALTER USER 'root'@'%' IDENTIFIED BY 'yourpassword' PASSWORD EXPIRE NEVER;`
1. `ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'yourpassword';`
1. `FLUSH PRIVILEGES;`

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

1. `#!/bin/sh`
1. `sudo service docker start`
1. `echo "开始启动docker里面的容器................"`
1. `sudo docker start 8eff03ae8996`
1. `echo "启动docker容器成功............"`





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

## docker容器安装vim指令


docker 容器中安装命令(如果是centos容器使用 yum)

###  解决容器里面更新慢的方法

echo "deb http://mirrors.163.com/debian/ stretch main non-free contrib" >> /etc/apt/sources.list
    echo "deb http://mirrors.163.com/debian/ stretch-updates main non-free contrib" >> /etc/apt/sources.list
    echo "deb http://mirrors.163.com/debian/ stretch-backports main non-free contrib" >> /etc/apt/sources.list
    echo "deb-src http://mirrors.163.com/debian/ stretch main non-free contrib" >> /etc/apt/sources.list
    echo "deb-src http://mirrors.163.com/debian/ stretch-updates main non-free contrib" >> /etc/apt/sources.list
    echo "deb-src http://mirrors.163.com/debian/ stretch-backports main non-free contrib" >> /etc/apt/sources.list
    echo "deb http://mirrors.163.com/debian-security/ stretch/updates main non-free contrib" >> /etc/apt/sources.list
    echo "deb-src http://mirrors.163.com/debian-security/ stretch/updates main non-free contrib" >> /etc/apt/sources.list






1. apt-get update    ##跟新
1. //vi
1. apt install vim
1. //weget
1. apt install weget
1. //yum
1. apt install yum
1. //ifconfig 
1. apt install net-tools       
1. //ping
1. apt install iputils-ping 


## docker中拷贝文件
docker cp /root/traing/jdk.tar srp-work:/root/training
docker cp srp-work:/root/training  /root/traing/jdk.tar 

## docker 安装jdk
* tar zxvf jdk-8u201-linux-x64.tar.gz
* vim ~/.bashrc 
* export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_201  
* export JRE_HOME=${JAVA_HOME}/jre  
* export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib  
* export PATH=${JAVA_HOME}/bin:$PATH  

* source ~/.bashrc









