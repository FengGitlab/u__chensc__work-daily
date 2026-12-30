# 起因

目前运维安装了zabbix做服务监控，但最近一直收到zabbix-server的swap缓存占用过多问题

```text
故障通知
 告警时间：2024.12.1802:55:38
持续时间：5d 7h 31m 53s
主机：Zabbix server
告警信息：swap 分区使用率过高 (less than 35percent free)33.69 percent / 8 GB
```

实在受不住了这破玩意的告警，因此想处理下（破运维休产假）

# 排查

登录相应服务器，发现里面安装了marialdb、zabbix-server，其他的就没有其他东西。头痛。

## 先排查缓存占用问题

缓存占用情况

```shell
#free -h
              total        used        free      shared  buff/cache   available
Mem:            31G         20G        3.5G         87M        7.4G         10G
Swap:          8.0G        5.3G        2.7G

```

使用 排查占用情况

```shell
for i in $( cd /proc;ls |grep "^[0-9]"|awk ' $0 >100') ;do awk '/Swap:/{a=a+$2}END{print '"$i"',a/1024"M"}' /proc/$i/smaps 2>/dev/null ; done | sort -k2nr |head
```

```txt
25435 549.977M
25446 475.766M
24048 471.188M
25415 465.832M
24051 463.938M
24133 460.195M
24049 450.254M
25414 450.02M
24078 447.469M
24050 429.586M
```

用

```shell
ps -ef| grep pid
```

查看了下对应的pid使用的内存，发现全部都是破php占用的

```shell
apache   25414 24046  0 Feb20 ?        08:04:31 php-fpm: pool www
```

## 尝试重启mariadb、zabbix-server

因为不熟悉php，故想先重启下对应的服务看看是不是不可以联动重启对应的php

```shell
systemctl restart mysqld
systemctl restart zabbix-server
```

发现内存占用情况没有好转，故百度php 、fpm的相关问题

## 修改重启php-fpm

根据[ZABBIX使用一段时间后php-fpm占用大量内存问题-查因过程及解决](https://www.cnblogs.com/FcBlog11/articles/14450684.html)的描述，

1. zabbix上内存告警，显示最大内存占用超90%；

2. 使用glances命令查看进程<基于python的一个设备性能查看器，安装yum install -y glances>,发现php-fpm占用大量内存；

3. 而当前时间段并没有如此大量的web请求，怀疑原因为php-rpm的内存未正确的释放；

4. 修改/etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf，添加一下参数：

   ```
   pm.max_requests = 200
   ```

   > php-fpm工作进程处理完多少请求后自动重启，主要目的就是为了控制请求处理过程中的内存溢出；设置的范围是让第一进程与最后进程重启的时间间隔要在1m以上即为合理范围；

5. 重启web相关进程：`systemctl restart httpd rh-php72-php-fpm`

6. 最后重启恢复缓存占用

   # 总结

   垃圾php，各种奇奇怪怪怪怪的问题

