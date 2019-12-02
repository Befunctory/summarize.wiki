# Netty

## scoket网络通信
syn:建立连接  ack:确认标志  fin:终止标志

### TCP建立连接三次握手
1. 第一次握手：客户端会向服务器端发送码为syn=1,随机产生一个seq=x(随机数)的数据包发往服务端。
2. 第二次握手：服务端接收到客户端请求之后，确认ack=x+1,于是就向客户端发送syn=y(随机数)+ack。
3. 第三次握手：客户端接收syn+ack,向服务器端发送 ack=y+1,此包发送完毕，建立TCP连接。

白话文版：
1. 第一次握手：客户端问服务器端：你在不在？
2. 第二次握手：服务器端回复客户端：我在的
3. 第三次握手：ok,我们开始建立连接





### TCP关闭连接四次挥手
1. 第一次挥手：客户端向服务器端发送释放连接的报文，停止发送数据，fin=1,生成一个序列号seq=u.
2. 第二次挥手：服务器端接收到释放的报文后，发送ack=u+1;随机生成seq=v并发送给客户端，当前状态为关闭等待状态；客户端收到了服务器的确认通知后，此时客户端就会进入到终止状态，等待服务器发送释放报文。
3. 第三次挥手：服务器端发送数据完毕之后，就想客户端发送释放连接的报文，fin=1,ack=u+1,当前为半关闭状态，生成一个随机数w.
4. 第四次挥手：客户端必须发出确认，ack=1,ack=w+1.等待一段时间后，进入closed状态。服务器端结束TCP连接的时间早于客户端。

白话文版：
1. 第一次挥手： 客户端给服务器端说：我要释放连接啦
2. 第二次挥手： 服务器端收到客户端要释放连接的消息，回复给客户端，等我一下，确认下是否有未发送完毕的数据，等待数据发送完毕之后，关闭连接。
3. 第三次挥手： 服务器端确认所有数据发送完毕之后，就给客户端说，可以关闭连接了。
4. 第四次挥手： 客户端收到服务器端的最后确认释放连接，就给服务器端说，好，你先关闭，我随后就关闭连接。 




### Socket 服务端与客户端 进行通信
1. 创建服务端：new ServerSocket()，绑定IP地址和端口号：serverSocket.bind()，接收客户端请求：serverSocket.accept(),获取客户端的输出流：accept.getOutPutStream();
2. 创建客户端：new Socket(),绑定IP地址和端口号：socket.connect(),获取服务端的输出流：socket.getOutPutStream().

### 长连接与短连接的区别
1. Http协议1.0：规定客户端与浏览器保持短暂的连接，服务器完成数据传输之后就会立马关闭连接。
2. Http协议1.1：Http协议从1.1开始就支持长连接，


### Linux的五种IO模型

同步：程序从上往下执行

异步：重新开启一个新分支去执行任务

1. 阻塞IO(blocking IO)
2. 非阻塞IO(nonblocking IO)
3. IO复用(select和poll)
4. 信号驱动IO(signal driven IO)
5. 异步IO(asynchrounous IO)

前面四种都是同步IO，第五种是异步IO

### BIO演变NIO的过程
BIO是一个阻塞式的IO， 不能够支持并发访问，非常浪费CPU的资源。当没有获取到数据的时候，整个应用 程序会实现阻塞式等待，不能做其它事情。

非阻塞IO:不管是否有获取到数据，都会立马获取结果，如果没有获取数据，那么就不间断的循环重试，所以整个程序不会出现阻塞。

IO复用(select,poll,epoll):IO实际指的是网络的IO，多路也就是多个不同的TCP连接，复用就是指使用同一个线程合并处理多个不同的IO操作，可以减少CPU资源。redis,Mysql都有使用IO复用。

信号驱动IO：发出一个请求实现观察监听，当有数据的时候直接走异步回调。

白话文：小明去移动营业厅办理业务的时候，需要去领取一个排队码，等到叫到了小明的时候才开始处理业务，其余时间，小明可以玩手机打王者荣耀。

异步IO：异步IO就是发出请求数据之后，剩下的事情完全实现异步完成。

### NIO核心组件
#### 通道(Channel)
通常NIO的所有操作都是通过通道开始的，所有的通道都会注册到统一的一个选择器(Selector)上实现管理，再通过选择器 将数据统一写入到buffer中。

#### 缓冲区(Buffer)
Buffer本质上就是一块内存区，可以用来读取数据，也就是先将数据写入到缓冲区中，再统一写入到硬盘上。

#### 选择器(Selector)
Selector可以称作为选择器，也可以把它叫做多路复用器，可以在单线程的情况下可以去维护多个Channel,也可以去维护多个连接。

### Redis是如何单线程能够非常好支持并发
1. Redis底层是采用NIO中的多路IO复用的机制，能够非常友好的支持并发，从而保证线程安全问题。
2. 首先redis官方没有windows版本，只有linux版本。windows版本的redis是一个网友根据Linux的redis改写而成的。
3. NIO在不同的操作系统上实现的方式有所不同，在windows系统中使用select 实现轮询时间复杂度为o(n)，而且还存在空轮询的情况，效率非常低，其次是对默认的轮询数据有一定的限制，难以支持上万连接。
而在Linux系统采用epoll实现事件驱动回调，不会存在空轮询的情况，只对活跃的socket连接实现主动回调，性能大大提升，时间复杂度为o(1)。

注意：windows系统没有epoll,只有Linux系统才有epoll

## Netty框架
### 不选择使用java原生NIO编程的原因
 NIO的类库和API复杂，需要具备其它额外技能做铺垫(Java多线程，NIO编程涉及到Reactor模式)、不可靠，工作量和难度非常大，JDK臭名昭著的eploll BUG 导致Selector做空轮询，最终导致CPU100%。

### 为什么选择使用Netty框架
API简单，开发门槛低，功能强大，预置了多种编码 解码 功能，支持多种主流协议，定制能力强，可以通过ChannelHandler对通信框架进行灵活的扩展。性能高，稳定，成熟，社区活跃，按本迭代周期短。


### 利用 netty+zookepper实现RPC功能

![手写RPC流程图](https://img-blog.csdnimg.cn/2019110712405572.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2x4NjY2bHg=,size_16,color_FFFFFF,t_70)

### NettyServer与NettyClient

#### NettyServer端

boss线程池,负责接收请求
NioEventLoopGroup bossGroup = new NioEventLoopGroup();

工作线程池,处理请求的读写操作
NioEventLoopGroup workGroup = new NioEventLoopGroup();

处理数据的编码器
LineBasedFrameDecoder

#### NettyClient端

创建nioEventLoopGroup

NioEventLoopGroup group = new NioEventLoopGroup();

处理信息的编码器
LineBasedFrameDecoder







































00000000

