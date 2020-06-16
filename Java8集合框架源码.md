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

### StreamAPI的用例demo

`public static void main(String[] args) {
        Trader raoul = new Trader("Raoul", "Milan");
        Trader mario = new Trader("Mario", "Milan");
        Trader alan = new Trader("Alan", "Cambridge");
        Trader brian = new Trader("Brian", "Cambridge");
        Trader wrian = new Trader("Crian", "Cambridge");

        List<Transaction> transactions = Arrays.asList(
                new Transaction(brian, 2011, 300),
                new Transaction(raoul, 2012, 1000),
                new Transaction(raoul, 2011, 400),
                new Transaction(mario, 2012, 710),
                new Transaction(wrian, 2011, 700),
                new Transaction(alan, 2011, 950)
        );
        //1.找出2011年发生的所有交易，并按交易额排序
        Stream<Transaction> stream = transactions.stream();

        List<Transaction> collect = stream.filter(i -> i.getYear() == 2011).sorted((a, b) -> {
            if (a.getValue() >= b.getValue()) {
                return 1;
            } else {
                return 0;
            }
        }).collect(Collectors.toList());
        System.out.println(collect);
        //交易员在哪些不同的城市工作过

        //查找所有来自剑桥的交易员，并按姓名排序
        //返回所有交易员的姓名字符串，并按字母顺序排序
        List<String> collect1 = transactions.stream().map(Transaction::getTrader).map(Trader::getName).sorted((a, b) -> {
            char c = a.charAt(0);
            char d = b.charAt(0);
            Integer e = Integer.valueOf(c);
            Integer f = Integer.valueOf(d);
            if (e - f < 0) {
                return -1;
            }
            return 0;
        }).distinct().collect(Collectors.toList());

        System.out.println(collect1);

        //有没有交易员在米兰工作的？
        List<Trader> collect11 = transactions.stream().filter(i -> "Milan".equals(i.getTrader().getCity())).map(Transaction::getTrader).distinct().collect(Collectors.toList());
        System.out.println(collect11);


        Integer parallelResult1 = Stream.of(1, 2, 3).parallel().reduce(10, (x, y) -> x + y, (x, y) -> x * y);
        Stream<Integer> parallel = Stream.of(1, 2, 3).parallel();


        //打印生活在剑桥的交易员的所有交易额
        int reduce = transactions.stream().filter(i ->
                "Cambridge".equals(i.getTrader().getCity()))
                .map(Transaction::getValue).parallel()
                .reduce(0, (x, y) -> x + y);
        int reduce2 = transactions.stream().filter(i ->
                "Cambridge".equals(i.getTrader().getCity()))
                .map(Transaction::getValue)
                .reduce(0, (w, z) -> w +z+ 10);

        List<Integer> collect2 = transactions.stream().filter(i ->
                "Cambridge".equals(i.getTrader().getCity()))
                .map(Transaction::getValue).collect(Collectors.toList());
        System.out.println(reduce);
        System.out.println(reduce2);
        System.out.println(collect2);
        //所有交易中，最高的交易额是多少
        Transaction transaction = transactions.stream().max((a, b) -> {
            if (a.getValue() <= b.getValue()) {
                return -1;
            }
            return 0;
        }).get();

        System.out.println(transaction);
        List<Transaction> collect10 = transactions.stream().sorted((a, b) -> {
            if (a.getValue() >= b.getValue()) {
                return -1;
            } else {
                return 1;
            }
        }).limit(1).collect(Collectors.toList());
          System.out.println(collect10);
        
        //找到交易额最小的交易
        Transaction transaction9 = transactions.stream().min((a, b) -> {
            if (a.getValue() <= b.getValue()) {
                return -1;
            }
            return 0;
        }).get();

        System.out.println(transaction9);
    }`





### 数组与链表的区别
1. 数组：在内存中，数组是一块连续的区域。插入数据和删除数据时，目标位置后面的数据要进行移动，所以效率很低。随机读取效率很高，因为数组是连续的，知道每一个数组的内存地址，可以直接找到该地址的数据。每次定义数组大小固定，可能浪费空间，数组定义的空间不够用时，要重新定义数组，不利于扩展。

2. 双链表：在内存中，可以存任何地方，不要求连续。增删特别容易，每个节点都存放了上一个节点和下一个点。查询效率特别低，需要从第一个节点依次遍历。不需要指定大小，扩展方便。


## ArrayList
1. 默认数组大小为0，默认容量大小为10，增删查方法均未加synchorized关键字。
2. 根据索引查询，时间复杂度为O(1),根据内容查询,时间复杂度为O(n).
3. 删除元素的原理是，把需要删除的元素的后面数组往前移动，覆盖需要删除的元素，并且把最后一位设置为NULL.
4. (System.arrayCopy((array)目标数组，(int)从那个索引位置开始复制，(array)新数组，(int)删除元素的索引，(int)删除元素后面还有多少个元素))
5. 如果数组容量满了，就扩容， (newCapacity=oldCapacity+oldCapacity>>1.),每次扩容按1.5倍增长。

## Vector
1. 默认数组长度为10，增删查方法均加上了synchorized关键字。
2. 查询的时间复杂度和ArrayList一致
3. 删除元素大体相同
4. 每次扩容按照当前容量的2倍增长。

## LinkList
1. 采用数组加双向链表的方式
2. 链表是由Node节点组成。
3. 添加和删除元素的速度很快，查找元素的速度很慢，时间复杂度为O(n)


## JDK1.7 中的HashMap
1. 使用数组加单链表组成
2. hash冲突指的是，存放key的hashCode一样，equals不一样。index冲突指的是，根据key的hashCode进行移位运算得到的index(数组索引)一样。
3. 如果index冲突过多，会造成链表过长，查询效率会降低(在JDK1.7中，获取index的算法得到的结果比较离散，意思就是各个链表的长度差距不会太大)
4. 加载因子(loadFactor=0.75),默认容量(DEFAULT_CAPACITY_SIZE=16),数组容量达到(loadFactort*DEFAULT_CAPACITY_SIZE=12)后会进行扩容。(newCap=oldCap << 1)新的容量为旧容量的两倍。

注意，为什么loadFactor=0.75,而不是其它？

加载因子表示Hash表中元素的填满程度。加载因子越大，填满的元素越多，空间利用率越高，冲突的机会加大了。加载因子越小，填满的元素越少，冲突的机会越小，但空间浪费多了。

5. 致命BUG，多线程情况进行扩容会形成闭环。原因：JDK1.7 中，hashMap对链表中的数据插入采用的是头部插入法，也就是链表最前面节点的数据是最新的，在进行扩容的时候，会重新计算index(hashCode不会改变)，当HashMap把oldTab的数据移动到newTab里去的时候，源码是直接修改OldEntry对象指向的下一个Entry的指针，那么假如有另一个线程也在修改，就会形成闭环。
6. 如果key=null,那么index=0,所以key为null存储在第一个数组。

## JDK1.8 HashMap
1. 使用数组+(链表或红黑树)组成。
2. 解决了JDK1.7中扩容出现的闭环问题，采用的尾部插入法。

## HashSet 
1. 基于HashMap实现的，继承了HashMap的特点，value为一个没有用的占位符。



## HashTable
1. 和HashMap类似，只不过不能存key为null,如果key为null会返回空指针。
2. put,remove,get方法均加了synchorized关键字。多线程下会阻塞。


## JDK1.7  ConcurrentHashMap
1. 包装HashTable而成
2. 采用分片锁，默认容量为16个HashTable的数组，根据key的hashCode对数组长度取模，大大降低了多线程情况下阻塞的发生。
1. ConcurrentHashMap分段锁技术
ConcurrentHashMap分段锁的含义以及思想,ConcurrentHashMap中的分段锁称为Segment,内部拥有一个Entry数组,数组中的每个元素是一个链表;同时又是一个ReentrantLock(Segment继承了ReentrantLock).当需要put元素的时候,并不是对整个ConcurrentHashMap加锁,而是先通过hashCode来知道他要放在哪一个分段中,然后对这个分段进行加锁,所以只要当多线程put的时候,只要不是放在一个分段中,就实现了真正的并行插入.





## JDK1.8 ConcurrentHashMap
1. 删除分布式锁技术，改用CAS无锁机制+synchorized,锁的细粒度比JDK1.7更加精细。
































































ooooooooo



