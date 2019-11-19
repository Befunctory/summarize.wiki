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








