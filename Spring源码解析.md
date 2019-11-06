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
