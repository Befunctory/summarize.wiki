Welcome to the summarize wiki!

## 缘由，由 float a=0.1f float b=0.1f  a==b??? 引起的血案!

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
等待所有线程的读执行完后，再继续执行读的操作。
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








