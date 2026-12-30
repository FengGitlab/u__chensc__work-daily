# 记一次java.util.concurrent.TimeUnit#sleep导致的程序假死问题

## 问题发现

​	某次在使用线程池优化项目的分配性能，上线后，发现刚启动时程序运行正常，在10分钟或者更短时间后，程序出现无法响应请求，过一段时间后有可以，很快就又卡死的情况。

## 猜测原因

### 猜测1

​		数据库卡死，导致程序响应超时

### 猜测2

​		分配内存不足，导致jvm频繁gc

### 猜测3

​		线程死锁

## 试验解决

## 	猜测1

​		经过检查数据库链接情况、使用Show processlist 检查数据库执行情况，发现程序基本不进行查询。同时，即使现有查询的单表行数有约一千万，但是经过了索引优化，基本可以保存更新操作可以在3秒钟完成，该猜测不成立

### 	猜测2

​	通过登录服务器，使用top命令，发现程序占用的内存基本符合，cpu占用不高（服务器配置内存126G，64核），使用指定配置内存，情况还是一样，该猜测不成立。

```txt
-XX:MetaspaceSize=128m

 -XX:MaxMetaspaceSize=128m

 -Xms1024m -Xmx4096m -Xmn256m -Xss256k

 -XX:+UseConcMarkSweepGC 
```

### 	猜测3

​	登录服务器，使用`jstack -l <pid> > a.txt` 方式导出线程dump，检测发现没有存在BLOCKED  状态的进程，程序不存在死锁问题。同时，还尝试将线程池改为核心线程为1，即单线程执行，还是一样的情况，该猜测不成立。

## 问题解决

​	通过上述分析，在猜测3中导出的进程dump，发现有大量的线程处于WAITING 状态。（可以使用https://gceasy.io/ 或者 ）![image-20210113154612300](记一次java.util.concurrent.TimeUnit#sleep导致的程序假死问题.assets/image-20210113154612300.png)

因为是使用ConcurrentHashMap 做缓存，使用线程池从缓存中取数据，大部分取的缓存都处于WAITING 。同时，都是`sun.misc.Unsafe.park(Native Method)`这个方法导致的。通过排查代码 ： 线程调用

```java
public ProduceQueuer popWithLock(ProduceServant produceServant) {
    synchronized (this){
        ProduceQueuer produceQueuer = popByQueuerCache(produceServant);
        if (produceQueuer == null) {
            //从缓存拿不到数据
            chooseAndStartTaskByServant(produceServant);
            return null;
        }else {
            return sendPopMsg(produceServant, produceQueuer);
        }
    }

}
```

```java
private ProduceQueuer sendPopMsg(ProduceServant produceServant, ProduceQueuer produceQueuer) {
        queuerCache.remove(produceQueuer.getId());
        try {
//            produceQueuer.setStartTime(new Date());
            produceQueuer.setQueuerStatus(ProduceQueuer.QueuerStatusEnum.NEGATIVE);
            produceQueuer.setOvertime(new Date(new Date().getTime() + produceQueuer.getProduceTask().getProduceCommander().getOvertime()));
            produceQueuer.setProduceServant(produceServant);
            produceQueuer = save(produceQueuer);
            //为此代码执行睡眠
//            TimeUnit.MILLISECONDS.sleep(500);
            return produceQueuer;
        } catch (StaleObjectStateException staleObjectStateException) {
            LOGGER.info("【{}】任务已经分派", produceQueuer.getId());
        } catch (Exception e) {
            LOGGER.error("派发任务出错", e);
        }
        return null;
    }
```

发现`TimeUnit.MILLISECONDS.sleep(500);`这个代码会导致线程休眠，并处于TIME_WAITING状态，由于没有做线程休眠的处理，会导致大量的线程阻塞在睡眠中，从而导致程序一直在睡眠，造成程序假死情况。

​	解决方法，注销该睡眠代码。其他方法等待验证，如处理InterruptedException异常。

# 扩展阅读



### jps命令

jps(Java Virtual Machine Process Status Tool)是JDK1.5提供的一个显示当前所有java进程pid的命令，简单实用，非常适合在linux/unix平台上简单察看当前java进程的一些简单情况。很多人都是用过unix系统里的ps命令，这个命令主要是用来显示当前系统的进程情况，有哪些进程以及进程id。 jps 也是一样，它的作用是显示当前系统的java进程情况及进程id。我们可以通过它来查看我们到底启动了几个java进程（因为每一个java程序都会独占一个java虚拟机实例），并可通过opt来查看这些进程的详细启动参数。

命令格式：jps [options ] [ hostid ]

[options]选项 ：
-q：只显示pid，不显示class名称,jar文件名和传递给main 方法的参数
-m：输出main method的参数
-l：输出完全的包名，应用主类名，jar的完全路径名
-v：输出jvm参数



### jstack命令

命令格式：
jstack [ option ] pid
jstack [ option ] executable core
jstack [ option ] [server-id@]remote-hostname-or-IP

常用参数说明

1）options：

executable Java executable from which the core dump was produced.(可能是产生core dump的java可执行程序)

core 将被打印信息的core dump文件

remote-hostname-or-IP 远程debug服务的主机名或ip

server-id 唯一id,假如一台主机上多个远程debug服务

2）基本参数：

-F当’jstack [-l] pid’没有相应的时候强制打印栈信息

-l长列表. 打印关于锁的附加信息,例如属于java.util.concurrent的ownable synchronizers列表.

-m打印java和native c/c++框架的所有栈信息.

-h | -help打印帮助信息

pid 需要被打印配置信息的java进程id,可以用jps查询.

## JVM分析工具——jstack实践

##### 一、不是万能的jstack

企业级的Java程序中，java程序出现性能低下甚至直接崩溃时，就不能像解决业务bug那样，从行为表现上来修复问题了。性能问题一般是jvm资源告罄的表现，需要结合jvm的相关信息，程序日志以及程序代码解决问题了。

jstack作为jvm分析工具之一，它只能做线程转储堆栈分析；而通常的性能问题，都是要结合jvm内存，gc，网络，IO等诸多信息综合分析，才能得出问题原因。有时只关注线程转储堆栈，而忽略其他，甚至会误导问题线索。

但是不可否认的是，正确分析线程转储堆栈，经验丰富的程序员直接就能把握住大方向上的问题原因。

##### 二、最佳实践

以下是分析线程转储堆栈的一些有效实践：

1. 虚拟机执行Full GC时，stop the world 会阻塞其他线程，Dump线程前，应该查看内存使用情况以及GC信息。
2. 方法调用栈结合阅读代码推理，相互推导印证，往往更能发现问题。
3. Bug的原因往往不会直接在调用栈上直接体现，一定要注意当前调用之前的调用情况。

**如何分析**

拿到一段可能有问题的线程转储堆栈，如何入手开始分析？

1. 首先关注BLOCKED 状态的线程，分析调用栈
2. 再关注WAITING 状态的线程，分析调用栈
3. 结合经验看问题

入手总结

Deadlock：表示有死锁
 Waiting on condition：等待某个资源或条件发生来唤醒自己。具体需要结合jstacktrace来分析，比如线程正在sleep，网络读写繁忙而等待
 Blocked：阻塞
 Waiting on monitor entry：在等待获取锁

**经验之谈**

从各种性能低下或者崩溃的java程序分析实践中总结，有以下经验可供参考：

> 1.如果大量线程在“waiting for monitor entry”，可能是一个全局锁阻塞住了大量线程。

如果短时间内打印的 thread dump 文件反映，随着时间流逝，waiting for monitor entry 的线程越来越多，没有减少的趋势，可能意味着某些线程在临界区里呆的时间太长了，以至于越来越多新线程迟迟无法进入临界区。
 或者是因为并发太高，全局锁的情况下，waiting for monitor entry 的线程也会很多。

> 2.如果相同的call stack在不同时间出现在同一个线程上（tid）上， 有很大理由相信， 这段代码可能存在较多的循环或者死循环。

如果不同的时间多次dump线程，发现相同的调用栈出现在同一个线程上，那么说明这段时间跑的都是同一段代码，这种情况出现在死循环或者较多循环的代码

> 3.如果某个相同的call stack经常出现， 我们有80%的以上的理由确定这个代码存在性能问题（读网络的部分除外）。

.

> 4.如果大量线程在“waiting on condition”，并且在等待网络资源，可能是网络瓶颈的征兆

比如说作为web容器的tomcat，某一时刻其大量线程处于WAITING 状态，线程动作是 waiting on condition，调用修饰有park队列，那么说明线程正在等待网络请求的接入，而这时可以进来的网络请求又少，可能是网络瓶颈的征兆，当然也可能是这个网站压根儿没人访问哈哈。

##### 三、Case1 log4j1造成的性能降低

最佳实践：

> 如果大量线程在“waiting for monitor entry”，可能是一个全局锁阻塞住了大量线程。
>  如果某个相同的call stack经常出现， 我们有80%的以上的理由确定这个代码存在性能问题（读网络的部分除外）。

线程及调用栈表现为，大量的线程等待进入Monitor临界区，有且仅有一个线程成功该Monitor拥有者：

大量线程处于以下状态：



```java
"pool-1-thread-190" prio=10 tid=0x00002b853809d800 nid=0xc01 waiting for monitor entry [0x00002b84b85d5000]
java.lang.Thread.State: BLOCKED (on object monitor)
at org.apache.log4j.Category.callAppenders(Category.java:204)
- waiting to lock <0x00000007880579e8> (a org.apache.log4j.spi.RootLogger)
at org.apache.log4j.Category.forcedLog(Category.java:391)
at org.apache.log4j.Category.info(Category.java:666)
at com.jlpay.commons.rpc.thrift.server.Dispatcher.invoke(Dispatcher.java:38)
at com.jlpay.commons.rpc.thrift.server.RpcAdapterImpl.Invoke(RpcAdapterImpl.java:32)
at com.jlpay.commons.rpc.thrift.server.RpcAdapter$Processor$Invoke.getResult(RpcAdapter.java:175)
at com.jlpay.commons.rpc.thrift.server.RpcAdapter$Processor$Invoke.getResult(RpcAdapter.java:160)
at org.apache.thrift.ProcessFunction.process(ProcessFunction.java:39)
at org.apache.thrift.TBaseProcessor.process(TBaseProcessor.java:39)
at org.apache.thrift.server.AbstractNonblockingServer$FrameBuffer.invoke(AbstractNonblockingServer.java:518)
at org.apache.thrift.server.Invocation.run(Invocation.java:18)
at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
at java.lang.Thread.run(Thread.java:724)
```

仅有一个线程进入临界区（注意获得的锁地址与以上等待的锁地址相同）



```txt
"pool-1-thread-102" prio=10 tid=0x00002b8538053800 nid=0xba9 runnable [0x00002b84b2f71000]
java.lang.Thread.State: RUNNABLE
at java.text.DateFormat.format(DateFormat.java:336)
at org.apache.log4j.helpers.PatternParser$DatePatternConverter.convert(PatternParser.java:443)
at org.apache.log4j.helpers.PatternConverter.format(PatternConverter.java:65)
at org.apache.log4j.PatternLayout.format(PatternLayout.java:506)
at org.apache.log4j.WriterAppender.subAppend(WriterAppender.java:310)
at org.apache.log4j.WriterAppender.append(WriterAppender.java:162)
at org.apache.log4j.AppenderSkeleton.doAppend(AppenderSkeleton.java:251)
- locked <0x0000000788057650> (a org.apache.log4j.ConsoleAppender)
at org.apache.log4j.helpers.AppenderAttachableImpl.appendLoopOnAppenders(AppenderAttachableImpl.java:66)
at org.apache.log4j.Category.callAppenders(Category.java:206)
- locked <0x00000007880579e8> (a org.apache.log4j.spi.RootLogger)
```

原因是全局锁的存在导致性能降低，此乃log4j1的缺陷，升级日志实现即可。

##### 四、Case2 web会话未释放导致的服务崩溃

最佳实践：

> Dump线程前，先查看分析jvm内存信息

##### 五、Case3 一个load飙高的过程分析

refer to [一个load飙高的过程分析，非常有价值](https://blog.csdn.net/yaowj2/article/details/11752231)

##### 六、Case4 死锁

`jstack -l <pid>` 可以检测到死锁：



```java
"Thread-1" #12 prio=5 os_prio=0 tid=0x000000001e9df000 nid=0x3a78 waiting for monitor entry [0x000000001f3cf000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at jstack.JStackDeadLock.fun2(JStackDeadLock.java:31)
        - waiting to lock <0x000000076b881790> (a java.lang.Object)
        - locked <0x000000076b8817a0> (a java.lang.Object)
        at jstack.JStackDeadLock$$Lambda$2/2074407503.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:745)

   Locked ownable synchronizers:
        - None

"Thread-0" #11 prio=5 os_prio=0 tid=0x000000001e9de800 nid=0x4244 waiting for monitor entry [0x000000001f2ce000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at jstack.JStackDeadLock.fun1(JStackDeadLock.java:21)
        - waiting to lock <0x000000076b8817a0> (a java.lang.Object)
        - locked <0x000000076b881790> (a java.lang.Object)
        at jstack.JStackDeadLock$$Lambda$1/558638686.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:745)

   Locked ownable synchronizers:
        - None

Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x0000000002c3a758 (object 0x000000076b881790, a java.lang.Object),
  which is held by "Thread-0"
"Thread-0":
  waiting to lock monitor 0x000000001e9ed038 (object 0x000000076b8817a0, a java.lang.Object),
  which is held by "Thread-1"

Java stack information for the threads listed above:
===================================================
"Thread-1":
        at jstack.JStackDeadLock.fun2(JStackDeadLock.java:31)
        - waiting to lock <0x000000076b881790> (a java.lang.Object)
        - locked <0x000000076b8817a0> (a java.lang.Object)
        at jstack.JStackDeadLock$$Lambda$2/2074407503.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:745)
"Thread-0":
        at jstack.JStackDeadLock.fun1(JStackDeadLock.java:21)
        - waiting to lock <0x000000076b8817a0> (a java.lang.Object)
        - locked <0x000000076b881790> (a java.lang.Object)
        at jstack.JStackDeadLock$$Lambda$1/558638686.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:745)

Found 1 deadlock.
```

可以轻易直观分析，两个锁被两个线程相互持有。

作者：理查德成
链接：https://www.jianshu.com/p/00b0455cd69c
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

## 【JVM性能调优】jstack和线程dump分析


**一、几个概念：**
1、jstack命令的语法格式：`jstack <pid>`，可用于查看java进程id。

2、Dump文件：Dump文件是进程的内存镜像。可以把程序的执行状态通过调试器保存到dump文件中。Dump文件是用来给驱动程序编写人员调试驱动程序用的，这种文件必须用专门的工具软件打开，比如使用Windbg。

在Windbg中可以通过.dump命令保存进程的dump文件。比如下面的命令把当前进程的镜像保存为c:\testdump.dmp文件：.dump /ma c:\testdump.dmp。

其中、ma参数表示dump文件应该包含进程的完整信息，包括整个用户态的内存，这样dump文件尺寸会比较大，信息非常全面。如果不是用、ma参数，保存下来的dump文件只包含了部分重要资料，比如寄存器和线程栈空间，文件尺寸会比较小，无法分析所有的数据。

3、java线程Dump：线程dump是非常有用的诊断java应用问题的工具，每一个java虚拟机都有及时生成显示所有线程在某一点状态的线程dump的能力。虽然各个java虚拟机线程dump打印输出格式上略微有一些不同，但是线程dump出来的信息包含线程基本信息；线程的运行状态、标识和调用的堆栈；调用的堆栈包含完整的类名，所执行的方法，如果可能的话还有源代码的行数。

JVM中的许多问题都可以使用线程dump文件来进行诊断，其中比较典型的包括线程阻塞，CPU使用率过高，JVM Crash，堆内存不足和类装载等问题。

一般情况下，通过jstack输出的线程信息主要包括：jvm自身线程、用户线程等。其中jvm线程会在jvm启动时就会存在。对于用户线程则是在用户访问时才会生成。

```
#jstack PID1
```

![这里写图片描述](https://img-blog.csdn.net/20180222212206215?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbG1iNTU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
或者可以使用一下命令将线程信息存入文件中：`#jstack -l pid > jstack.log`

其中标注daemon字样的是后台线程。以上的用户线程中包括：

> 1、线程的一些基本信息：名称、优先级及id
> 2、线程状态：waiting on condition等
> 3、线程的调用栈
> 4、线程锁住的资源：locked<0x3f63d600>


**二、Monitor（监视器）**
 在多线程的java程序中，实现线程之间的同步，就要说说Monitor。Monitor是java中用以实现线程之间的互斥与协作的主要手段，它可以看成是对象或者Class的锁。每一个对象都有，也仅有一个Monitor。下面这个图描述了线程和Monitor之间的关系，以及线程的状态转换图：
![这里写图片描述](https://img-blog.csdn.net/20180222212348240?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbG1iNTU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

> 1、进入区（Entry Set）：表示线程通过synchronized要求获取对象的锁。如果对象未被锁住，则进入拥有者；否则在进入区等待。一旦对象锁被其他线程释放，立即参与竞争。
> 2、拥有者（The Owner）：表示某一线程成功竞争到对象锁。
> 3、等待区（Wait Set）：表示线程通过对象的wait方法释放对象的锁，并在等待区等待被唤醒。

 从图中可以看出，一个 Monitor在某个时刻，只能被一个线程拥有，该线程就是 “Active Thread”，而其它线程都是 “Waiting Thread”，分别在两个队列 “ Entry Set”和 “Wait Set”里面等候。在 “Entry Set”中等待的线程状态是 “Waiting for monitor entry”，而在“Wait Set”中等待的线程状态是 “in Object.wait()”。 先看 “Entry Set”里面的线程。我们称被 synchronized保护起来的代码段为临界区。当一个线程申请进入临界区时，它就进入了 “Entry Set”队列。对应的 code就像：

```
synchronized(obj){
        ……
}
1234
```

**三、调用修饰：**
 表示线程在方法调用时额外的重要操作。线程dump分析的重要信息。修饰上方的方法调用。

> 1、locked<地址>目标：使用synchronized申请对象锁成功，监视器的拥有者；
> 2、waiting to lock<地址>目标：使用synchronized申请对象锁未成功，在进入区等待；
> 3、waiting on<地址>目标：使用synchronized申请对象锁成功后，调用了wait方法，进入对象的等待区等待。在调用栈顶出线，线程状态为WAITING或TIMED_WAITING；
> 4、parking to wait for<地址>目标：park是基本的线程阻塞原语，不通过监视器在对象上阻塞。随concurrent包出现的新的机制，与synchronized体系不同；

**四、线程状态**
 想要通过jstack命令来分析线程的情况的话，首先要知道线程都有哪些状态，下面这些状态是我们使用jstack命令查看线程堆栈信息时可能会看到的线程的几种状态：

> 1、NEW,未启动的。不会出现在Dump中。
> 2、RUNNABLE,在虚拟机内执行的。
> 3、BLOCKED,受阻塞并等待监视器锁。
> 4、WATING,无限期等待另一个线程执行特定操作。
> 5、TIMED_WATING,有时限的等待另一个线程的特定操作。
> 6、TERMINATED,已退出的。

**五、线程动作：**
线程状态产生的原因：

> 1、runnable：状态一般为RUNNABLE，表示线程具备所有运行条件，在运行队列中准备操作系统的调度，或者正在运行。
> 2、in Object.wait()：等待区等待，状态为WAITING或TIMED_WAITING。
> 3、waiting for monitor entry：进入区等待，状态为BLOCKED。
> 4、waiting on condition：等待去等待，被park。
> 5、sleeping：休眠的线程，调用了Thread.sleep()。

 Wait on condition 该状态出现在线程等待某个条件的发生。具体是什么原因，可以结合 stacktrace来分析。 最常见的情况就是线程处于sleep状态，等待被唤醒。 常见的情况还有等待网络IO：在java引入nio之前，对于每个网络连接，都有一个对应的线程来处理网络的读写操作，即使没有可读写的数据，线程仍然阻塞在读写操作上，这样有可能造成资源浪费，而且给操作系统的线程调度也带来压力。
 在 NIO里采用了新的机制，编写的服务器程序的性能和可扩展性都得到提高。 正等待网络读写，这可能是一个网络瓶颈的征兆。因为网络阻塞导致线程无法执行。一种情况是网络非常忙，几 乎消耗了所有的带宽，仍然有大量数据等待网络读 写；另一种情况也可能是网络空闲，但由于路由等问题，导致包无法正常的到达。所以要结合系统的一些性能观察工具来综合分析，比如 netstat统计单位时间的发送包的数目，如果很明显超过了所在网络带宽的限制 ; 观察 cpu的利用率，如果系统态的 CPU时间，相对于用户态的 CPU时间比例较高；如果程序运行在 Solaris 10平台上，可以用 dtrace工具看系统调用的情况，如果观察到 read/write的系统调用的次数或者运行时间遥遥领先；这些都指向由于网络带宽所限导致的网络瓶颈。

**六、线程分析**
\1. JVM 线程
 在线程中，有一些 JVM内部的后台线程，来执行譬如垃圾回收，或者低内存的检测等等任务，这些线程往往在 JVM初始化的时候就存在，如下所示：

```
1. "Low Memory Detector" daemon prio=10 tid=0x081465f8 nid=0x7 runnable [0x00000000..0x00000000]  
2.         "CompilerThread0" daemon prio=10 tid=0x08143c58 nid=0x6 waiting on condition [0x00000000..0xfb5fd798]  
3.         "Signal Dispatcher" daemon prio=10 tid=0x08142f08 nid=0x5 waiting on condition [0x00000000..0x00000000]  
4.         "Finalizer" daemon prio=10 tid=0x08137ca0 nid=0x4 in Object.wait() [0xfbeed000..0xfbeeddb8]  
5.   
6.         at java.lang.Object.wait(Native Method)  
7.   
8.         - waiting on <0xef600848> (a java.lang.ref.ReferenceQueue$Lock)  
9.   
10.         at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:116)  
11.   
12.         - locked <0xef600848> (a java.lang.ref.ReferenceQueue$Lock)  
13.   
14.         at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:132)  
15.   
16.         at java.lang.ref.Finalizer$FinalizerThread.run(Finalizer.java:159)  
17.   
18.         "Reference Handler" daemon prio=10 tid=0x081370f0 nid=0x3 in Object.wait() [0xfbf4a000..0xfbf4aa38]  
19.   
20.         at java.lang.Object.wait(Native Method)  
21.   
22.         - waiting on <0xef600758> (a java.lang.ref.Reference$Lock)  
23.   
24.         at java.lang.Object.wait(Object.java:474)  
25.   
26.         at java.lang.ref.Reference$ReferenceHandler.run(Reference.java:116)  
27.   
28.         - locked <0xef600758> (a java.lang.ref.Reference$Lock)  
29.   
30.         "VM Thread" prio=10 tid=0x08134878 nid=0x2 runnable  
31.   
32.         "VM Periodic Task Thread" prio=10 tid=0x08147768 nid=0x8 waiting on condition</span>  
1234567891011121314151617181920212223242526272829303132
```

我们更多的是要观察用户级别的线程，如下所示：

```
1.   "Thread-1" prio=10 tid=0x08223860 nid=0xa waiting on condition [0xef47a000..0xef47ac38]  
2.   
3.         at java.lang.Thread.sleep(Native Method)  
4.   
5.         at testthread.MySleepingThread.method2(MySleepingThread.java:53)  
6.   
7.         - locked <0xef63d600> (a testthread.MySleepingThread)  
8.   
9.         at testthread.MySleepingThread.run(MySleepingThread.java:35)  
10.   
11.         at java.lang.Thread.run(Thread.java:595) </span>  
1234567891011
```

我们能看到：
\* 线程的状态： waiting on condition
\* 线程的调用栈
\* 线程的当前锁住的资源： <0xef63d600>


\2. 线程的状态分析
 正如我们刚看到的那样，线程的状态是一个重要的指标，它会显示在线程 Stacktrace的头一行结尾的地方。那么线程常见的有哪些状态呢？线程在什么样的情况下会进入这种状态呢？我们能从中发现什么线索？

2.1 Runnable
 该状态表示线程具备所有运行条件，在运行队列中准备操作系统的调度，或者正在运行。

2.2 Wait on condition
 该状态出现在线程等待某个条件的发生。具体是什么原因，可以结合 stacktrace来分析。最常见的情况是线程在等待网络的读写，比如当网络数据没有准备好读时，线程处于这种等待状态，而一旦有数据准备好读之后，线程会重新激活，读取并处理数据。在 Java引入 NewIO之前，对于每个网络连接，都有一个对应的线程来处理网络的读写操作，即使没有可读写的数据，线程仍然阻塞在读写操作上，这样有可能造成资源浪费，而且给操作系统的线程调度也带来压力。在 NewIO里采用了新的机制，编写的服务器程序的性能和可扩展性都得到提高。
 如果发现有大量的线程都在处在 Wait on condition，从线程 stack看， 正等待网络读写，这可能是一个网络瓶颈的征兆。因为网络阻塞导致线程无法执行。一种情况是网络非常忙，几 乎消耗了所有的带宽，仍然有大量数据等待网络读 写；另一种情况也可能是网络空闲，但由于路由等问题，导致包无法正常的到达。所以要结合系统的一些性能观察工具来综合分析，比如 netstat统计单位时间的发送包的数目，如果很明显超过了所在网络带宽的限制 ; 观察 cpu的利用率，如果系统态的 CPU时间，相对于用户态的 CPU时间比例较高；如果程序运行在 Solaris 10平台上，可以用 dtrace工具看系统调用的情况，如果观察到 read/write的系统调用的次数或者运行时间遥遥领先；这些都指向由于网络带宽所限导致的网络瓶颈。另外一种出现 Wait on condition的常见情况是该线程在 sleep，等待 sleep的时间到了时候，将被唤醒。

2.3 Waiting for monitor entry 和 in Object.wait()
 在多线程的 JAVA程序中，实现线程之间的同步，就要说说 Monitor。 Monitor是 Java中用以实现线程之间的互斥与协作的主要手段，它可以看成是对象或者 Class的锁。每一个对象都有，也仅有一个 monitor。每个 Monitor在某个时刻，只能被一个线程拥有，该线程就是 “Active Thread”，而其它线程都是 “Waiting Thread”，分别在两个队列 “ Entry Set”和 “Wait Set”里面等候。在 “Entry Set”中等待的线程状态是 “Waiting for monitor entry”，而在 “Wait Set”中等待的线程状态是 “in Object.wait()”。
先看 “Entry Set”里面的线程。我们称被 synchronized保护起来的代码段为临界区。当一个线程申请进入临界区时，它就进入了 “Entry Set”队列。对应的 code就像：

```
synchronized(obj) {
.........

}1234
```


这时有两种可能性：
1、该 monitor不被其它线程拥有， Entry Set里面也没有其它等待线程。本线程即成为相应类或者对象的 Monitor的 Owner，执行临界区的代码
2、该 monitor被其它线程拥有，本线程在 Entry Set队列中等待。

 在第一种情况下，线程将处于 “Runnable”的状态，而第二种情况下，线程 DUMP会显示处于 “waiting for monitor entry”。如下所示：

```
1. "Thread-0" prio=10 tid=0x08222eb0 nid=0x9 waiting for monitor entry [0xf927b000..0xf927bdb8]  
2.   
3. at testthread.WaitThread.run(WaitThread.java:39)  
4.   
5. - waiting to lock <0xef63bf08> (a java.lang.Object)  
6.   
7. - locked <0xef63beb8> (a java.util.ArrayList)  
8.   
9. at java.lang.Thread.run(Thread.java:595)  
123456789
```

 临界区的设置，是为了保证其内部的代码执行的原子性和完整性。但是因为临界区在任何时间只允许线程串行通过，这 和我们多线程的程序的初衷是相反的。 如果在多线程的程序中，大量使用 synchronized，或者不适当的使用了它，会造成大量线程在临界区的入口等待，造成系统的性能大幅下降。如果在线程 DUMP中发现了这个情况，应该审查源码，改进程序。
 现在我们再来看现在线程为什么会进入 “Wait Set”。当线程获得了 Monitor，进入了临界区之后，如果发现线程继续运行的条件没有满足，它则调用对象（一般就是被 synchronized 的对象）的 wait() 方法，放弃了 Monitor，进入 “Wait Set”队列。只有当别的线程在该对象上调用了 notify() 或者 notifyAll() ， “ Wait Set”队列中线程才得到机会去竞争，但是只有一个线程获得对象的 Monitor，恢复到运行态。在 “Wait Set”中的线程， DUMP中表现为： in Object.wait()，类似于：

```
1. "Thread-1" prio=10 tid=0x08223250 nid=0xa in Object.wait() [0xef47a000..0xef47aa38]  
2.   
3.         at java.lang.Object.wait(Native Method)  
4.   
5.         - waiting on <0xef63beb8> (a java.util.ArrayList)  
6.   
7.         at java.lang.Object.wait(Object.java:474)  
8.   
9.         at testthread.MyWaitThread.run(MyWaitThread.java:40)  
10.   
11.         - locked <0xef63beb8> (a java.util.ArrayList)  
12.   
13.         at java.lang.Thread.run(Thread.java:595)  
12345678910111213
```

仔细观察上面的 DUMP信息，你会发现它有以下两行：
\- locked <0xef63beb8> (a java.util.ArrayList)
\- waiting on <0xef63beb8> (a java.util.ArrayList)
 这里需要解释一下，为什么先 lock了这个对象，然后又 waiting on同一个对象呢？让我们看看这个线程对应的代码：

```
1. synchronized(obj) {  
2.        .........  
3.        obj.wait();  
4.        .........  
5. }   
12345
```

 线程的执行中，先用 synchronized 获得了这个对象的 Monitor（对应于 locked <0xef63beb8> ）。当执行到 obj.wait(), 线程即放弃了 Monitor的所有权，进入 “wait set”队列（对应于 waiting on <0xef63beb8> ）。
 往往在你的程序中，会出现多个类似的线程，他们都有相似的 DUMP信息。这也可能是正常的。比如，在程序中，有多个服务线程，设计成从一个队列里面读取请求数据。这个队列就是 lock以及 waiting on的对象。当队列为空的时候，这些线程都会在这个队列上等待，直到队列有了数据，这些线程被 Notify，当然只有一个线程获得了 lock，继续执行，而其它线程继续等待。

**七. JDK 5.0 的 lock**
 上面我们提到如果 synchronized和 monitor机制运用不当，可能会造成多线程程序的性能问题。在 JDK 5.0中，引入了 Lock机制，从而使开发者能更灵活的开发高性能的并发多线程程序，可以替代以往 JDK中的 synchronized和 Monitor的 机制。但是，要注意的是，因为 Lock类只是一个普通类， JVM无从得知 Lock对象的占用情况，所以在线程 DUMP中，也不会包含关于 Lock的信息， 关于死锁等问题，就不如用 synchronized的编程方式容易识别。

**八、使用实例**
1、jstack pid

```
~$ jps -ml
org.apache.catalina.startup.Bootstrap
~$ jstack 56612013-04-16 21:09:27
Full thread dump Java HotSpot(TM) Server VM (20.10-b01 mixed mode):

"Attach Listener" daemon prio=10 tid=0x70e95400 nid=0x2265 waiting on condition [0x00000000]
java.lang.Thread.State: RUNNABLE

"http-bio-8080-exec-20" daemon prio=10 tid=0x08a35800 nid=0x1d42 waiting on condition [0x70997000]
java.lang.Thread.State: WAITING (parking)
at sun.misc.Unsafe.park(Native Method)
- parking to wait for <0x766a27b8> (a java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject)
at java.util.concurrent.locks.LockSupport.park(LockSupport.java:156)
at java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject.await(AbstractQueuedSynchronizer.java:1987)
at java.util.concurrent.LinkedBlockingQueue.take(LinkedBlockingQueue.java:399)
at org.apache.tomcat.util.threads.TaskQueue.take(TaskQueue.java:104)
at org.apache.tomcat.util.threads.TaskQueue.take(TaskQueue.java:32)
at java.util.concurrent.ThreadPoolExecutor.getTask(ThreadPoolExecutor.java:947)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:907)
at java.lang.Thread.run(Thread.java:662)
........123456789101112131415161718192021
```

\#jstack -l 4089 >1.txt，查看1.txt内容如下所示：

```
2014-03-14 10:47:04
Full thread dump Java HotSpot(TM) Client VM (20.45-b01 mixed mode, sharing):

"Attach Listener" daemon prio=10 tid=0x08251400 nid=0x11bd runnable [0x00000000]
java.lang.Thread.State: RUNNABLE

Locked ownable synchronizers:
- None

"DestroyJavaVM" prio=10 tid=0xb3a0a800 nid=0xffa waiting on condition [0x00000000]
java.lang.Thread.State: RUNNABLE

Locked ownable synchronizers:
- None

"Query Listener" prio=10 tid=0xb3a09800 nid=0x1023 runnable [0xb3b72000]
java.lang.Thread.State: RUNNABLE
at java.net.PlainSocketImpl.socketAccept(Native Method)
at java.net.PlainSocketImpl.accept(PlainSocketImpl.java:408)
- locked <0x70a84430> (a java.net.SocksSocketImpl)
at java.net.ServerSocket.implAccept(ServerSocket.java:462)
at java.net.ServerSocket.accept(ServerSocket.java:430)
at com.sun.tools.hat.internal.server.QueryListener.waitForRequests(QueryListener.java:76)
at com.sun.tools.hat.internal.server.QueryListener.run(QueryListener.java:65)
at java.lang.Thread.run(Thread.java:662)
Locked ownable synchronizers:
- None

"Low Memory Detector" daemon prio=10 tid=0x08220400 nid=0x1000 runnable [0x00000000]
java.lang.Thread.State: RUNNABLE

Locked ownable synchronizers:
- None

"C1 CompilerThread0" daemon prio=10 tid=0x08214c00 nid=0xfff waiting on condition [0x00000000]
java.lang.Thread.State: RUNNABLE

Locked ownable synchronizers:
- None

"Signal Dispatcher" daemon prio=10 tid=0x08213000 nid=0xffe runnable [0x00000000]
java.lang.Thread.State: RUNNABLE

Locked ownable synchronizers:
- None

"Finalizer" daemon prio=10 tid=0x0820bc00 nid=0xffd in Object.wait() [0xb5075000]
java.lang.Thread.State: WAITING (on object monitor)
at java.lang.Object.wait(Native Method)
- waiting on <0x7a2b6f50> (a java.lang.ref.ReferenceQueue$Lock)
at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:118)
- locked <0x7a2b6f50> (a java.lang.ref.ReferenceQueue$Lock)
at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:134)
at java.lang.ref.Finalizer$FinalizerThread.run(Finalizer.java:171)

Locked ownable synchronizers:
- None

"Reference Handler" daemon prio=10 tid=0x0820a400 nid=0xffc in Object.wait() [0xb50c7000]
java.lang.Thread.State: WAITING (on object monitor)
at java.lang.Object.wait(Native Method)
- waiting on <0x7a2b6fe0> (a java.lang.ref.Reference$Lock)
at java.lang.Object.wait(Object.java:485)
at java.lang.ref.Reference$ReferenceHandler.run(Reference.java:116)
- locked <0x7a2b6fe0> (a java.lang.ref.Reference$Lock)

Locked ownable synchronizers:
- None

"VM Thread" prio=10 tid=0x08200000 nid=0xffb runnable

"VM Periodic Task Thread" prio=10 tid=0x08222400 nid=0x1001 waiting on condition

JNI global references: 13171234567891011121314151617181920212223242526272829303132333435363738394041424344454647484950515253545556575859606162636465666768697071727374
```

 一般情况下，通过jstack输出的线程信息主要包括：jvm自身线程、用户线程等。其中jvm线程会在jvm启动时就会存在。对于用户线程则是在用户访问时才会生成。

2、jstack 查看线程具体在做什么，可看出哪些线程在长时间占用CPU，尽快定位问题和解决问题:[JVM性能调优——使用jstack找出最耗CPU的java线程](http://blog.csdn.net/lmb55/article/details/79233453)


**九、遇到线程问题时如何分析**
1、线程Dump的分析原则
 结合代码阅读的推理。需要线程Dump和源码的相互推导和印证。造成Bug的根源往往丌会在调用栈上直接体现,一定格外注意线程当前调用之前的所有调用。
**入手点**
进入区等待

```
"d&a-3588" daemon waiting for monitor entry [0x000000006e5d5000]
java.lang.Thread.State: BLOCKED (on object monitor)
at com.jiuqi.dna.bap.authority.service.UserService$LoginHandler.handle()
- waiting to lock <0x0000000602f38e90> (a java.lang.Object)
at com.jiuqi.dna.bap.authority.service.UserService$LoginHandler.handle()12345
```

线程状态BLOCKED,线程动作wait on monitor entry,调用修饰waiting to lock总是一起出现。表示在代码级别已经存在冲突的调用。必然有问题的代码,需要尽可能减少其发生。

同步块阻塞
一个线程锁住某对象,大量其他线程在该对象上等待。

```
"blocker" runnable
java.lang.Thread.State: RUNNABLE
at com.jiuqi.hcl.javadump.Blocker$1.run(Blocker.java:23)
- locked <0x00000000eb8eff68> (a java.lang.Object)
"blockee-11" waiting for monitor entry
java.lang.Thread.State: BLOCKED (on object monitor)
at com.jiuqi.hcl.javadump.Blocker$2.run(Blocker.java:41)
- waiting to lock <0x00000000eb8eff68> (a java.lang.Object)
"blockee-86" waiting for monitor entry
java.lang.Thread.State: BLOCKED (on object monitor)
at com.jiuqi.hcl.javadump.Blocker$2.run(Blocker.java:41)
- waiting to lock <0x00000000eb8eff68> (a java.lang.Object)123456789101112
```

持续运行的IO IO操作是可以以RUNNABLE状态达成阻塞。例如:数据库死锁、网络读写。 格外注意对IO线程的真实状态的分析。 一般来说,被捕捉到RUNNABLE的IO调用,都是有问题的。
 以下堆栈显示： 线程状态为RUNNABLE。 调用栈在SocketInputStream或SocketImpl上,socketRead0等方法。 调用栈包含了jdbc相关的包。很可能发生了数据库死锁

```
"d&a-614" daemon prio=6 tid=0x0000000022f1f000 nid=0x37c8 runnable
[0x0000000027cbd000]
java.lang.Thread.State: RUNNABLE
at java.net.SocketInputStream.socketRead0(Native Method)
at java.net.SocketInputStream.read(Unknown Source)
at oracle.net.ns.Packet.receive(Packet.java:240)
at oracle.net.ns.DataPacket.receive(DataPacket.java:92)
at oracle.net.ns.NetInputStream.getNextPacket(NetInputStream.java:172)
at oracle.net.ns.NetInputStream.read(NetInputStream.java:117)
at oracle.jdbc.driver.T4CMAREngine.unmarshalUB1(T4CMAREngine.java:1034)
at oracle.jdbc.driver.T4C8Oall.receive(T4C8Oall.java:588)1234567891011
```

**分线程调度的休眠**
正常的线程池等待

```
"d&a-131" in Object.wait()
java.lang.Thread.State: TIMED_WAITING (on object monitor)
at java.lang.Object.wait(Native Method)
at com.jiuqi.dna.core.impl.WorkingManager.getWorkToDo(WorkingManager.java:322)
- locked <0x0000000313f656f8> (a com.jiuqi.dna.core.impl.WorkingThread)
at com.jiuqi.dna.core.impl.WorkingThread.run(WorkingThread.java:40)123456
```


可疑的线程等待

```
"d&a-121" in Object.wait()
java.lang.Thread.State: WAITING (on object monitor)
at java.lang.Object.wait(Native Method)
at java.lang.Object.wait(Object.java:485)
at com.jiuqi.dna.core.impl.AcquirableAccessor.exclusive()
- locked <0x00000003011678d8> (a com.jiuqi.dna.core.impl.CacheGroup)
at com.jiuqi.dna.core.impl.Transaction.lock()1234567
```


**入手点总结**

> wait on monitor entry： 被阻塞的,肯定有问题
> runnable ： 注意IO线程
> in Object.wait()： 注意非线程池等待


2、死锁分析
 学会了怎么使用jstack命令之后，我们就可以看看，如何使用jstack分析死锁了，这也是我们一定要掌握的内容。 啥叫死锁？ 所谓死锁： 是指两个或两个以上的进程在执行过程中，由于竞争资源或者由于彼此通信而造成的一种阻塞的现象，若无外力作用，它们都将无法推进下去。此时称系统处于死锁状态或系统产生了死锁，这些永远在互相等待的进程称为死锁进程。 说白了，我现在想吃鸡蛋灌饼，桌子上放着鸡蛋和饼，但是我和我的朋友同时分别拿起了鸡蛋和病，我手里拿着鸡蛋，但是我需要他手里的饼。他手里拿着饼，但是他想要我手里的鸡蛋。就这样，如果不能同时拿到鸡蛋和饼，那我们就不能继续做后面的工作（做鸡蛋灌饼）。所以，这就造成了死锁。 看一段死锁的程序：

```
package javaCommand;
public class JStackDemo {
public static void main(String[] args) {
Thread t1 = new Thread(new DeadLockclass(true));//建立一个线程
Thread t2 = new Thread(new DeadLockclass(false));//建立另一个线程
t1.start();//启动一个线程
t2.start();//启动另一个线程 }
}
class DeadLockclass implements Runnable {
public boolean falg;// 控制线程 DeadLockclass(boolean falg) {
this.falg = falg;
}
public void run() {
/**
* 如果falg的值为true则调用t1线程
*/
if (falg) {
while (true) {
synchronized (Suo.o1) {
System.out.println("o1 " + Thread.currentThread().getName());
synchronized (Suo.o2) {
System.out.println("o2 " + Thread.currentThread().getName());
}
}
}
}
/**
* 如果falg的值为false则调用t2线程
*/
else {
while (true) {
synchronized (Suo.o2) {
System.out.println("o2 " + Thread.currentThread().getName());
synchronized (Suo.o1) {
System.out.println("o1 " + Thread.currentThread().getName());
}
}
}
}
}
}

class Suo {
static Object o1 = new Object();
static Object o2 = new Object();
}12345678910111213141516171819202122232425262728293031323334353637383940414243444546
```


当我启动该程序时，我们看一下控制台：
 我们发现，程序只输出了两行内容，然后程序就不再打印其它的东西了，但是程序并没有停止。这样就产生了死锁。 当线程1使用synchronized锁住了o1的同时，线程2也是用synchronized锁住了o2。当两个线程都执行完第一个打印任务的时候，线程1想锁住o2，线程2想锁住o1。但是，线程1当前锁着o1，线程2锁着o2。所以两个想成都无法继续执行下去，就造成了死锁。
 然后，我们使用jstack来看一下线程堆栈信息：

```
Found one Java-level deadlock:

"Thread-1":
waiting to lock monitor 0x00007f0134003ae8 (object 0x00000007d6aa2c98, a java.lang.Object),
which is held by "Thread-0""Thread-0":
waiting to lock monitor 0x00007f0134006168 (object 0x00000007d6aa2ca8, a java.lang.Object),
which is held by "Thread-1"

Java stack information for the threads listed above:
===================================================
"Thread-1":
at javaCommand.DeadLockclass.run(JStackDemo.java:40)
- waiting to lock <0x00000007d6aa2c98> (a java.lang.Object)
- locked <0x00000007d6aa2ca8> (a java.lang.Object)
at java.lang.Thread.run(Thread.java:745)
"Thread-0":
at javaCommand.DeadLockclass.run(JStackDemo.java:27)
- waiting to lock <0x00000007d6aa2ca8> (a java.lang.Object)
- locked <0x00000007d6aa2c98> (a java.lang.Object)
at java.lang.Thread.run(Thread.java:745)1234567891011121314151617181920
```


 Found 1 deadlock.堆栈写的很明显，它告诉我们 Found one Java-level deadlock，然后指出造成死锁的两个线程的内容。然后，又通过 Java stack information for the threads listed above来显示更详细的死锁的信息。 他说
Thread-1在想要执行第40行的时候，当前锁住了资源<0x00000007d6aa2ca8>,但是他在等待资源<0x00000007d6aa2c98>Thread-0在想要执行第27行的时候，当前锁住了资源<0x00000007d6aa2c98>,但是他在等待资源<0x00000007d6aa2ca8> 由于这两个线程都持有资源，并且都需要对方的资源，所以造成了死锁。 原因我们找到了，就可以具体问题具体分析，解决这个死锁了。

3、热锁分析
 热锁，也往往是导致系统性能瓶颈的主要因素。其表现特征为，由于多个线程对临界区，或者锁的竞争，可能出现：
\* 频繁的线程的上下文切换：从操作系统对线程的调度来看，当 线程在等待资源而阻塞的时候，操作系统会将之切换出来，放到等待的队列，当线程获得资源之后，调度算法会将这个线程切换进去，放到执行队列中。
\* 大量的系统调用：因为线程的上下文切换，以及热锁的竞争，或 者临界区的频繁的进出，都可能导致大量的系统调用。
\* 大部分 CPU开销用在 “系统态 ”：线程上下文切换，和系统调用，都会导致 CPU在 “系统态 ”运行，换而言之，虽然系统很忙碌，但是 CPU用在 “用户态 ”的比例较小，应用程序得不到充分的 CPU资源。
\* 随着 CPU数目的增多，系统的性能反而下降。因为 CPU数目多，同 时运行的线程就越多，可能就会造成更频繁的线程上下文切换和系统态的 CPU开销，从而导致更糟糕的性能。
 上面的描述，都是一个 scalability（可扩展性）很差的系统的表现。从整体的性能指标看，由于线程热锁的存在，程序的响应时间会变长，吞吐量会降低。
 那么，怎么去了解 “热锁 ”出现在什么地方呢？一个重要的方法还是结合操作系统的各种工具观察系统资源使用状况，以及收集 Java线程的 DUMP信息，看线程都阻塞在什么方法上，了解原因，才能找到对应的解决方法。
  我们曾经遇到过这样的例子，程序运行时，出现了以上指出的各种现象，通过观察操作系统的资源使用统计信息，以及线程 DUMP信息，确定了程序中热锁的存在，并发现大多数的线程状态都是 Waiting for monitor entry或者 Wait on monitor，且是阻塞在压缩和解压缩的方法上。后来采用第三方的压缩包 javalib替代 JDK自带的压缩包后，系统的性能提高了几倍。

**其他**
 虚拟机执行Full GC时,会阻塞所有的用户线程。因此,即时获取到同步锁的线程也有可能被阻塞。 在查看线程Dump时,首先查看内存使用情况。

jstack -m 会打印出JVM堆栈信息，涉及C、C++部分代码，可能需要配合gdb命令来分析。

**频繁GC问题或内存溢出问题**
一、使用jps查看线程ID
二、使用jstat -gc 3331 250 20 查看gc情况，一般比较关注PERM区的情况，查看GC的增长情况。
三、使用jstat -gccause：额外输出上次GC原因
四、使用jmap -dump:format=b,file=heapDump 3331生成堆转储文件
五、使用jhat或者可视化工具（Eclipse Memory Analyzer 、IBM HeapAnalyzer）分析堆情况。
六、结合代码解决内存溢出或泄露问题。

**死锁问题**
一、使用jps查看线程ID
二、使用jstack 3331：查看线程情况