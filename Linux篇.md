## 关于Centos7中常用命令的记录
1.升级操作系统（docker在低版本的centos会有莫名其妙的错误，升级操作系统是最好的办法）
yum update

2.公网拉取MySQL镜像
docker pull mysql

3.创建一个MySQL容器
sudo docker run --name=mysql -it -p 3306:3306 -e MYSQL_ROOT_PASSWORD=emc123123 -d mysql

4.加上了 -f 就是强制删除一个容器
docker rm -f 容器的名字或ID

