# SpringCloud   
在微服务架构中,需要几个基础的服务治理组件,包括 服务注册与发现, 服务消费, 负载均衡, 断路器, 智能路由, 配置管理等,由这几个基础组件相互协作,共同组建了一个简单的微服务系统.

注意SpringBoot版本和SpringCloud版本配对的问题

## Ribbon
Ribbon是一个负载均衡器,可以很好的控制Http和Tcp的一些行为,Feign默认继承了Ribbon.

在使用Ribbon的负载均衡注解 @LoadBalanced,注意需要先启动所有的集群服务,再启动Ribbon服务,否则Ribbon不能发现所有的集群服务,导致不能轮询所有服务.

## Hystrix(断路器)
在微服务架构中,根据业务拆分的一个个服务,服务与服务之间可以相互调用,在Spring Cloud中可以用RestTemplate+Ribbon和Feign来调用,为了保证其高可用,单个服务通常会集群部署.由于网络原因或者自身的原因,服务并不能保证100%可用,如果单个服务出现问题,调用这个服务就会出现线程阻塞,此时若有大量请求涌入,Servlet容器的线程资源会被消耗完毕,导致服务瘫痪.服务与服务之间的依赖性,故障会传播,会对整个微服务系统造成灾难性的严重后果,这就是服务故障的"雪崩"效应.



## Feign 
Feign是一个声明式的伪Http客户端,它使得写Http客户端变得更简单.使用Feign,只需要创建一个接口并注解,它具有可插拔的注解特性,Feign默认继承了Ribbon,并和Eureka结合,默认实现了负载均衡的效果.整合了Hystrix,具有熔断的能力.


## Zuul(路由网关)
Zuul的主要功能就是路由转发和过滤器.路由功能是微服务的一部分,比如/api/a转发到a服务(根据注册中心所维护的服务详细地址请求对应的接口),/apu/b转发到b服务.zuul默认和Ribbon结合实现了负载均衡的问题.

Zuul不仅仅是路由,并且还能做过滤,做一些安全验证.
继承ZuulFilter,实现其提供的方法,其中:
1. filterType: pre->路由之前,routing->路由之时,post->路由之后,error->发生错误调用.
1. filterOrder:过滤的顺序
1. shouldFilter:可以写判断逻辑,是否要过滤.true 表示永远过滤
1. run:过滤器的基本逻辑.


## Spring Cloud Config
在分布式系统中,由于服务数量居多,为了方便服务配置文件统一管理,实时更新,所以需要分布式配置中心组件.在SpringCloud中,有分布式配置中心组件Spring Cloud中,有分布式配置中心组件spring cloud config,它支持配置服务放在配置服务的内存中(即本地),支持放在远程Git仓库中.分为两个角色,一是config server,二是config client.

## Spring CLoud Bus
spring cloud bus将分布式节点用轻量的消息连接起来.它可以用于广播配置文件的更改或者服务之间的通讯,也可以用于监控.选择基于RabbitMQ实现.



## Eureka源码解析
Register:服务注册
当Eureka客户端向Eureka Server注册时,它提供自身的元数据,比如IP地址,端口号,运行状况指示符URL,主页等.

Renew:服务续约
Eureka客户会每隔30秒发送一次心跳来续约,通过续约来告知Eureka Server该Eureka客户依然存在,没有出现问题.正常情况下,如果Eureka Server在90 秒没有收到Eureka客户的续约,它会将实例从其注册表中删除.

Fetch Registries:获取注册列表信息
Eureka 客户端从服务器获取注册表的信息,并将其缓存到本地.客户端使用该信息查找其他服务,从而进行远程调用.该注册表信息







## Ribbon源码解析


## Hystrix文档翻译


## Feign源码解析


## Zuul源码解析






























oooooooooo