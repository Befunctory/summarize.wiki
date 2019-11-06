## Java8十大新特性
1. Jdk重大革命，推出，switch中使用switch,Java8发生的重大革命，推出了Lambda,函数编程等。

2. interface中可以定义方法体，用关键字default或static修饰即可。其中default修饰的方法可被子类重写，static属于类方法，不可被子类重写。

3. 函数式接口，在接口类上加上@FunctionInterface，该接口中只能声明一个抽象接口(函数式编程的规定)

eg:
`@FunctionalInterface`
`public interface FunctionInterface {`
    `String FirstFunctionInterface();`
`}`


`FunctionInterface functionInterface = new FunctionInterface() {`
            `@Override`
            `public String FirstFunctionInterface() {`
                `return "this is lx first function interface";`
            `}`
        `};`

`String s = functionInterface.FirstFunctionInterface();`
`System.out.println(s);`

4. Lambda表达式的用法： Lambda 左边(参数)->右边主体内容

eg:

`FunctionInterface functionInterface=()->{`
           `return "lambda use this interface";`
        `};`
`System.out.println(functionInterface.firstFunctionInterface());`



修改函数式接口的方法为

`void firstFunctionInterface(String name,int age);`

`FunctionInterface functionInterface = (name, age) -> {`
            `System.out.println("this is my name :" + name + " and my age is :" + age);`
        `};`
`functionInterface.firstFunctionInterface("lx", 22);`

5.  应用场景：
 多线程： 

`new Thread(() -> System.out.println(Thread.currentThread().getName() + " this is a new child thread")).start();`

 foreach:

`List<String> list = new ArrayList<>();`
        `list.add("111");`
        `list.add("222");`
        `list.add("333");`
        `list.forEach(s -> System.out.println(s));`


6. 方法的引用：可以看作是调用特定方法的Lambda的一种快捷写法

eg:

`public class ThreadSendMsg{`

    `public static void send() {`
        `System.out.println("this is a send message function");`
    `}`
`}`


 `new Thread(ThreadSendMsg::send).start();`


`public class ThreadSendMsg {`
    `public ThreadSendMsg() {`
        `System.out.println("无参构造函数");`
    `}`
    `public void send() {`
        `System.out.println("this is a send message function");`
    `}`
`}`

` new Thread(ThreadSendMsg::new).start();`


7. 



