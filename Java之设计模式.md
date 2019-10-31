## 设计模式六大原则
### 开闭原则（open close principle）
对扩展开放，对修改关闭，需要使用接口和抽象类。(尽量新增类，不要修改原有的类)
### 里氏代换原则（liskov substitution principle）
任何基类出现的地方，子类一定可以出现，是继承复用的基石，是对实现抽象化饿具体步骤的规范，是对开闭原则的补充。需要使用封装，继承，多态。
### 依赖倒转原则（Dependence Inversion Principle）
开闭原则的基础，面向接口编程，依赖于抽象而不是具体。
### 接口隔离原则（interface segregation principle）
使用多个隔离的接口，比使用单个接口要好。（降低类之间耦合度的意思）
### 迪米特法则（最少知道原则）（demeter principle）
一个实体 应该尽量少的与其他实体发生相互作用，是的系统功能模块相对独立。
### 单一职责原则 （single responsibility principle）
一个类只负责一项职责，尽量做到类只有一个行为引起变化。


##  策略模式

每一个if判断可以理解为一个策略，父接口定义一个公共行为方法，所有的策略继承该接口并实现该方法。

### 优点：
根据需要自由选择适合的策略

避免使用多重条件判断（如果算法过多就会出现多种相同条件的判断，很难维护）

扩展性好（增减策略很容易）

### 缺点：

每增加一个策略只能增加类，每一个策略类复用性很低

所有的策略对外暴露


## 责任链模式

### 定义
使多个对象都有机会处理请求，从而避免了请求的发送者和接受者之间的耦合关系。将这些对象连成一条链，并沿着该链传递该请求，直到有对象处理它为止，其过程实际上就是一个递归调用

### 优点
动态组合，请求者和接受者解耦。（处理任务的各个组件间完全解耦）

### 缺点
产生很多细粒度的对象；可能会出现某个请求没有职责对象处理它。


## 模版模式

###定义
定义了一个操作中的算法的骨架，而将部分步骤的实现在子类中完成。模版方法是所有设计模式中最常见之一，是基于继承的代码复用的基本技术，没有关联关系。

### eg
多个对象相同的行为封装成一个抽象方法，交由不同的子类对象去实现。 


### 优点
模版方法通过把不变的行为搬移到超类，去除了子类中重复的代码。子类实现算法的某些细节，有助于算法的扩展。通过一个父类 调用子类实现的操作，通过子类扩展增加新的行为，符合“开放-封闭原则”

### 缺点 
每个不同的实现都需要定义一个子类，这会导致类的个数的增加，设计更加抽象。


## 装饰模式

### 定义
* 在不改变原有对象的基础上附加功能，相比生成子类更灵活。
* 抽象组件：定义一个抽象接口，来规范准备附加功能的类。
* 具体组件：将要被附加功能的类，实现抽象构建角色接口。
* 抽象装饰者：持有对具体构件角色的引用并定义与抽象构件角色一致的接口。
* 具体装饰：实现抽象装饰者角色，负责对具体构件添加额外的功能。

### 优点
可以不改变原有对象的情况下动态扩展功能，可以使扩展的多个功能按想要的顺序执行(使用super.service(),使得程序由上往下执行),以实现不同的效果。

### 缺点
更多的类，使程序更复杂。


## 代理模式

应用场景：SpringAOP、日志收集、权限控制、过滤器、RPC远程调用

### 定义
* 为其他对象提供一种代理以控制对这个对象的访问。(开闭原则，增加功能)
* 代理模式实现原理：主要包含三个角色，即抽象主体角色(Subject)、委托类角色(被代理角色，proxied)、以及代理角色(Proxy)
* 抽象主体角色：可以是接口，也可以是抽象类。
* 委托类角色：真是主体角色，业务逻辑的具体执行者。
* 代理类角色：内部含有对真实对象RealSubject的引用，负责对真实主体角色的调用，并在真实主体角色处理前后做预处理和后处理。

* 代理模式分为静态代理和动态代理

* 静态代理：所谓静态就是在程序运行前就已经存在代理类的字节码文件，代理类 和委托类的关系在运行前就确定了，自己手写代理类就是静态代理。（继承方式或实现接口的方式）

* 动态代理：在实现阶段不用关心代理类，而在运行阶段才指定 哪一个对象。动态代理类的源码是在程序运行期间有JVM根据反射等机制动态生成的。
(JDK动态代理和CGLIB动态代理)

* JDK动态代理步骤：
 * 创建被代理的接口和类
 * 实现InvocationHandler 接口，对目标接口声明的所有方法进行统一的处理
 * 调用Proxy的静态方法，创建代理类和生成相应的代理对象。

`public class JdkInvoactionHandler implements InvocationHandler {`

    `/**`
     `* 代理的目标对象`
     `*/`
    `public Object target;`


    `public JdkInvoactionHandler(Object target) {`
        `this.target = target;`
    `}`


    `@Override`
    `public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {`

        `System.out.println(">>>日志收集开始");`

        `Object result = method.invoke(target, args);`

        `System.out.println(">>>日志收集结束");`
        `return result;`
    `}`


    `/**`
     `* 获取代理对象的接口`
     `* @param <T>`
     `* @return`
     `*/`
    `public <T> T getProxy() {`

        `return (T) Proxy.newProxyInstance(target.getClass().getClassLoader(), target.getClass().getInterfaces(), this);`
    `}`


`}`


main实现


`        JdkInvoactionHandler jdkInvoactionHandler = new JdkInvoactionHandler(new OrderServiceImpl());`

        `OrderService proxy = jdkInvoactionHandler.getProxy();`

        `proxy.order();`




* CGLIB动态代理
Cglib是一个强大的、高性能、高质量的代码生成类库。它可以在运行期间扩展JAVA类与实现JAVA接口。其底层实现是通过ASM字节码处理框架来转换字节码并生成新的类。大部分功能实际上是ASM所提供的，cglib只是封装了ASM，简化了ASM操作，实现了运行期间生成新的class.

CGLIB代理实现：
实现MethodInterceptor接口的interceptor方法后，所有生成的代理方法都调用这个方法。intercept方法的具体参数有：（method 目标方法实例 
(通过反射获取的目标方法实例)；args 目标方法的参数；proxy 代理类的实例）

`public class CglibMethodInterceptor implements MethodInterceptor {`
    `@Override`
    `public Object intercept(Object o, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {`

        `System.out.println("cglib>>>日志开始收集");`

        `Object result = methodProxy.invokeSuper(o, args);`

        `System.out.println("cglib>>>日志收集结束");`


        `return result;`
    `}`
`}`



main方法调试

`//cglib动态代理的实现方式`
        `System.setProperty(DebuggingClassWriter.DEBUG_LOCATION_PROPERTY, "D:\\code_temp");`

        `CglibMethodInterceptor cglibMethodInterceptor = new CglibMethodInterceptor();`

        `Enhancer enhancer = new Enhancer();`

        `//设置代理类的父类`
        `enhancer.setSuperclass(OrderServiceImpl.class);`

        `//设置回调对象`
        `enhancer.setCallback(cglibMethodInterceptor);`

        `//创建代理对象`
        `OrderServiceImpl orderServiceImpl = (OrderServiceImpl) enhancer.create();`


        `orderServiceImpl.order();`



### 静态代理与动态代理的区别

静态代理需要自己写代理类，而动态代理不需要写代理类。


### JDK动态代理与CGLIB动态代理实现的区别
JDK的动态代理使用Java 的反射技术生成动态代理类，只能代理实现了接口的类，没有实现接口的类不能实现动态代理。

CGLIB动态代理，运行时动态的生成一个被代理的子类(通过ASM字节码处理框架实现)，子类重写了被代理类中所有非final方法，在子类中采用方法拦截的技术拦截所有父类方法的调用，不需要被代理类对象实现接口，从而CGLIB动态代理效率比Jdk动态代理反射技术效率要高。

## 观察者模式

### 定义

官方：在对象之间定义了一对多的依赖，当一个对象改变状态，依赖他的对象会收到通知并自动更新。

白话文：其实就是发布订阅模式，发布者发布消息，订阅者订阅消息，订阅了就能收到消息。把所有的观察者放在一个容器里面，一旦有消息需要通知，遍历该容器，依次发送消息。

实现方式：
1. 自定义主题、观察者，遍历观察者所在的容器(list集合)群发消息
1. 继承JDK自带的Observable,修改父类的状态为群发
1. 继承spring自带的ApplicationEvent,再调用ApplicationContext的publishEvent方法给所有观察者推送消息


应用场景： Zookeeper事件通知节点、消息订阅通知、注册分布式配置中心


 ## 外观模式(门面模式)

官方：它隐藏了系统的复杂性，为子系统中的一组接口提供了一个统一的访问接口，这个接口使得子系统更容易被访问或者使用

白话文：就是把(eg:在controller里面)一串很长的代码，根据业务逻辑，把它们封装成不同的服务(service)，由一个接口统一调用所有的服务，使得代码的可阅读性更加优雅。


## 状态模式

官方：状态模式允许一个对象在其内部状态改变的时候改变其行为。这个对象看上去就像是改变了它的类一样。

状态模式与策略模式的区别：
1. 状态模式重点在各状态之间的切换从而做不同的事情，而策略模式更加侧重于根据具体的情况选择策略，并不涉及切换
1. 状态模式在不同的状态下做的事情不同(eg:订单、交易、支付状态)，而策略模式都是做的是同一件事(eg:聚合支付平台 支付宝、微信、银联支付)






