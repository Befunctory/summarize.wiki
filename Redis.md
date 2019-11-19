# Redis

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
1. String,Hash,List,Set,Sorted-Sets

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








000