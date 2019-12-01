## Spring源码解析

### what is spring?
理念:IOC(Inversion of control,控制反转)和AOP(Aspect oriented programming,面向切面编程).每个bean与bean之间的关系交给SpringIOC容器管理.使用容器帮助我们创建对象,底层大量反射机制.

### Spring体系结构
Spring Core:主要组件是BeanFactory,创建JavaBean的工厂,使用控制反转(IOC)模式,将应用程序的配置和依赖性规范与实际的应用程序代码分开.
Spring AOP:集成了面向切面的编程功能,AOP把一个业务流程分成几部分,例如权限检查,业务处理,日志记录,每个部分单独处理,然后把它们组装成完整的业务流程,每个部分称为切面.
Spring Context:一个核心的配置文件,为Spring框架提供上下文信息.
Spring Do:Spring操作数据库的模块.
Spring ORM:Spring集成了各种ORM(Object relationship mapping,对象关系映射)框架的模块,集成Mybatis.
Spring Web:集成了各种优秀的web层框架模块(Struts,SpringMVC)

### 构建Spring环境
1. XML方式搭建:new ClassPathXmlApplicationContext("application.xml");
注解方式环境搭建:new AnnotationConfigApplicationContext(MySpringConfig.class);
1. @ComponentScan:扫描指定包下面的bean,并注入到SPringIOC容器中.其中includeFilters可以指定扫描注入使用了某个注解的bean,excludeFilters就是反着来的.
1. @Scope:默认情况Spring容器是单例的,singleton单例模式,全局有且仅有一个实例,prototype原型模式,每次获取bean都会产生一个新的对象.
1. @Lazy:表示懒加载,当真正需要引用获取的时候才会被加载,true表示懒加载,false表示为在IOC容器加载的时候被创建.
1. @Condition:是在spring4.0增加的条件注解,通过这个功能可以实现选择性的注入bean操作,首先要自定义一个MyCondition类,实现Codition接口的方法,重写里面创建bean的判断条件,返回True表示允许创建该bean.
1. @Import:是被用来整合所有在@Configuration注解中定义的配置.eg:Import(UserEntity.class)
接口ImportSelector:是spring中导入外部配置的核心接口,在SpringBoot的自动化配置和@EnableXXXX(功能性注解)都有它的存在.
1. BeanFactory:管理IOC容器中的所有Bean
1. FactoryBean:生产或修饰对象生成的工厂Bean.

### SpringBean的生命周期
1. 实例化Bean对象
1. 设置对象属性
1. 检查aware依赖
1. postProcessBefore前置处理
1. Application Aware
1. initialization() 方法执行
1. 自定义init方法执行
1. postProcessAfter 后置处理
1. 使用
1. 销毁




1. ClassPathXmlApplicationContext classPath=new ClassPathXmlApplicationContext("applicationBeans.xml");
 读取配置文件，创建IOC容器,从SpringIOC容器中获取Bean,classPath.getBean("userEntity");

2. AnnotationConfigApplicationContext applicationContext=new AnnotationConfigApllicationContext(MySpringConfig.class);
 
`@Configuration`
`public class MySpringConfig {`
    `//@Configuration 等同于配置的spring配置文件`
    `@Bean`
    `public UserEntity userEntity1() {`
        `return new UserEntity(10, "张三");`
    `}`
`}`
 applicationContext.getBean("userEntity1",UserEntity.class);

 applicationContext.getBeanDefinitionNames();该方法用于获取IOC容器中所有注入的对象





## Spring事务

1.  @EnableTransactionManagement开启事务，用于启动类上

2. @Transactional 用在方法上，指明该方法需要进行事务管理

3. 注意：事务本身就是基于AOP实现的，并且在加有@Transactional的方法内不要使用注解，否则事务会失效



## Spring循环依赖注册原理

1. 前提条件现有 ServiceA、ServiceB两个类，它们俩彼此把对方作为各自的属性。

2. Spring中的循环问题在单例的情况下，spring已经处理好了。但是在多例的情况下是无法解决循环依赖的问题。(因为在不断地创建对象，没有明确指定有那个对象)

3. 一级缓存(存放完整对象)，二级缓存(不完整对象，对象已经创建但是属性没有赋值，早期对象)，三级缓存（只初始化，没有给属性赋值对象，存放提前曝光对象）



### 深入理解SpringAOP事务的传播机制

#### 事务嵌套的概念
所谓事务嵌套就是两个事务之间相互调用.spring事务开启,或者是基于接口的或者是基于类的代理被创建(注意一定要是代理,不能手动new一个对象,并且此类有无接口都行,一定要被代理)---spring中的bean只要纳入了IOC管理都是被代理的.所以在同一个类中调用另一个有事务的方法,事务是不会起作用的.

Spring默认情况下会对运行期例外(RuntimeException),即uncheck异常,进行事务回滚.
如果需要设置遇到checked就不回滚,需要改变规则:
1. 让checked例外也回滚:在整个方法前加上@Transactional(rollBackFor=Exeption.class)
1. 让unchecked例外不回滚:@Transactional(rollBackFor=RuntimeException.class)
1. 不需要事务管理的(只查询的方法):@Transactional(propagation=Propagation.NOT_SUPPORTED)


#### 举例解析Spring嵌套事务
ServiceA#methodA(外部事务),ServiceB#methodB(外部事务)

`ServiceA{`
`void methodA(){`
`ServiceB.methodB();`
`}`
`}`

`ServiceB{`
`methodB(){`
`}`
`}`

#### spring事务传播属性
在spring的TransactionDefinition接口中一共定义了六种事务传播机制.

##### PROPAGATION_REQUIRED  支持当前事务,如果当前没有事务,就新建一个事务.(最常见的选择)
假设当前正要执行的事务不在另一个事务里,那么就起一个新的事务,比如说,ServiceB.methodB的事务级别定义为PROPAGATION_REDUIRED,那么由于执行ServiceA.methodA的时候
1. 如果ServiceA.methodA已经起了事务,这时调用ServiceB.methodB,ServiceB.methodB看到自己已经运行在ServiceA.methodA的事务内部,就不再起新的事务,这时候外部事务并且是它们共用的.所以这时,**无论ServiceA.methodA和ServiceB.methodB那个方法发生异常,methodA和methodB作为一个整体一起回滚.**
1. 如果ServiceA.methodA没有事务,ServiceB.methodB就会为自己分配一个事务.这样在ServiceA.methodA中是没有事务控制的.只是在ServiceB.methodB内的任何地方发生异常,ServiceB.methodB将会回滚,不会引起ServiceA.methodA的回滚. 


##### PROPAGATION_SUPPORTS  支持当前事务,如果当前没有事务,就以非事务进行处理
##### PROPAGATION_MANDATORY  支持当前事务,如果当前没有事务,就抛出异常.
##### PROPAGATION_REQUIRES_NEW 新建事务,如果当前存在事务,就把当前事务挂起.
启动一个新的,不依赖于环境的内部事务.这个事务将被完全commited或rollBack,而不依赖于外部事务,它拥有自己的隔离范围,自己的锁等等.当内部事务开始执行时,外部事务将会被挂起,内部事务结束时,外部事务将继续执行.
比如设计ServiceA.methodA的事务级别为PROPAGATION_REQUIRED,ServiceB.methodB的事务级别为PROPAGATION_REQUIRES_NEW,那么当执行到ServiceB.methodB的时候,ServiceA.methodA所在的事务会被挂起,ServiceB.methodB会起一个新的事务,等待ServiceB.methodB的事务执行完毕后,他才继续执行.他与PROPAGATION_REQUIRED的事务区别在于事务的回滚程度.因为ServiceB.methodB是新起的事务,那么就是存在两个不同的事务.
1. 如果ServiceB.methodB已经提交,那么ServiceA.methodA失败回滚,ServiceB.methodB是不会回滚的.
1. 如果ServiceB.methodB失败回滚,如果他抛出的异常能被ServiceA.methodA的try_catch捕获,那么ServiceA.methodA仍然可能提交;如果他抛出的异常未能被ServiceA.methodAb捕获,ServiceA.methodA事务将回滚.


##### PROPAGATION_NOT_SUPPORT  以非事务方式执行操作,如果当前存在事务,就把当前事务挂起.
当前不支持事务.比如ServiceA.methodA的事务级别是PROPAGATION_REQUIRED,而ServiceB.methodB的事务级别是PROPAGATION_NOT_SUPPORT,那么当执行到ServiceB.methodB时,ServiceA.methodA的事物挂起,而他以非事务的状态运行完,再继续执行ServiceA.methodA的事务.


##### PROPAGATION_NEVER  以非事务方式执行,如果当前存在事务,则抛出异常.
不能在事务中运行,假设ServiceA.methodA的事务级别是PROPAGATION_REQUIRED,而ServiceB.methodB的事物隔离级别是PROPAGATION_NEVER,那么ServiceB.methodB就要抛出异常了.




##### PROPAGATION_NESTED  如果当前存在事务,则在嵌套事务内执行.如果没有事务,则进行与PROPAGATION_REQUIRED类似的操作.
开始一个嵌套事务,它是已经存在事务的一个真正子事务.嵌套事务开始执行时,它将取得一个savepoint,如果这个嵌套事务失败,将会回滚到savepoint.嵌套事务是外部事务的一部分,只有外部事务结束后它才会被提交.
比如我们设计的ServiceA.methodA的事务级别为PROPAGATION_REQUIRED,ServiceB.methodB的事务级别为PROPAGATION_NESTED,那么当执行到ServiceB.methodB的时候,ServiceA.methodA所在的事务就会挂起,ServiceB.methodB会起一个新的子事务并设置savepoint,等待ServiceB.methodB的事务执行完成后,他才继续执行.因为ServiceB.methodB是外部事务的子事务,那么:
1. 如果ServiceB.methodB已经提交,那么ServiceA.methodA失败回滚,ServiceB.methodB也将回滚.
1. 如果ServiceB.methodB失败回滚,如果Service.methodA能捕获methodB的异常,那么methodA可能提交,反之methodA事务回滚.
1. PROPAGATION_REQUIRED 完全是一个新的事务,它与外部事务相互独立.
1. PROPAGATION_NESTED 则是外部事务的子事务,如果外部事务commited,嵌套事务也会commited,同样适用于RollBack.

#### 在spring中使用PROPAGATION_NESTED的前提,设置TransactionManager的nestedTransactionAllowed属性为true,该属性默认为false.



### Spring的优点
spring属于低侵入式设计,代码污染极低,降低组件的耦合性,Spring提供了AOP技术(安全,事务,日志,权限),对主流框架的支持.

### BeanFactory和ApplicationContext有什么区别
BeanFactory和ApplicationFactory是Spring的两大核心接口,都可以当做Spring的容器.其中ApplicationContext是BeanFactory的子接口.

BeanFactory:是Spring最底层的接口,包含了各种Bean的定义,读取Bean配置文档,管理bean的加载,实例化,控制bean的生命周期,维护bean之间的依赖关系.ApplicationContext接口是BeanFactory的衍生.

BeanFactory采用的是延迟加载形式来注入Bean,即只有在使用某个Bean的时候(调用getBean()),才对该Bean进行加载实例化.

ApplicationContext:它是在容器启动时,一次性创建了所有的Bean.

#### Spring的自动装配
在spring中,对象无需自己查找或创建与其关联的其它对象,由容器负责把需要相互协作的对象引用赋予各个对象,使用Autowire来配置自动装配模式.

Autowired和Resource之间的区别
1. Autowired默认是按照类型装配注入的,默认情况下它要求依赖对象必须存在.
1. Resource默认是按照名称来装配注入的,只有当找不到与名称匹配的bean才会按照类型装配注入.


#### Spring框架用到了哪些设计模式
工厂模式:BeanFactory就是简单工厂模式的体现,用来创建对象的实例.
单例模式:Bean默认为单例模式.
代理模式:AOP用到了JDK动态代理和CGLIB字节码生成技术.
模板方法:用来解决重复代码的问题.
观察者模式:定义对象间一种一对多的依赖关系,当一个对象的状态发生改变时,所有依赖于它的对象都会得到通知后自动更新(ApplicationListener).


#### Spring事务的实现方式和实现原理
Spring事务的本质其实就是数据库对事务的支持,没有数据库对事务的支持,spring是无法提供事务功能的.真正的数据库层的事务提交和回滚是通过binlog或者redo log实现的.

spring支持编程式事务管理和声明式事务管理:
1. 编程式事务管理使用TransactionTemplate
1. 声明式事务管理建立在AOP之上,其本质是通过AOP功能,对方法前后进行拦截,将事务处理的功能编织到拦截的方法中,也就是在目标方法之前加入一个事务,在执行完目标方法之后根据执行情况提交或回滚事务.
1. 声明式事务优缺点:非侵入式的开发方式,使业务代码不受污染;缺点:最细粒度只能作用到方法级别,无法做到像编程式事务那样可以作用到代码块级别.

#### Spring中事务的隔离级别?
1. ISOLATION_DEFAULT:这是个PlatformTransactionManager默认的隔离级别,使用数据库的默认隔离级别
1. ISOLATION_READ_UNCOMMITTED:读未提交,允许另外一个事务可以看到这个事务未提交的数据.
1. ISOLATION_READ_COMMITTED:读提交,保证一个事务修改后的数据提交后才能被另一个事务读取,而且能看到该事务对已有记录的更新.
1. ISOLATION_REPETABLE_READ:可重复读,保证一个事务修改的数据提交后才能被另一个事务读取,但是不能看到该事务对已有记录的更新.
1. IOSLATION_SERIZALIABLE:一个事务在执行的过程中,完全看不到其它事务对数据库所做的更新.


#### Spring框架提供了5种不同标准的事件
分别是:上下文更新事件,上下文开始事件,上下文停止事件,上下文关闭事件,请求处理事件.

#### SpringAOP里面的几个名词
1. 切面(Aspect):被抽取的公共模块,可能会横切多个对象,在普通类中以@Aspect注解来实现.
1. 连接点(Join Point):指方法,在Spring AOP中,一个连接点 总是 代表一个方法的执行.
1. 通知(Advice):在切面的某个特定的连接点(Join Point)上执行的动作,包括 around,before,after等通知.
1. 切入点(PointCut):切入点是指 我们要对哪些Join Point进行拦截的定义,通过切入点表达式,指定拦截的方法,比如指定拦截add*,search*.
1. 目标对象(Target Object):被一个或者多个切面所通知的对象,也有人把它叫做被通知对象,SpringAOP是通过运行时代理实现的,这个对象永远是一个被代理的对象.
1. 织入(Weaving):指把增强应用到目标对象来创建新的代理对象的过程.Spring是在运行时完成织入的.


#### 两阶段提交协议,三阶段提交协议解决分布式事务一致性问题
##### 分布式数据一致性
在分布式系统中,为了保证数据的高可用,通常会将数据保留多个副本(replication),这些副本会放在不同的物理机上.
##### 什么是数据一致性
在数据有多份副本的情况下,如果网络,服务器或者软件出现故障,会导致部分副本写入失败,这就造成各个副本之间的数据不一致,数据内容冲突.
##### CAP理论
1. Consistency:一致性,这个和数据库ACID的一致性一致.而数据库的ACID关注的是在一个事务内,对数据的一些约束.系统在执行过某项操作后任然处于一致的状态.在分布式系统中,更新操作执行成功后所有的用户都应该读取到最新值.
1. Availability:可用性,每一个操作总是能够在一定时间内返回结果,需要注意 一定时间 和 返回结果 .一定时间是指,系统结果必须在给定时间内返回.返回结果是指,系统返回操作成功或操作失败的结果.
1. Partition Tolerance:分区容忍性,是否可以对数据进行分区.这时考虑到性能和可伸缩性.

##### 数据一致性模型
一些分布式系统通过复制数据来提高系统的可靠性和容错性,并且将数据的不同副本存放在不同的机器.
强一致性:当更新操作完成之后,任何多个后续进程或者线程的访问都会返回最新的更新过的值.这种实现需要牺牲可用性.
弱一致性:系统并不保证进程或者线程的访问都会返回最新的更新过的值.系统在数据写入成功之后,不承诺可以立即读到最新写入的值,也不会承诺多久之后可以读到.
最终一致性:是弱一致性的一种特例.

#### 两阶段提交协议
两阶段提交协议是协调所有分布式原子事务参与者,并决定提交或回滚的分布式算法.

1. 协议参与者
在两阶段提交协议中,系统一般包含两类机器(或节点):一类为协调者,另一类为事务参与者(数据副本的个数),

1. 两个阶段的执行
请求阶段:协调者将通知事务参与者准备提交或取消事务,然后进入表决过程.在表决过程中,参与者将告知协调者自己的决策,同意或取消.
提交阶段:协调者将基于第一个阶段的投票结果进行决策,提交或取消.当且仅当所有参与者同意提交事务,协调者才通知所有的参与者提交事务,否则通知所有参与者取消事务.

两阶段提交的缺点:
1. 同步阻塞的问题.执行过程中,所有参与节点都是事务阻塞型的.
1. 单点故障,由于协调者的重要性,一旦协调者发生故障,参与者会一直阻塞下去.
1. 数据不一致,当协调者向参与者发送commit指令时,如果发生了网络异常,可能会造成部分参与者未提交事务,从而造成事务不一致的情况.

两阶段提交协议无法解决的问题:
1. 两阶段无法保证事务执行的完整性.

#### 三阶段提交协议
三阶段提交协议在协调者和参与者中都引入了超时机制,并且把两阶段提交协议的第一个阶段拆分成两步:询问,然后再锁资源,最后真正提交.

三个阶段的执行:
1. CanCommit阶段:协调者向参与者发送commit请求,参与者可以提交就返回Yes响应,否者返回No响应.
1. PreCommit阶段:coordinator根据cohort的反应情况来决定是否可以继续事务的PreCommit操作.如果所有的cohort都返回的是Yes响应,那么就会进行事务的预提交,如果参与者返回了一个No,那么就中断事务.
1. DoCommit阶段:该阶段进行真正的事务提交.一切顺畅,执行提交,异常或响应超时,中断异常.


三阶段提交协议与两阶段提交协议的不同:

对于协调者和参与者都设置了超时机制(在2PC中,只有协调者拥有超时机制,即如果在一定时间内没有收到参与者的消息则默认失败);而三阶段提交协议多了预提交阶段,PreCommit是一个缓冲,保证了在最后提交阶段之前各参与节点的状态是一致的.

三阶段提交协议的缺点:

无法保证数据一致性.































0000000000





