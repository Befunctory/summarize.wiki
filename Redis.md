# Redis

## 安装redis

一、安装gcc依赖

由于 redis 是用 C 语言开发，安装之前必先确认是否安装 gcc 环境（gcc -v），如果没有安装，执行以下命令进行安装

 [root@localhost local]# yum install -y gcc 

 

二、下载并解压安装包

[root@localhost local]# wget http://download.redis.io/releases/redis-5.0.3.tar.gz

[root@localhost local]# tar -zxvf redis-5.0.3.tar.gz

 

三、cd切换到redis解压目录下，执行编译

[root@localhost local]# cd redis-5.0.3

[root@localhost redis-5.0.3]# make

 

四、安装并指定安装目录

[root@localhost redis-5.0.3]# make install PREFIX=/usr/local/redis

 

五、启动服务

5.1前台启动

[root@localhost redis-5.0.3]# cd /usr/local/redis/bin/

[root@localhost bin]# ./redis-server

 

5.2后台启动

从 redis 的源码目录中复制 redis.conf 到 redis 的安装目录

[root@localhost bin]# cp /usr/local/redis-5.0.3/redis.conf /usr/local/redis/bin/

 

修改 redis.conf 文件，把 daemonize no 改为 daemonize yes

[root@localhost bin]# vi redis.conf



后台启动

[root@localhost bin]# ./redis-server redis.conf



 

六、设置开机启动

添加开机启动服务

[root@localhost bin]# vi /etc/systemd/system/redis.service

复制粘贴以下内容：

复制代码
[Unit]
Description=redis-server
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/redis/bin/redis-server /usr/local/redis/bin/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target

复制代码
注意：ExecStart配置成自己的路径 

 

设置开机启动

[root@localhost bin]# systemctl daemon-reload

[root@localhost bin]# systemctl start redis.service

[root@localhost bin]# systemctl enable redis.service

 

创建 redis 命令软链接

[root@localhost ~]# ln -s /usr/local/redis/bin/redis-cli /usr/bin/redis

测试 redis



 

服务操作命令

systemctl start redis.service   #启动redis服务

systemctl stop redis.service   #停止redis服务

systemctl restart redis.service   #重新启动服务

systemctl status redis.service   #查看服务当前状态

systemctl enable redis.service   #设置开机自启动

systemctl disable redis.service   #停止开机自启动


## 修改redis文件夹下redis.cong文件，在bind 127.0.0.1行前面加#注释掉这一行，使能远程连接（默认只能使用本地连接）。
## 修改密码 requirepass 123456


## 分布式环境下创建不重复且自增的ID(得到的是五位数的自增ID)
1. `RedisAtomicLong redisAtomicLong = new RedisAtomicLong(key, redisTemplate.getConnectionFactory());`
1. `long incrementAndGet = redisAtomicLong.incrementAndGet();`
1. `String orderId = String.format("%15d", incrementAndGet);`
缺点:占用带宽,且redis需要开启序列化,否则redis重启,历史自增值会丢失.



## 使用snowflake(雪花算法)
也能生成高并发情况下全局唯一ID,但是非自增,优点是不占用带宽,但是方法使用了synchorized,可能会造成线程阻塞.


## redis 配置

启动服务端
1. cd redis/bin ./redis-server

启动客户端
1. ./redis-cli

设置redis后台启动
1. daemonize yes

设置账号密码
1. requirepass 123456

客户端连接
1. auth 123456

设置redis允许IP访问
1. 注释掉 bind 127.0.0.1
1. protected-mode no ###允许外界访问
1. redis 默认16个库

redis数据结构
1. String,
1. Hash:
1. List:
存放list:lpush mylist a b c

获取整个list:lrange mylist 0 -1 

获取list长度:llen mylist


1. Set,
1. Sorted-Sets

redis持久化机制
1. 全量同步:定时(同一个周期)将数据拷贝到一个地方也就是RDB存储.(eg:save 900(s) 1(key),900内,有一个key发生变化就写RDB)
1. 增量同步:偏实时进行数据同步.(eg:appendfsync always,实时写入AOF文件,appendfsync everysec 每秒写AOF,可能丢失1秒的数据,使用buffer缓存1秒的数据)

Redis内存淘汰策略
1. 采用LRU算法,移除最近最久未使用的key.还有其它不靠谱的随机移除算法.


redis过期回调Java
1. 设置 notify-keyspace-events "Ex"
往SpringIOC注入bean, RedisMessageListenerContainer,继承KeyExpirationEventMessageListener,重写onMessage.
每次token过期都会回调这个方法.


redis事务
1. Multi  开启事务--线程不安全,其它线程也可以set 该key,对应的value取决于最后exec的value.
1. EXEC 提交事务
1. watch 监听事务
1. discard 取消提交的事务

注意:redis没有提供回滚


### Redis 缓存穿透,缓存雪崩,redis并发问题解决

#### 缓存和数据库数据一致性问题
分布式环境下非常容易出现缓存和数据库数据一致性问题,如果项目对缓存的要求是强一致性,请不要使用缓存.我们只能采取合适的策略来降低缓存和数据间数据不一致的问题,而无法保证两者间的强一致性.合适的策略有,合适的缓存更新策略,更新数据库后及时更新缓存,缓存失败增加重试机制,例如MQ模式的消息队列.

#### 缓存击穿问题
缓存击穿表示恶意用户模拟请求很多缓存中不存在的数据,由于缓存中没有,导致这些请求短时间直接落在了数据库上,导致数据库异常.导致数据库短时间超时了.(接口限流,swaager配置,读写分离)

#### 缓存雪崩问题
缓存在同一时间内大量过期,接着来的一大波请求瞬间落在了数据库中导致异常.

解决方案: 请求排队,建立备份缓存(A缓存和B缓存,A缓存设置超时时间,B缓存不设置.A缓存找不到,去B缓存找.),设置key的TTL离散一些,不要集中在某一个时刻.


#### redis特点
1. 内存数据库,速度快,也支持数据的持久化,可以将内存中的数据保存在磁盘中,重启的时候可以再次加载进行使用.
1. redis支持数据的备份,即master-slave模式的数据备份
1. 支持事务
1. 性能极高
1. 丰富的数据类型
1. redis的操作都是原子的






000