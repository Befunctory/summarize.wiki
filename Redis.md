# Redis

## 分布式环境下创建不重复且自增的ID(得到的是五位数的自增ID)
1. `RedisAtomicLong redisAtomicLong = new RedisAtomicLong(key, redisTemplate.getConnectionFactory());`
1. `long incrementAndGet = redisAtomicLong.incrementAndGet();`
1. `String orderId = String.format("%15d", incrementAndGet);`
缺点:占用带宽,且redis需要开启序列化,否则redis重启,历史自增值会丢失.



## 使用snowflake(雪花算法)
也能生成高并发情况下全局唯一ID,但是非自增,优点是不占用带宽,但是方法使用了synchorized,可能会造成线程阻塞.




000