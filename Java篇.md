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
cyclicBarrier可以重用，而countdownlatch不可以。因为cyclicbarrier不会减少阻塞线程的数量，而countdoanlatch却有countdown减少了阻塞值，所以不可以重用。


 






