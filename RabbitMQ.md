## RabbitMQ

### 为什么要使用MQ消息中间件
传统链式调用,是在写程序时候的一般流程,为了完成一个整体功能,会将其拆分成多个函数或子模块,比如模块A调用模块B,模块B调用模块C,模块C调用模块D,这种架构有以下集中劣势.
1. 接口之间耦合比较严重,每新增一个下游功能,都要对上游的相关接口进行改造.
1. 面对大流量并发时,容易被冲垮.每个接口模块的吞吐能力有限,这个上限能力如果是堤坝,大大量洪水来临时,容易被冲垮.
1. 存在性能问题.RPC接口基本上是同步调用,整体的服务性能遵循木桶理论,即链路中最慢的那个接口.

根据以上几个问题,在设计系统时可以明确要达到的目标:

1. 要做到系统解耦,当新的模块进来时,可以做到代码最小改动.
1. 设置流量缓冲池,可以让后端系统按照自身吞吐量进行消费,不被冲垮.
1. 强弱依赖梳理,将非关键调用链路的操作异步化,提升整体系统的吞吐能力.


### 几个常用消息中间件对比
ActiveMQ：
1. 优点：遵循JMS规范，安装方便。 
1. 缺点：有可能会丢失消息。
1. 支持协议： AMQP，OpenWire.....

RabbitMQ: 
1. 优点： 继承erlang天生的并发性，最初用于金融行业，稳定性和安全性有保障。
1. 缺点： erlang语言难度极大，不支持动态扩展。
1. 支持协议： AMQP

Kafka:
1. 优点： 依赖ZK，可动态扩展节点，高性能，高吞吐量，无限扩容，消息可指定追溯。
1. 缺点：严格的顺序机制，不支持消息优先级，不利于平台迁移。


### 投递消息与消费消息

生产者-->封装发送message消息体
Message message = MessageBuilder.withBody();
rabbitTemplate.convertAndSend(queueName, message);

消费者-->使用@RabbitListener注解监听队列,接受消息
@RabbitListener(queues = "fanout_sms_queue")
public void process(Message message, Channel channel)


### RabbitMQ五种队列
1. 简单队列:一个生产者对应一个消费者.
1. work模式:一个生产者对应多个消费者,但是只能有一个消费者获得消息.竞争消费者模式.
1. 发布/订阅模式:一个消费者先将消息发送到交换器(direct,fanout,topic,headers),交换器绑定多个队列,然后 被监听该队列的消费者所接收并消费.
1. 路由模式:生产者将消息发送到direct交换器,在绑定队列和交换器的时候有一个路由key,生产者发送的消息,会指定一个路由key,那么消息只会发送到相应key相同的队列,接着监听该队列的消费者消费消息.也就是让消费者有选择性的接收消息.
1. 主题模式:路由模式就是根据key进行完整的匹配(完全相等才发送消息),这里的通配符模式通俗的来讲就是模糊匹配.符号#表示匹配一个或多个词,符号*表示匹配一个词.







### channel.basicQos(1) 同时需要设置 channel.basicConsume(*,false,*)
指该消费者在接收到队列里的消息但没有返回确认结果之前，队列不会将新的消息分发给该消费者。队列中没有被消费者消费的消息不会被删除，还是存在于队列中。

###  channel.basicConsume(MQConnectionUtils.QUEUE, false, defaultConsumer);
第二个参数为true，标识自动应答；为false时，需要 channel.basicAck(envelope.getDeliveryTag(), false); 手动返回确认ACK消息。

###  均摊消费 和 公平消费
均摊消费：每个消费者可消费的消息数量等于消息总数/消费者数量，RabbitMQ默认就是均摊消费。

公平消费：每个消费者可消费消息的数量根据处理能力进行分配，设置basicQos和手动回执ACK确认消息即可实现。

### 交换机的四种类型
1. Direct exchange(直连交换机):是根据消息携带的路由键将消息投递给对应的队列。
1. Fanout exhcange(扇形交换机):将消息路由绑定到它身上所有的队列。
1. Topic exchange(主题交换机)和Header exchange(头交换机)由扇形交换机改造而成，只做了解。


### 通配符模式Topic
1. 此模式是在路由key模式的基础上，使用通配符来管理消费者接受消息，交换机根据绑定队列的routing key的值进行通配符匹配。
1. 符号*：只匹配一个词，例如consumer.* 可匹配 consumer.a或consumer.b
1. 符号#：可匹配一个或多个词，例如consumer.# 可匹配consumer.a.b或consumer.b.c

### RabbitMQ消息确认机制
背景：生产者发送消息出去之后，不知道到底有没有发送到RabbitMQ服务器，默认是不知道的，如果发送消息之后后面逻辑出现异常，需要撤回发出的消息，该怎么做
解决方案：
 1. AMQP 事务机制
 2. Confirm模式

SpringBoot中配置：
1. AcknowledgeMode.NONE：自动确认
1. AcknowledgeMode.AUTO：根据情况确认
1. AcknowledgeMode.MANUAL：手动确认
自动确认与手动确认模式不同，这种模式可以提供吞吐量，但是如果消费者的TCP连接或信道在超过投递之前关闭，该信息会丢失。

生产者：实现RabbitTemplate.ConfirmCallback接口确认消息是否已正确发送到Broker服务器，如未正确到达，则应该重新发送。

消费者：通过basicAck或basicNack确认消息是否已被正确消费。只有当消息被正确消费，消息才会充queue中移除。

事务模式：
1. txSelect 将当前channel设置为transactional模式
1. channel.txSelect()声明启动事务模式
1. channel.txComment()提交事务
1. channel.txRollback()回滚事务


### RabbitMQ 消息重试机制
消费者获取到消息后，调用第三方接口出现异常，需要重试。
消费者获取到消息后，内部代码抛出异常，不需要重试，需要修改代码逻辑。



### 消费者如何保证消息幂等性
背景：网络延迟传输中，消费出现异常或者延迟消费，会造成MQ进行重试补偿，可能会造成重复消费。
解决办法：使用全局MessageID判断消费方是否已经请求过。处理思路都是，把每次请求过的MessageID存入Redis(建议)，下次请求的时候，判断是否存在，如果存在，则可以认为是重复提交，不予处理。

### RabbitMQ死信队列
当一个消息发生以下情况会进入死信队列：
1. 消息被拒绝(basic.reject或basic.nack)并且requence=false
1. 消息TTL过期
1. 队列达到最大长度(队列满了，无法添加数据到ＭＱ中)

应用场景：在定义业务队列的时候，指定一个死信交换机，并绑定一个死信队列，当消息变成死信后，会发送到死信队列。

### RabbitMQ解决分布式事务
背景：A服务调用B服务，两个服务之间必须保持数据一致性，不能因为A服务或B服务异常而出现数据不一致的情况。要始终满足最终一致性原理。
注意：确认生产者一定要将数据投递到MQ服务器中(采用MQ消息确认机制)，MQ消费者能够正确消费消息，采用手动ACK的方式(注意接口幂等性)。


































000000000


