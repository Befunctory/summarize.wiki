## 前言

#### 何为分布式，何为集群？？？
1. 分布式：将一个业务拆分成多个子业务，分别部署在多个服务器上
1. 集群：同一个业务，部署在多个服务器上

#### 分布式和微服务的联系
微服务是架构设计方式,分布式是系统部署方式.

1. 微服务: 就是很小的服务,小到一个服务只对应一个单一的功能,只做一件事,服务之间可以通过RPC来相互交互.所有的服务可以部署在一台服务器上,也可以部署在多台服务器上.
1. 分布式:顾名思义是将服务或项目部署在不同的机器上,一个服务可能只负责几个功能,是一种面向SOA架构(面向服务)的,服务之间也是通过RPC来交互的.
1. 微服务相比分布式服务来说:它的粒度更小,服务之间耦合度更低,每个微服务由独立的小团队负责,因此敏捷性更高;缺点:服务粒度小,数量大,后期运维很难.
1. 微服务的优势:每个服务聚焦一个指定的业务功能或需求,小团队敏捷开发,微服务是松耦合的,无论是在开发阶段还是部署阶段都是独立的,微服务只是业务逻辑的代码,不会和HTML,CSS或其它界面组件混合.
1. 微服务的缺点:复杂且难以管理,跟踪问题难,服务数量增加,管理复杂性增加.

#### SOA服务架构和微服务架构的区别
1. 首先SOA和微服务是一个层面的东西,一个谈的是架构风格和方法,一个谈的是实现工具或组件.
1. SOA(Service Oriented Architecture)面向服务的架构:它是一种设计方法,其中包含多个服务,服务之间通过相互依赖最终提供一系列的功能.一个服务通常以独立的形式存在于操作系统中,各个服务之间通过网络调用.
1. 微服务架构:其实和SOA架构类似,微服务是在SOA上做的升华,微服务架构强调的一个重点是 业务需要彻底的组件化和服务.


# SpringCloud   
在微服务架构中,需要几个基础的服务治理组件,包括 服务注册与发现, 服务消费, 负载均衡, 断路器, 智能路由, 配置管理等,由这几个基础组件相互协作,共同组建了一个简单的微服务系统.

注意SpringBoot版本和SpringCloud版本配对的问题

## Eureka与Zookeeper对比
在CAP理论中,zk更看重C和P,即一致性和分区容错性.而Eureka更在意的是A和P,A为高可用.zk中有master和fllower区别,而进入选举模式时,就无法正常对外提供服务.但Eureka中,集群是对等的,地位是对等的,虽不能保证一致性,但至少可以提供注册服务.




### 简单使用
1. 开启EurekaServer--->@SpringBootApplication  @EnableEurekaServer
1. 开启EurekaClient--->@SpringBootApplication  @EnableEurekaClient @RestController
1. 开启Feign--->@SpringBootApplication @EnableEurekaClient @EnableDiscoveryClient @EnableFeignClients
@FeignClient(value = "服务接口名称",fallback = "熔断类") @RestController
1. 开启Ribbon--->@EnableDiscoveryClient @EnableEurekaClient @SpringBootApplication @EnableHystrix @RestController   @HystrixCommand(fallbackMethod = "熔断机制调用服务降级的方法")
1. 开启ZUUL--->配置文件指定需要转向的服务地址(作用:隐藏真实服务器的IP地址)





## Eureka
各个服务启动时,Eureka Client都会将服务注册到Eureka Server ,并且Eureka Client还可以反过来从Eureka Server拉取注册表,从而知道其它服务在哪里.


## Ribbon
Ribbon是一个负载均衡器,可以很好的控制Http和Tcp的一些行为,Feign默认继承了Ribbon.

在使用Ribbon的负载均衡注解 @LoadBalanced,注意需要先启动所有的集群服务,再启动Ribbon服务,否则Ribbon不能发现所有的集群服务,导致不能轮询所有服务.

## Hystrix(断路器)
发起请求是通过Hystrix的线程池走的,不同的服务走不同的线程池,实现了不同服务调用的隔离,避免了服务雪崩的可能.在微服务架构中,根据业务拆分的一个个服务,服务与服务之间可以相互调用,在Spring Cloud中可以用RestTemplate+Ribbon和Feign来调用,为了保证其高可用,单个服务通常会集群部署.由于网络原因或者自身的原因,服务并不能保证100%可用,如果单个服务出现问题,调用这个服务就会出现线程阻塞,此时若有大量请求涌入,Servlet容器的线程资源会被消耗完毕,导致服务瘫痪.服务与服务之间的依赖性,故障会传播,会对整个微服务系统造成灾难性的严重后果,这就是服务故障的"雪崩"效应.



## Feign 
基于Feign的动态代理机制,根据注解和选择的机器,拼接请求URL地址,发起请求.Feign是一个声明式的伪Http客户端,它使得写Http客户端变得更简单.使用Feign,只需要创建一个接口并注解,它具有可插拔的注解特性,Feign默认继承了Ribbon,并和Eureka结合,默认实现了负载均衡的效果.整合了Hystrix,具有熔断的能力.


## Zuul(路由网关)
Zuul的主要功能就是路由转发和过滤器.路由功能是微服务的一部分,比如/api/a转发到a服务(根据注册中心所维护的服务详细地址请求对应的接口),/apu/b转发到b服务.zuul默认和Ribbon结合实现了负载均衡的问题.

网关有很多好处,统一的降级,限流,认证授权,安全等等.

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
Eureka 客户端从服务器获取注册表的信息,并将其缓存到本地.客户端使用该信息查找其他服务,从而进行远程调用.该注册表信息定期(每30秒钟)更新一次.每次返回注册列表信息可能与Eureka客户端的缓存信息不同,Eureka客户端自动处理.如果由于某种原因导致注册列表信息不能及时匹配,Eureka则会获取重新获取整个注册表信息.Eureka服务器缓存注册表信息,整个注册表以及每个应用程序的信息进行了压缩,压缩的内容和每压缩的内容完全相同.Eureka客户端和Eureka服务端可以使用JSON/XML格式进行通讯.在默认的情况下,Eureka客户端使用JSOn的方式来获取注册列表的信息.

Cancel:服务下线
Eureka客户端在关闭时向服务器发送取消请求.发送请求后,该客户端实例信息将从服务器实例注册表中删除.

Eviction:服务剔除
在默认的情况下,当Eureka客户端连续90秒没有向Eureka服务器发送服务续约,即心跳,Eureka服务器会将该服务实例从服务注册列表中删除,即服务踢出.

#### Eureka自我保护机制
在默认配置中,Eureka Server在默认90秒内没有得到客户端的心跳,则注销该实例,但是往往因为微服务跨进程调用,网络通信会面临着各种问题,比如微服务状态正常,但是网络分区故障时,Eureka Server注销服务实例,则会让大部分微服务不可用,这很危险,因为服务明明没有问题.
   为了解决这个问题,Eureka 有自我保护机制,通过在Eureka Server配置如下参数,可启动保护机制:
  ** eureka.server.enable-self-preservation=true**
它的原理是,当EurekaServer节点在短时间内丢失过多的客户端时,那么这个节点将进入自我保护模式,不再注销任何服务,当网络故障恢复后,该节点会自动退出自我保护模式.

#### Eureka高可用集群
理论上来讲,因为服务消费者本地缓存了服务提供者的地址,即使Eureka Server宕机,也不会影响服务之间的调用,但是一旦服务新上线,已经缓存在本地的服务提供者不可用了,服务消费者也无法知道,所以保证EurekaServer的高可用还是很有必要的.





## Ribbon源码解析
Ribbon中一个非常重要的组件LoadBalancerClient,它作为负载均衡的一个客户端.LoadBalancerClient是一个接口,继承了ServiceInstanceChooser,主要有一个方法choose,用来根据serviceId来获取ServiceInstance.LoadBalanceClient的实现类,这个类是非常重要的一个类,最终的负载均衡请求处理,由它来处理.

RestTemplate是如何和Ribbon结合的?为什么在RestTemplate加一个注解@LoadBalancer就可以开启负载均衡?
解密:LoadBalancerAutoConfiguration类,即LoadBalancer自动配置类,在该类中维护了一个被@LoadBalanced修饰的RestTemplate对象的List,增加了拦截器LoadBalancerInterceptor,用于实时拦截,在该类中实现负载均衡.

## Feign源码解析
feign是一个伪客户端,即它不做任何请求处理,Feign通过处理注解生成的request,从而实现简化HTTP API开发项目,开发人员可以使用注解的方式定制request api模版,在发送Http Request之前,feign通过处理注解的方式替换掉request模版中的参数,这种实现方式更为直接,可理解.
通过包扫描注入FeignClient的bean,首先检查启动类配置上是否有@EnableFeignClients注解,如果有该注解,则开启包扫描.然后注入到IOC容器中,

Client组件,非常重要,Feign最终发送request 请求以及接收response响应,都是由Client组件完成的.由HttpURLConnection实现网络请求,另外还支持HttpClient,OKHttp.

feign的负载均衡是怎样实现的呢?
向容器注入的是LoadBalancerFeignClient,即负载均衡客户端.最后Client被封装到LoadBalanceClient类,这个类结合Ribbon做到了负载均衡.

## Hystrix文档翻译
### 什么是Hystrix
在分布式系统中,服务与服务之间的依赖错综复杂,一种不可避免的情况就是某些服务将会出现失败,Hystrix是一个库,它提供了服务与服务之间的容错功能,主要体现在延迟容错和容错功能,从而做到控制分布式系统中的联动故障,Hystrix通过隔离服务的访问点,阻止联动故障,并提供故障的解决方案,从而提高分布式系统的弹性.
### Hystrix解决了什么问题
在高并发的情况下,单个服务的延迟,可能会导致整个服务出现故障,更为糟糕的是该故障服务,会导致其他的服务出现负载饱和,资源耗尽,直到不可用,从而导致整个分布式系统都不可用,这就是雪崩.这些故障包括,网络连接失败或降级,服务和服务器失败或变慢,新的库或服务部署会改变行为或性能特征,客户端有错误.
### Hystrix设计原则
1. 防止单个服务的故障,耗尽整个系统服务容器(eg:tomcat)的线程资源.
1. 减少负载并快速失败,而不是排队.
1. 在可行的情况下提供回退以保护客户免受故障.
1. 使用隔离器技术(隔板,泳道,断路器模式)来限制任何一个依赖的影响.
1. 通过近乎实时的指标,监控和警报来优化发现故障的时间.
1. 保护整个依赖客户端执行中的故障,而不仅仅是在网络流量上进行保护降级,限流.

### Hystrix是怎么实现它的设计目标?
通过HystrixCommand或者HystrixObservableCommand将所有的外部系统(或者称为依赖)包装起来,整个包装对象是单独运行在一个线程中.
超时请求应该超过你自定义的阈值
为每个依赖关系维护一个小的线程池(或信号量),如果它变满了,那么依赖关系的请求将立即被拒绝,而不是排队等待.
打开断路器可以在一段时间内停止对特定服务的所有请求,如果服务的错误百分比通过阈值,手动或自动的关闭 断路器.
当请求被拒绝,连接超时或断路器打开,直接执行fallBack逻辑.
近乎实时的监控指标和配置变化.



## Zuul源码解析
在zuul中,整个请求的过程是这样的,首先将请求给zuulServlet处理,zuulServlet中有一个zuulRunner对象,该对象初始化了RequestContext,作为存储整个请求的一些数据,并被所有的zuulFilter共享.zuulRunner中还有FilterProcessor.FilterProcessor作为执行所有ZuulFilter的管理器.加载filter,有了这些Filter之后,zuulFilter首先执行的pre类型的过滤器,再执行route类型的过滤器,最后执行post类型的过滤器,如果在执行者这些过滤器有错误的时候则会执行error类型的过滤器,执行完这些过滤器,最终将请求的结果返回给客户端.
### 如何在zuul上做日志处理
由于zuul作为api网关,所有请求都经过这里,所以在网关上,可以做请求相关的日志处理.需要写一个ZuulFilter,它应该是在请求发送给客户端之前处理,并且在route过滤器路由之后,在默认的情况下,这个过滤器的order应该为500-1000之间,RequestContext,在请求的生命周期里,这个对象存储了整个请求的所有信息.






























oooooooooo