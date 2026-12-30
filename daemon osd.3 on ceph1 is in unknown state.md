ceph集群遇到aemon osd.3 on ceph1 is in unknown state

关机重启ceph集群，出现`daemon osd.3 on ceph1 is in unknown state`问题

```shell
ceph health detail
HEALTH_WARN 1 failed cephadm daemon(s)
[WRN] CEPHADM_FAILED_DAEMON: 1 failed cephadm daemon(s)
    daemon osd.3 on ceph1 is in unknown state

```

但实际上，osd.3这个名字已经被ceph4使用，考虑当初在创建ceph集群时osd命名有误导致

```shell
[root@OBT_PLATFORM_CEPH_OSD_172.10.10.89 13:48:46~]# ceph osd tree 
ID   CLASS  WEIGHT   TYPE NAME       STATUS  REWEIGHT  PRI-AFF
 -1         8.99934  root default                             
 -3         1.79999      host ceph1                           
  0    hdd  1.79999          osd.0       up   1.00000  1.00000
 -5         1.79999      host ceph2                           
  1    hdd  1.79999          osd.1       up   1.00000  1.00000
 -7         1.79979      host ceph3                           
  2    hdd  1.79979          osd.2       up   1.00000  1.00000
 -9         1.79979      host ceph4                           
  3    hdd  1.79979          osd.3       up   1.00000  1.00000
-11         1.79979      host ceph5                           
  4    hdd  1.79979          osd.4       up   1.00000  1.00000

```

```shell
[root@OBT_PLATFORM_CEPH_OSD_172.10.10.89 13:47:34~]# ceph orch ps --daemon_type osd --host ceph1
NAME   HOST   STATUS        REFRESHED  AGE  VERSION    IMAGE NAME               IMAGE ID      CONTAINER ID  
osd.0  ceph1  running (2h)  9m ago     22M  15.2.13    docker.io/ceph/ceph:v15  2cf504fded39  fd29b8c495c6  
osd.1  ceph2  running (9M)  9m ago     22M  15.2.13    docker.io/ceph/ceph:v15  2cf504fded39  bb1624e7bf64  
osd.2  ceph3  running (3h)  9m ago     22M  15.2.13    docker.io/ceph/ceph:v15  2cf504fded39  ccba11373fbf  
osd.3  ceph1  unknown       9m ago     21M  <unknown>  docker.io/ceph/ceph:v15  <unknown>     <unknown>     
osd.3  ceph4  running (2h)  9m ago     19M  15.2.13    docker.io/ceph/ceph:v15  2cf504fded39  336161ca894f  
osd.4  ceph5  running (2h)  9m ago     19M  15.2.13    docker.io/ceph/ceph:v15  2cf504fded39  82a09dbb62c0  

```

解决方案

考虑将启动ceph1 osd.3移除或者启动，

直接删除osd.3服务

```shell
ceph orch daemon rm osd.3 --force
```

然后重新添加osd，缺点，会自动进行平衡，非常耗时，应该再前置设置不要进行平衡，然后重新添加这些osd的

**教训，在删除osd的时候，应该不勾选保留osd编号，省得后面的osd.3在两个子节点上**

## 参考教程

# [删除osd后引起的CEPHADM_FAILED_DAEMON错误](https://www.cnblogs.com/st2021/p/15026526.html)

CEPHADM_FAILED_DAEMON: 1 failed cephadm daemon(s)

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143226480-816906408.png)

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143226787-1633685654.png)

  

图形界面下 mark out 并delete一块硬盘后，系统健康状态显示daemon守护进程ERROR状态

  

Mark OSD flags (out, in, down, lost, …)

Note: osd must be marked down before marking lost.

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143227036-905978066.png)

  

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143227317-1143697293.png)

没有勾选保留OSD ID，新加入的硬盘会使用到旧硬盘的OSD ID

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143227621-42629855.png)

  

  

如果是用命令行，操作如下：

  

将节点状态标记为out （节点已经不再提供服务）

ceph osd out osd.3

  

从crush中移除节点（不删除会影响到当前主机的host crush weight）

ceph osd crush remove osd.3

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143228049-1070051267.png)

  

删除节点

ceph osd rm osd.3

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143228465-1882475820.png)

  

  

删除节点认证（不删除编号会占住）

ceph auth ls

ceph auth del osd.3

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143228855-459089991.png)

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143229246-697217328.png)

  

  

列出所有daemons，确认哪个有异常

ceph orch ps

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143229604-2015516393.png)

  

  

ceph orch daemon stop osd.3

重启节点后后还是会自动启动daemon进程

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143229862-1232799439.png)

  

强制删除

ceph orch daemon rm osd.3 --force

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143230085-1598275627.png)

   

重启后，系统Health OK

  

 

 

**可能出现的异常：**

前面因没有保留OSD ID，新加入的硬盘会使用此ID，如果此时删除错误的daemon，会连同将使用相同OSD ID的正常daemon一起删除，引起所在节点启动daemon时出错

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143230341-231664533.png)

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143230587-1616774134.png)

  

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143230807-820743626.png)

  

![img](https://img2020.cnblogs.com/blog/2307449/202107/2307449-20210718143231089-1220622457.png)

  

ssh-copy-id -f -i ceph.pub root@ceph-mon2

重新复制ceph.pub并重启ceph-mon2，至此health OK