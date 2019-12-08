
### 缘由，由 float a=0.1f float b=0.1f  a==b??? 引起的血案!

首先-128-127的缓存只对Integer.valueof()起作用,超过这个范围（eg:Integer i=128）就会在堆里开辟一块新的地址存放，而 Integer i2=new Integer(any number)始终会在堆里开辟一块新的地址。
而float,double却没有缓存的概念，因此得出结论===》数据类型的赋值都是放在栈里，而包装类的赋值（valueof,new）都是放在堆里，但是Integer的valueof有点特殊，因为有个缓存范围。

## jvm

栈区：用于存储对象引用和基本数据类型（每个栈的数据都是私有的）

方法区：class文件、static变量、方法、静态区

堆区：一切new出来的对象,数组，（被所有线程共享）

`String a="abc"; ----->这个"abc"存储在栈中，可被多个变量共享。`
`String b=new String("abc");------->这个"abc"存储在堆中。`


`eg:Integer i=N;如果N在(-128-127)这个区间，那么N这个值是存放在栈中，其余情况是放在堆中。`
但是如果在 -128-127 之间，那么这两个对象是相等的，因为有缓存。其余对象都是false。
int与Integer相比较，只要值相等，那么 == 就永远相等，因为Integer会自动拆箱。

`eg:`
`String a="abc"; String b="abc";   a==b?  //true`
`String c=new String("abc"); String d=new String("abc");   String e=c; `
  
c==d?//false        

c==e?//true 
因为c和e指向堆中的同一个 "abc"`

# Java并发包之concurrent

### CountDownLatch :
定义，等待多个线程执行完毕后，继续续执行主线程的任务。
API（通过countdownlatch设置阻塞的线程数量，然后当每个线程执行完毕后countdown）
当latch 的getcount等于0的时候，主线程的await被释放，继续往下面执行，
否则一直等待down的值变为0，或者也可以设置timeout,超过这个时间则不再等待。
 

 public class TestA {

    public static void main(String[] args) {
        int M = 10;
        CountDownLatch down = new CountDownLatch(M);

        try {
            for (int i = 0; i < M; i++) {
                Thread thread = new Thread(new TestB(down));
                thread.start();
                try {
                    Thread.sleep(1000);
                } catch (Exception e) {

                }

            }
            down.await();

        } catch (Exception e) {
            e.printStackTrace();
        }

        System.out.println("所有线程执行完毕。");

    }

    static class TestB implements Runnable {
        private CountDownLatch down;

        TestB(CountDownLatch down) {
            this.down = down;
        }

        @Override
        public void run() {
            try {
                Thread.sleep(1000);
            } catch (Exception e) {

            }

            System.out.println(Thread.currentThread().getName() + "执行完毕");
            down.countDown();
        }
    }


}
代码执行结果： 
1. Thread-0执行完毕
1. Thread-1执行完毕
1. Thread-2执行完毕
1. Thread-3执行完毕
1. Thread-4执行完毕
1. Thread-5执行完毕
1. Thread-6执行完毕
1. Thread-7执行完毕
1. Thread-8执行完毕
1. Thread-9执行完毕
1. 所有线程执行完毕。




### cyclicBarrier:
定义,例如，每个线程都要执行写和读，需求必须是写完才能读，那么，所有的线程就必须设置一个阻塞（await），
等待所有线程的写执行完后，再继续执行读的操作。
高级用法：可以通过增加cyclicbarrier的构造参数Runnable，定义一个await之后执行run的方法，由离await最近的线程执行。
cyclicBarrier可以重用，而countdownlatch不可以。因为cyclicbarrier不会减少阻塞线程的数量，而countdownlatch却由于countdown减少了阻塞值，所以不可以重用。

public class TestC {


    public static void main(String[] args) {
        int M = 5;
        CyclicBarrier cyclicBarrier = new CyclicBarrier(M);
        try {
            for (int i = M; i > 0; i--) {
                try {
                    Thread.sleep(1000);
                } catch (Exception e) {

                }
                Thread thread = new Thread(new TestD(cyclicBarrier));
                thread.start();

            }
        } catch (Exception e) {
            e.printStackTrace();
        }


    }


}

class TestD implements Runnable {

    CyclicBarrier cyclicBarrier;

    TestD(CyclicBarrier cyclicBarrier) {
        this.cyclicBarrier = cyclicBarrier;
    }

    @Override
    public void run() {
        try {
            Thread.sleep(1000);
            System.out.println("写线程" + Thread.currentThread().getName() + "执行完毕");
            cyclicBarrier.await();
            System.out.println("读线程" + Thread.currentThread().getName() + "执行完毕");
        } catch (Exception e) {

        }

    }
}

执行结果：
1. 写线程Thread-0执行完毕
1. 写线程Thread-1执行完毕
1. 写线程Thread-2执行完毕
1. 写线程Thread-3执行完毕
1. 写线程Thread-4执行完毕
1. 读线程Thread-4执行完毕
1. 读线程Thread-0执行完毕
1. 读线程Thread-1执行完毕
1. 读线程Thread-3执行完毕
1. 读线程Thread-2执行完毕


### samphore:

(信号量)定义：适用场景，资源有限，多人竞争。通过acquire请求许可，请求成功通过release释放许可。
semaphore构造器参数有许可数目和是否公平（意思就是等待时间越久越先获取到许可）

public class TestE {

    public static void main(String[] args) {
        //设置有10个竞争者
        int M = 10;
        //设置有七个资源
        Semaphore semaphore = new Semaphore(4);

        try {
            for (int i = M; i > 0; i--) {
                Thread.sleep(1000);
                Thread thread = new Thread(new TestF(semaphore));
                thread.start();
            }
        } catch (Exception e) {

        }


    }
}

class TestF implements Runnable {

    Semaphore semaphore;

    TestF(Semaphore semaphore) {
        this.semaphore = semaphore;
    }

    @Override
    public void run() {
        try {
            semaphore.acquire();

            Thread.sleep(3000);
            System.out.println(Thread.currentThread().getName() + "请求到资源，继续往下执行");
            Thread.sleep(3000);
            semaphore.release();
            System.out.println(Thread.currentThread().getName() + "释放资源");
        } catch (Exception e) {

        }


    }
}

代码执行结果：
1. Thread-0请求到资源，继续往下执行
1. Thread-1请求到资源，继续往下执行
1. Thread-2请求到资源，继续往下执行
1. Thread-3请求到资源，继续往下执行
1. Thread-0释放资源
1. Thread-1释放资源
1. Thread-2释放资源
1. Thread-4请求到资源，继续往下执行
1. Thread-3释放资源
1. Thread-5请求到资源，继续往下执行
1. Thread-6请求到资源，继续往下执行
1. Thread-7请求到资源，继续往下执行
1. Thread-4释放资源
1. Thread-5释放资源
1. Thread-6释放资源
1. Thread-7释放资源
1. Thread-8请求到资源，继续往下执行
1. Thread-9请求到资源，继续往下执行
1. Thread-8释放资源
1. Disconnected from the target VM, address: '127.0.0.1:49876', transport: 'socket'
1. Thread-9释放资源


### 线程池

为什么使用线程池？

使用线程池就是为了减少创建和销毁线程的次数，每个工作线程都可以重复利用，可执行多个任务，节约应用内存（线程开的越多，消耗的内存越大，最后死机）

线程池的作用？

线程池的作用就是限制系统中执行线程的数量。根据系统的环境情况可以自动或手动设置线程数量，达到运行的最佳效果，少了浪费资源，多了造成系统拥挤，效率不高。用线程池控制线程数量，其它线程排队等候。一个任务执行完毕，再从队列中取最前面的任务开始运行。若队列中没有等待进程，线程池的这一资源处于等待。当一个新任务需要运行时，如果线程池中有等待的工作线程，就可以开始运行了，否则进入等待队列。




public class TestH {

    public static void main(String[] args) {
        //创建线程数量为3线程池
        ExecutorService executorService = Executors.newFixedThreadPool(10);
        LinkedList<String> list = new LinkedList<>();
        for (int u = 0; u < 100000; u++) {
            list.add("这是任务" + u);
        }

        Iterator<String> iterator = list.iterator();
        long start = System.currentTimeMillis();
        while (iterator.hasNext()) {
            final String poll = list.poll();
            executorService.execute(new Runnable() {
                @Override
                public void run() {
                    System.out.println(Thread.currentThread().getName() + "执行任务");
                    sleep2(((int) Math.random()) * 800);
                    System.out.println(Thread.currentThread().getName() + "执行任务完毕" + poll);

                }
            });
        }


        try {
            System.out.println("等待关闭线程池");
            //executorService.shutdown();
            System.out.println("线程池已关闭");
        } catch (Exception e) {
            e.printStackTrace();
        }
        long end = System.currentTimeMillis();
        System.out.println("所用时间：" + (end - start));
    }

    public static void sleep2(int i) {
        try {

            Thread.sleep(i);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }


}

#### 四种线程池介绍
#####  newSingleThreadExecutor():
创建一个单线程化的线程池,它只会用唯一的工作线程来执行任务,保证所有的任务都是按照指定的顺序(FIFO,LIFO,优先级)来执行.

特点:

单工作线程最大的特点就是可保证顺序的执行各个任务,并且在任意给定的时间不会有多个线程时活动的.


#####  newFixedThreadExecutor():
创建一个定长线程池,可控制线程最大并发数,超出的线程会在队列中等待.

特点:

是一个典型且优秀的线程池,具有线程池提高程序效率和节省创建线程所消耗的的开销的特点.

但是,在线程池空闲时,不会释放工作线程池,会占用一定的工作资源.


#####  newCachedThreadPool():
创建一个可缓存的线程池,如果当前没有可用的线程池,在执行结束后缓存60s,如果不被调用则移除线程.调用execute()方法时可以重用缓存中的线程.适用于很多短期异步任务的环境.

特点:

工作线程的创建数量几乎没有限制,这样可以灵活的往线程池中添加线程.

超过指定时间,线程池没有任务,该线程池会被终止掉,直到有新的任务重新创建线程池.

一定要注意控制任务的数量,否则大量线程同时运行,很可能会造成系统瘫痪.


#####  newShceduledThreadPool():
创建一个定长线程池,支持定时及周期性任务执行.



所有的线程池都是通过ThreadPoolExecutor来创建的线程池,ExecutorService是真正的线程池接口.

#### 线程池ThreadPoolExecutor类中构造器中各个参数的作用

1. corePoolSize:核心池的大小.默认情况下,在创建了线程池后,线程池中的线程数为0,当有任务来了之后,就会创建一个线程去执行任务,当线程池的线程数量达到了corePoolSize之后,就会把到达的任务放到缓存队列中.
1. maximumPoolSize:线程池最大线程数.它表示线程次最多可以创建多少个线程.
1. keepAliveTime:表示线程没有任务执行时最多保持多久时间会终止.默认情况下,只有当线程池中的线程的数量大于CoreThreadSize之后,keepAliveTime才会起作用.
1. hander:表示拒绝处理任务时的策略,有以下四种取值:
1. ThreadPoolExecutor.AbortPolicy:丢弃任务并抛出RejectExecutionExeception异常.
1. ThreadPoolExecutor.DiscardPolicy:也是丢弃任务,但是不抛出异常.
1. ThreadPoolExecutor.DiscardOldestPolicy:丢弃队列最前面的任务,然后重新尝试执行任务.
1. ThreadPoolExecutor.CallerRunsPolicy:由调用线程处理任务.


















































### 并发编程 三大性质
1. 原子性：原子操作是指一个操作不会被调度机制打断，一旦开始，就一直运行到结束，中间不会有任何线程切换。（基本类型的单次读写操作是原子性的，但是符合操作，如：int i=0；i++；就是非原子性的。）

1. 可见性：是指一个线程对变量的值进行了修改，其他线程能够立即得知这个修改。

1. 有序性：如果在本线程内观察，所有的操作都是有序的，如果在一个线程观察另一个线程，所有操作都是无序的。


happens-before?

正确的翻译：前一个操作的结果可以被后续操作获取，说白点，就是前面一个操作把变量a赋值为1，那后面一个操作肯定就知道a已经变成了1，
我们编写的程序都要经过优化后（编译器和处理器会对我们的程序进行优化已提高效率）才会被运行。其中另一种优化方式就是指令重排序，重排序要遵守happends-before规则。（如果后一操作使用的变量受其它操作的影响，自然不能进行重排序）

join?

假设：Parent(父线程)，Child（子线程），父线程启动子线程，调用child.join()，则子线程正常运行，父线程会等待子线程运行完毕后继续往下执行。
public class TestI {

    public static void main(String[] args) {
        Thread thread = new Thread(new Parent());
        thread.start();
    }

}

class Parent implements Runnable {


    @Override
    public void run() {
        System.out.println("这是父线程");
        try {
            Thread.sleep(3000);

            Thread thread = new Thread(new Child());
            thread.start();
            thread.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }


        System.out.println("这是父线程---执行完毕");
    }
}

class Child implements Runnable {


    @Override
    public void run() {
        System.out.println("这是子线程");
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("子线程---执行完毕");
    }
}




volatile?

volatile能保证变量的一次原子操作的原子性，如，i=9,i=8等等，但是不能保证，i++,i=J,j++,类似这样的复合操作，（因为多个复合原子操作在并发的情况下可能会被中断或可见性延迟的现象，所以说volatile不能保证变量的原子性）。volatile包含禁止指令重排序的语义，使其具有有序性和可见性。

synchorized?

1. 对象锁：包括synchorized修饰一个代码块或方法。
1. 类锁：包括使用synchorized修饰一个静态的方法或一个类。
1. 顾名思义，对象锁的作用范围在同一个对象，而类锁作用的范围是类。尽量减少同步块的使用，避免造成死锁。具有原子性、有序性和可见性。



Atomic?
1. AtomicInteger：以原子更新的方式更新Integer;其它数据类型API也类似，保证了并发情况下的数据准确性。
1. addAndGet(int num):以原子方式将输入的数值与实例中原本的值相加，并返回最后的结果。
1. incrementAndGet():以原子的方式将实例中的原值进行加1操作，并返回最终相加后的结果。
1. getAndSet(int num):将实例中的值更新为新值，并返回旧值。
1. getAndIncrement():以原子的方式将实例中原值加1，并返回自增前的旧值。




CAS?

是一种乐观锁，判断到冲突的时候，选择挂起线程或者失败的线程重新尝试。
存在的问题：
1. ABA？CAS比较交换的过程可以理解为CAS(V,O,N),V:内存地址存放的实际值，O：预期的值(旧值)，N：更新后的新值，如果V和O相等就说明没有被其它线程改过，可以把N赋给V。反之就不能更新N给V。当多个线程使用CAS操作一个变量时，只有一个线程会成功，并更新成功，其余会失败。
经典的ABA问题就是，比如一个旧值A变成了B，然后变成了A，刚好在做CAS时检查发现旧值并没有变化依然为A，但是实际上的确发生了变化。解决方案可以沿袭数据库中常用的乐观锁方式，添加一个版本号可以解决，原来的变化路径A->B->A就变成了1A->2B->3C。
2. 自旋时间过长？ 使用CAS时非阻塞同步，也就是说不会将线程挂起，会自旋（死循环）进行下一次尝试，如果自旋时间过长对性能是很大的消耗。
3. 而synchronized采用的是悲观锁，就是所有的线程只有拿到锁才能执行临界区，否则就排队等待。
4. synchronized在未优化前最主要的问题是： 在存在线程竞争的情况下会出现线程阻塞和唤醒带来的性能问题。


Lock?
1. Lock是手动获取锁，手动释放锁。比synchronized好，避免了死锁的出现。（前提是：把Lock释放锁的代码放在finally里面）
1. Lock有读写两种锁，写锁才互斥，读锁不会互斥。设计了更加细粒度的锁，这一点也比synchronized好。
1. 默认情况下是不公平锁，往构造器里传递一个true即可表示为公平锁。
1. new ReentrantReadWriteLock().writeLock().lock();//取到写锁
1. new ReentrantReadWriteLock().writeLock().ubLock();//释放写锁

1. new ReentrantReadWriteLock().readLock().lock();//取到读锁
1. new ReentrantReadWriteLock().readLock().unLock();//释放读锁

写写互斥，读写互斥，读读不互斥，注意Lock一般设置为类成员变量，这样对所有的对象都能起作用，否则会产生多把锁。则失去了Lock应该发生的功效。读写锁的拆分是为了提高并发性。
**关于对读写互斥的理解：首先只要你的Lock是类变量（不考虑分布式的情况），那么如果使用了加了写锁的地方，就会产生写写互斥。如果同时调用加了读锁的地方，就不会产生互斥，但是如果一个线程调用了读锁，另一个线程在使用写锁，那么这个读线程就会等待写锁释放完毕，才有可能获取读锁。**

尽量使用Lock，最好不要使用synchronized，优势显而易见。

### Runnable和Callable的区别？
Callable的call方法可以返回值和抛出异常，Callable可以返回装载有计算结果的Future对象。
实现Callable接口，重写call方法，首先Callable规定的方法是call(),  而Runnable规定的run方法；其次，Callable的任务执行后可返回值，而Runnable是不能返回值；然后call方法可抛出异常，而run方法是不能抛出异常的；最后运行Callable任务可以拿到Future对象。

public class TestO implements Callable {


    @Override
    public Object call() throws Exception {
        JSONObject jsonObject = new JSONObject();

        System.out.println("this is a callable thread");

        jsonObject.put("msg", "success");

        return jsonObject;
    }

    public static void main(String[] args) throws Exception{

        Object call = new TestO().call();
        System.out.println(call);


    }
}

### 虚拟机
1. 虚拟机并不神秘，在操作系统的角度来看，它只是一个普通的进程（拥有多个线程进行任务的处理）。
1. 这个叫做虚拟机的进程比较特殊，它能够加载我们编写的class文件。如果把JVM比作一个人，那么class文件就是我们吃的食物。
1. 加载class文件的是一个叫做类加载器的子系统，就好比我们的嘴巴，把食物吃到肚子里。
1. 虚拟机中的执行引擎是用来执行class文件中的字节码指令。就好比我们的肠胃，对吃进去的食物进行消化。
1. 虚拟机在执行过程中，要分配内存创建对象。当这些对象过时无用了，必须要自动清理这些无用的对象。清理对象回收内存的任务由垃圾收集器负责。


### 可重入锁
线程可以进入任何一个它已经拥有的锁所同步着的代码
synchronized和ReentantLock是java中常用的可重入锁


## QPS
query per second:是对一个特定的服务器在规定时间内所处理流量多少的衡量标准。


## 为什么说HashMap是线程不安全的？
首先HashMap(JDK1.7)是采用数据加链表的方式存储数据，HashMap是根据key的hashcode决定数据存放的位置（也就是数组下表的位置），当key不同，但是hashcode却相同的时候，就会产生链表，根据key查找的时候就会一个一个挨着去遍历（这就是为什么链表越长，查询时间越长的原因）。当在多线程的情况下，如果多个线程同时往hashmap里添加hashcode相同key不相同的数据，那么就会造成数据会被替换掉。（而在单线程的情况下，会生成链表）。如果在addEntry的时候，加上同步锁（Lock或Synchronized）就可以解决这种情况。

### Java中的各种锁概念（锁的状态，锁的特性，锁的设计）
1.公平锁/非公平锁：公平锁是指多个线程按照申请锁的顺序来获取锁(ReentrantLock可以设置公平锁)；非公平锁是指多个线程获取锁的顺序并不是按照申请锁的顺序，线程获取锁是随机的（Synchronized只能是非公平锁）。非公平锁的吞吐量比公平锁的吞吐量大。

2.可重入锁：可重入锁又名递归锁，是指在同一个线程在外层方法获取锁的时候，在进入内层方法会自动获取锁。ReentrantLock和Synchronized就是可重入锁。可重入锁的一个好处是可一定程度避免死锁。
eg:
synchronized void setA() throws Exception{    Thread.sleep(1000);    setB();}
synchronized void setB() throws Exception{    Thread.sleep(1000);}
上面的代码就是一个可重入锁的一个特点，如果不是可重入锁的话，setB可能不会被当前线程执行，可能造成死锁。


3.独享锁/共享锁：独享锁是指该锁一次只能被一个线程锁持有。共享锁是指该锁可被多个线程锁持有。
ReentrantLock、Synchronized是独享锁，ReadWriteLock,其读锁是共享锁，其写锁是独享锁。

4.互斥锁和读写锁：互斥锁在Java中的具体实现就是ReenTrantLock,读写锁在Java中的具体实现就是ReadWriteLock.

5.乐观锁和悲观锁
悲观锁认为对于同一个数据的并发操作，一定会发生修改的，哪怕没有修改，也会认为修改。悲观地认为,不加锁的并发操作一定会出现问题。
乐观锁则认为对于同于一个数据的并发操作，是不会发生修改的，乐观的认为，不加锁的并发操作是没有事情的。

6.分段锁：ConcurrentHashMap中的分段锁称为Segment,segment继承了ReentrantLock.当需要put元素的时候，并不是对整个hashMap进行加锁，而是通过hashCode来知道他放在那一个分段中。分段锁设计目的是细化锁的粒度，当操作不需要更新整个数组的时候，就仅仅针对数组中的某一项进行枷锁操作。

7.自旋锁:在java中，自旋锁是指定尝试获取锁的线程不会立即阻塞，而是采用循环的方式去尝试获取锁，这样的好处就是减少线程上下文切换的消耗，缺点是循环会消耗CPU。



### 类的加载机制
类的生命周期:
1. 加载(Loading):查找并加载类的二进制数据
2. 验证(Verification):确保被加载类的正确性(安全性)
3. 准备(Preparation):为类的静态变量分配内存，并将其初始化为默认值
4. 解析(Resolution):把类中的符号引用转换为直接引用
5. 初始化(Initization):为类的静态变量赋予正确的初始值,JVM负责对类进行初始化,主要对类变量进行初始化。类初始化时机，只有当对类的主动使用的时候才会导致类的初始化，类的主动使用包括一下六种：
①创建类的实例，也就是new的方式
②访问某个类或接口的静态变量，或者对该静态变量赋值
③调用类的静态方法
④反射(Class.forName("XXXXXX"))
⑤初始化某个类的子类，则其父类也会被初始化
⑥Java虚拟机启动时被标明为启动类的类(Java Test),直接使用java.exe命令来运行某个主类。
6. 使用(Using)
7. 卸载(Unloading)

类的加载有三种方式：
1. 命令启动应用时候有JVM初始化加载
1. 通过Class.forName()方法动态加载
1. 通过ClassLoader.loadClass()方法动态加载
ps:Class.forName():将类的.class文件加载到JVM中之外，还会对类进行解释，执行类中的static块；
ClassLoader.loadClass():只干一件事情，就是将.class文件加载到jvm中，不会执行static中的内容，只有在newInstance才会去执行static块。


双亲委派模型

双亲委派模型的工作流程是：如果一个类加载器收到了类加载的请求，它首先不会自己去尝试加载这个类，而是请求委托给父加载器去完成，依次向上，因此，所有的类加载请求最终都应该被传递到顶层的启动类加载器中，只有当父加载器在它的搜索范围内没有找到所需的类时，即无法完成该加载，子加载器才会自己去尝试加载该类。
双亲委派模型的意义：


使用Spring自带的注解开启异步执行

在需要异步执行的方法上加上：@Async

在启动类(SpringBoot)上加上：@EnableAsync

### 如何唤醒一个指定的线程?
java使用单纯的wait/notify是无法唤醒指定的线程.针对每一个线程做一个 wait object,notify指定obejct即可实现.

1. java.util.concurent.locks下的Condition可以支持唤醒指定的线程.
1. final Lock lock=new ReentrantLock();
1. final Condition notFull=lock.newCondition();
1. final Condition notEmpty=lock.newCOndition();
1. notFull.await();
1. notEmpty.signal();



notify:只有一个等待线程会被唤醒,但是不能保证那个线程会被唤醒,取决于线程调度器.

notifyAll:等爱该锁的线程全部被唤醒.


### Spring Bean的几种作用域
1. Singleton(单例模式--默认是这种):在整个SpringIOC容器中,使用Singleton定义的Bean将只有一个实例.
1. ProtoType(原型模式):每次通过容器的getBean方法获取ProtoType定义的Bean时,都将产生一个新的Bean实例.
1. Request:对于每次HTTP请求,使用Request定义的Bean都将产生一个新实例,即每次HTTP请求将会产生不同的Bean实例.只有在WEB中使用Spring时,该作用域才有效.
1. Session:对于每次HTTP Session,使用Session定义的Bean都将产生一个新实例.只有在WEB中使用Spring时,该作用域才有效.

怎么维护singleton:对于singleton作用域的Bean,每次请求该Bean都将获取相同的实例,容器负责跟踪Bean实例状态,负责维护Bean实例周期的行为;如果使用的是prototype作用域,程序每次请求该ID的Bean实例,然后返回给程序,Spring容器仅仅使用new关键字创建Bean实例,一旦创建成功,容器不再跟踪实例,也不会维护Bean实例的状态.

区别:Java在创建Java实例时,需要进行内存申请,销毁实例,需要完成垃圾回收,这些工作都会导致系统开销地增加.因此,prototype作用域Bean的创建,销毁代价大.而singleton作用域的bean一旦创建成功,可以重复使用.

#### Spring创建Bean的几种方式
@Bean注解,XML配置

#### 接口和抽象类能不能实例化?能否注入到IOC容器中?为什么
接口不能被实例化,网上例子通过匿名内部类创建的实体类,其实是new的接口的实现类(语法上有迷惑性).抽象类也是一样的道理.
不能把抽象类或接口注入到IOC容器中(因为你都不能被new,肯定也不能注入到IOC容器中)


#### Java多线程模型
#### 生命周期
Java线程的生命周期包括创建,就绪,运行,阻塞,死亡5个状态.一个Java线程总是处于这5个生命周期状态之一,并且在一定条件下可以在不同状态之间进行转换.

#### 线程调度
线程调度是指系统为操作系统分配处理器使用权的过程,分别是协同式线程调度和抢占式线程调度.Java语言一共设置了10个级别的线程优先级,(Thread.MIN_PRIORITY至Thread.MAX_PRIORITY),在两个线程同时处于Ready状态时,先执行优先级越高的(线程优先级不是太靠谱,线程的调度最终还是取决于操作系统).

#### 线程模型
Future模型,Fork&Join模型,Actor消息模型,生产者消费者模型,Master-Worker模型.

##### Future模型
Future模型通常在使用的时候需要结合Callable接口配合使用.Future是把结果放在将来获取,当前主线程并不急于获取处理结果.允许子线程先进行处理一段时间,处理结束之后就把结果保存下来,当主线程需要使用的时候再向子线程索取.

Callable是类似于Runnable的接口,其中Call方法类似于run方法,所不同的是run方法不能抛出受检异常没有返回值,而Call方法则可以抛出受检异常并可设置返回值.两者的方法体都是线程的执行体.

##### Fork&Join模型
该模型是jdk中提供的线程模型,其主要是把一个大任务逐级拆分成多个子任务,然后分别在子线程中执行,当每个子线程执行结束后逐级回溯,返回结果进行汇总合并,最终得出想要的结果.

### 与线程有关的方法

#### 线程睡眠 sleep()
sleep方法为Thread的静态方法,sleep方法的作用是让线程休眠指定时间,在时间到达时自动恢复线程的执行,sleep方法不会释放线程锁.

#### 线程等待 wait()
wait方法是object的方法,任意一个对象都可以调用wait方法,调用wait方法会将调用者的线程挂起,直到其它线程调用同一个对象的notify方法才会重新激活调用者.

当wait方法被调用时,它会释放它所占用的锁标记,从而使线程所在的对象中的synchronized数据可以被别的线程所使用,所以wait()方法必须在同步块中使用,notify()和notifyAll()方法都会对对象的锁标记进行修改,所以都需要在同步块中调用.'


#### 线程让步 yeild()
yeild()方法表示停止当前线程,使该线程进入可执行的状态,让同等优先级的线程运行,如果没有同等优先级的线程,那么yeild方法不会起作用.

#### notify和notifyAll方法
notify会通知一个处在wait状态的线程,如果有多个线程处在wait状态,他会随机唤醒其中一个.

notifyAll会通知所有处在wait状态的线程,具体执行那个线程,根据优先级而定.


### Tomcat调优的几个入手方面
#### 增加JVM堆内存大小
-Xms128m JVM初始分配的堆内存
-Xmx512m JVM最大允许分配的堆内存,按需分配
-XX:PermSize=64m JVM初始分配的非堆内存
-XX:MaxPermSize=128m JVM允许分配的非堆内存,按需分配
-Xms 指定初始化时的栈内存
-Xmx 指定最大栈内存

#### 解决JRE内存泄露
性能表现不佳的一个重要原因就是内存泄露.使用tomcat6.0.26以上版本(JreMemoryLeakPreventionListener),使用该监听器可以处理JRE和PermGen的内存泄露.

#### 线程池设置
线程池指定WEB请求负载的数量,因此,为获得更好的性能这部分应小心处理.可以通过调整连接器属性maxThreadas完成设置.maxThreads的值应该根据流量的大小,如果值过低,超过大小的请求会进入等待状态.如果设置的值过大,Tomcat启动将会花费更多的时间.这个属性的默认值时200.如果请求过多可以通过Tomcat集群实现负载均衡,而不是一味的增大单台Tomcat的maxThreads.

#### 数据库性能调优
Tomcat性能在等待数据库查询被执行期间会降低.合理设置maxIdle(最大空闲数),maxActive(最大连接数),maxWait(最大建立连接等待时间)


#### Java中的泛型基本上都是在编译器这个层次来实现的,在生成的Java字节码中是不包含泛型中的类型信息的,使用泛型的时候加上这个类型的参数,会在编译器编译的时候去掉,这个过程就称为类型擦除.























00000000000






