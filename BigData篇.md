## experience of bigdata

### 何为分布式，何为集群？？？
1. 分布式：将一个业务拆分成多个子业务，分别部署在多个服务器上
1. 集群：同一个业务，部署在多个服务器上

### Linux环境变量: ~/.bash_profile


### hadoop的配置文件
1. hadoop-env.sh 设置JAVA_HOME
1. hdfs-site.xml 设置数据块的冗余度默认3(dfs.replication),设置是否开启HDFS的权限检查(dfs.permissions)
1. core-site.xml 设置NameNode的地址(fs.defaultFS),设置HDFS数据保存目录(hadoop.tmp.dir)
1. mapred-site.xml 设置yarn(mapreduced.framework.name)
1. 启动Hadoop,start-all.sh,一共有5个进程,NameNode,ResourceManager,NodeManager,SecondaryNameNode,DataNode.



### namenode、secondarynamenode与datanode

#### namenode名称节点
维护HDFS文件系统,是HDFS的主节点,接受客户端请求,上传文件,下载文件,创建目录等等.
记录客户端操作的日志(edits文件),保存了HDFS最新的状态.
维护文件元信息,将内存中不常用(采用LRU算法,最近最久未使用)的文件元信息保存在硬盘上(fsimage).


#### datanode数据节点
以数据块为单位,保存数据(Hadoop1.0 64M,Hadoop2.0 128M)
在全分布模式下,至少有两个DataNode节点
数据保存目录,由hadoop.tmp.dir参数指定

#### Secondary NameNode 第二名称节点
主要作用是进行日志合并

#### secondarynamenode之checkpoint
namenode启动流程和元数据的合并流程
1. namenode的元数据信息先往edits文件中写，当edits文件达到一定的阈值(3600秒或大小到64M)的时候，会开启合并的流程。
合并的流程：
1.  当开始合并的时候，secondarynamenode会把edits和fsimage拷贝到自己服务器所在的内存中，开始合并，合并生成一个名为fsimage.ckpt的文件。
1.  将fsimage.ckpt文件拷贝到namenode上，成功后，再删除原有的fsimage，并将fsimage.ckpt文件重命名为fsimage.
1.  当secondarynamenode将edits文件拷贝走之后，namenode会立刻生成一个edits.new文件，用于记录新来的元数据，当合并完成之后，原有的edits文件才会被删除，并将edits.new文件重命名为edits文件，开启下一轮流程。


设置checkpoint的触发条件
==core-site.xml===
fs.checkpoint.period
3600
The number of seconds between two periodic checkpoints.
(两个检查点之间的间隔时间)

fs.checkpoint.size
67108864
the size of the current edit log (in bytes) that triggers
a periodic checkpoint even if the fs.checkpoint.period hasn't expired.
(达到设置的日志大小，马上触发checkpoint,即使没有达到间隔时间)






### MapReduce核心之shuffle机制
1. map端的shuffle:map端会处理输入数据并产生中间结果，这个中间结果会写到本地磁盘，而不是HDFS，每个map的输出会先写到内存缓冲区中，当写入的数据达到设定的阈值(io.sort.spill.percent)时，系统会启动一个线程将缓冲区的数据写到磁盘，这个过程叫做spill.在spill写之前，会进行二次排序，首先根据数据所属的partition进行排序，然后每个partition中的数据按key来排序。**partition的目的是将记录划分到不同的reducer上去，以期望能够达到负载均衡，以后的reducer就会根据partition来读取自己对应的数据**。接着运行combiner，combiner本质上也是一个reducer.其目的主要是对将要写入到磁盘上的文件进行一次处理，这样，写入磁盘的数据量就会减少。最后将数据写到本地磁盘上产生spill文件（spill文件保存在{mapperd.local.dir}）指定的目录中，map任务结束后就会被删除）。最后每个map任务可能会产生多个spill文件，在每个map任务完成前，会通过多路归并算法，将这些spill文件归并成一个文件。至此，map的shuffle过程结束。

2. reduce端的shuffle主要包括三个阶段，copy，sort(merge)和reduce。首先要将map端产生的输出文件拷贝到Reduce端，但每个reducer如何知道自己应该处理那些数据？因为map端进行partition的时候，实际上就相当于指定了每个reducer要处理的数据(partition就对应了Reducer)，所以Reducer在拷贝数据的时候只需拷贝与自己对应的partition中的数据即可。每个Reducer会处理一个或多个partition，但需要将自己对应的partition中的数据从每个map的输出结果中拷贝过来。接下来就是sort阶段，也成为merge阶段，因为这个阶段的主要工作是执行了归并排序。从map端拷贝到reduce端的数据都是有序的，所以很适合归并排序，最终在reduce端生成一个较大的文件作为reduce的输入。最后就是reduce的过程，在这个过程中产生了最终的输出结果，并将其写到HDFS上。



### maptask和reducetask
首先有多少个切片，就会有多少个maptask,计算的方法（数据源的大小/128M,向上取整）

### yarn集群
1. ApplicationMaster和ResourceManager是YARN最重要的两个组件
1. resourceManager(和nameNode待在一起):处理客户端请求，启动/监控ApplicationMaster,监控nodeMannger，资源分配与调度
1. nodeManager(和dataNode待在一起):单个节点上的资源管理和任务管理，处理来自ResourceManager的命令，处理来自ApplicationMaster的命令

![yarn流程](https://img-blog.csdnimg.cn/2019011523391075.jpg?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzIzMTYwMjM3,size_16,color_FFFFFF,t_70)





### Hive
配置hive-site.xml
配置Mysql数据库连接信息
1. 初始化Mysql数据库:schematool -dbType mysql -initSchema
什么是Hive?
1. Hive是基于HDFS之上的一个数据仓库平台,Hive基于Hadoop之上的一个数据分析引擎,2.0以前(SQL-->Hive-->MapReduce),2.0以后(推荐使用Spark作为SQL的执行引擎,推荐Hive On Spark)
1. Hive将元数据存储在数据库中(metastore),目前只支持mysql,derby.
1. 生成的查询计划存储在HDFS中,并随后有MaprReduce调用执行.
1. Hive的数据存储在HDFS中,大部分的查询由MapeReduce完成,但是select * ..不会生成MapReduce任务 why?

Hive的基本数据类型?
1. 整数类型,浮点数类型,布尔类型,字符串类型.
复杂数据类型?
1. Array:数组类型,由一系列相同数据类型的元素组成.
1. Map:集合类型,
1. Struct:结构类型,可以包含不同数据类型的元素.

Hive的数据模型?
1. Inner Table(内部表),与数据库中的Table在概念上是类似,所有的table 数据(不包括External Table都保存在这个目录中),删除表时,元数据与数据都会被删除.

1. Partition Table(分区表)
在Hive中,表中的一个Partition 对应于表下的一个目录,所有的Partition的数据存储在对应的目录中.

1. External Table(外部表)
指向已经在HDFS中存在的数据,可以创建Partition.

1. Bucket Table(桶表)
桶表是对数据进行哈希取值,然后存放到不同文件中存储.

1. 视图(view)   
视图是一种虚表,是一个逻辑概念,可以跨越多张表.
视图可以简化复杂的查询.



### Hbase
Hbase是一个分布式的,面向列的开源数据库.基于ZK,节点有Region,RegionServer,数据存储在HDFS中.























































