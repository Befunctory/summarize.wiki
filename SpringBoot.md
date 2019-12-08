#### what is springboot?
springboot用来简化spring应用开发,约定大于配置,去翻从简,just run就能创建一个独立的,产品级别的应用.

#### springboot的优点
快速创建独立运行的spring项目与主流框架集成.starter自动依赖与版本控制.大量的自动配置,简化开发

#### 什么是YAML
YAML是一种人类可读的序列化语言,它通常用于配置文件.与属性文件相比,如果我们想要在配置文件中添加复杂的属性,YAML文件就更加结构化.而且更少混淆,YAML具有分层配置数据.

#### springboot常用的starter有哪些
1. spring-boot-starter-web 嵌入tomcat和web开发需要servlet与jsp支持
1. spring-boot-starter-data-jpa 数据支持
1. spring-bbot-starter-data-redis redis支持
1. mybatis-spring-boot-starter 第三方的mybatis集成

#### springboot自动装配的原理
在spring程序中,添加@SpringBootApplication或者@EnableAutoConfiguration,会自动去maven中读取 每个starter中spring.factories文件,该文件里配置了所有需要被创建spring容器中的bean.

#### 什么是Spring Boot Starter
启动器是一套方便依赖描述符,它可以放在自己的程序中,你可以一站式的获取你所需要的Spring和相关的技术,而不需要依赖描述符,通过示例代码搜索和复制粘贴的负载.

#### 常见的starter会包含那几个方面
1. 自动配置文件:根据classpath是否存在指定的类来决定是否要执行该功能的自动配置.
1. spring.factories:非常重要,指定springboot找到指定的自动配置文件.
1. endpoint:可以理解为一个admin,包含对服务的描述,界面,交互.
1. health indicator:该starter提供的健康指标.

#### springboot starter的工作原理
1. spring boot 在启动时,扫描项目所依赖的JAR包,寻找包含spring.factories文件的JAR.
1. 根据spring.factories配置加载AutoConfigure类
1. 根据@Conditional注解的条件,进行自动配置并将bean注入Spring Context

















































00000000000000