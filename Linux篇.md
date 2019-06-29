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

11.centos配置自动执行脚本
centos下找到这个文件： `/etc/rc.d/rc.local`
设置该文件可执行：`chmod +x /etc/rc.d/rc.local`
往这个文件写入你要执行的脚本。











