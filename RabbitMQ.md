## RabbitMQ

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









































000000000


