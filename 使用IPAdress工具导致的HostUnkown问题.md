### 使用java.net.InetAddress 的java.net.UnknownHostException 异常解决记录

```java
public  static String getLocalHostName(){
        InetAddress ia = null;
        try {
            ia = InetAddress.getLocalHost();
            return ia.getHostName();

        } catch (Exception e) {
            e.printStackTrace();
        }

        return null;
    }
```

在Windows上正常，部署到Linux机器上时，会导致 java.net.UnknownHostException异常，由InetAddress.getLocalHost()导致。

```shell
Caused by: java.net.UnknownHostException: qtbj-dmz-122: Temporary failure in name resolution
        at      at java.net.Inet6AddressImpl.lookupAllHostAddr(Native Method)
        at      at java.net.InetAddress$1.lookupAllHostAddr(InetAddress.java:901)
        at      at java.net.InetAddress.getAddressesFromNameService(InetAddress.java:1293)
        at      at java.net.InetAddress.getLocalHost(InetAddress.java:1469)
        at      ... 15 common frames omitted
```



搜索网上原因，为在getLocalHost 是一个native方法，由各系统实现。在Linux中，设置了hostname，但与/etc/hosts的设置值不一样或者只有

```reStructuredText
127.0.0.1   qtbj-dmz-122 localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```

通过比对/etc/hostname 设置的主机名与/etc/hosts的值对比，修改为一致即可。另，可以使用

```shell
sed '1i\172.10.13.44 zh_ct44' /etc/hosts
```

命令在hosts的首行增加该映射，问题解决