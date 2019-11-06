## Spring源码解析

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








