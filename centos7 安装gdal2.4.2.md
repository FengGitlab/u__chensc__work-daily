安装环境

```bash
yum  -y  groupinstall "Development tools"
yum -y install zlib-devel
yum install sqlite-devel
yum install libzstd-devel sqlite-devel libwebp-devel hdf5-devel
```

# Install Proj

GDAL needs Proj:

```
$ cd /tmp
$ wget https://download.osgeo.org/proj/proj-6.1.1.tar.gz
$ tar xf proj-6.1.1.tar.gz 
$ cd proj-6.1.1
$ ./configure --prefix=/export/apps/proj/6.1.1
$ make -j4
$ sudo mkdir -p /export/apps/proj/6.1.1
$ sudo chown aorth /export/apps/proj/6.1.1
$ make install
$ sudo chown -R root:root /export/apps/proj/6.1.1
```

# [](https://gist.github.com/alanorth/9681766ed4c737adfb48a4ef549a8503#install-gdal)Install GDAL

```
$ cd /tmp
$ wget https://download.osgeo.org/gdal/2.4.2/gdal-2.4.2.tar.gz
$ tar xf gdal-2.4.2.tar.gz
$ cd gdal-2.4.2
$ sudo yum install libzstd-devel sqlite-devel libwebp-devel hdf5-devel
$ ./configure --prefix=/export/apps/gdal/2.4.2 --with-proj=/export/apps/proj/6.1.1
$ make -j4
$ sudo mkdir -p /export/apps/gdal/2.4.2
$ sudo chown -R aorth /export/apps/gdal/2.4.2
$ make install
$ sudo chown -R root:root /export/apps/gdal/2.4.2
```

## 编译Java版gdal

```jsx
进入<gdal-dir>\swig\java修改java.opt文件，指定jdk的路径，<gdal-dir>为gdal文件夹。内容如下： 
JAVA_HOME = /opt/jdk1.8          //修改成自己的JAVA_HOME路径
JAVADOC=$(JAVA_HOME)/bin/javadoc 
JAVAC=$(JAVA_HOME)/bin/javac 
JAVA=$(JAVA_HOME)/bin/java 
JAR=$(JAVA_HOME)/bin/jar 
JAVA_INCLUDE=-I$(JAVA_HOME)/include -I$(JAVA_HOME)/include/linux 
```

## 编译动态链接库（需要ant环境）

进入进入<gdal-dir>\swig\java

```go
yum install ant -y 

make 
```

将编译好的动态库 libgdalalljni.so  
放到需要使用它的地方（一般放在 LD_LIBRARY_PATH的路径下面）



放入`JAVA_HOME/jre/amd64`下，gdal.jar 放入`JAVA_HOME/jre/ext`下

# 参考

[Centos 7.x 安装gdal2.4.0](https://www.jianshu.com/p/3173513d16a5)
