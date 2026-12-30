# nacos源码解析-项目启动运行

## nacos相关信息

官网：https://nacos.io

github地址：https://github.com/alibaba/nacos

## 源码下载

### 克隆源码

```bash
git clone https://github.com/alibaba/nacos.git
```

### 导入项目到idea

目录大致如下

![image-20220614145231080](nacos源码解析-项目启动运行.assets/image-20220614145231080.png)

### 选择分支

一般选择当前RELEASE的分支或者Tag，此处选择当前最新版本的2.1.0，等待idea自动构建完成项目。

![image-20220614150247399](nacos源码解析-项目启动运行.assets/image-20220614150247399.png)![image-20220614150332072](nacos源码解析-项目启动运行.assets/image-20220614150332072.png)

## idea配置启动方式

### 添加`Springboot`启动方式

添加一个启动方式，类型选择为`spring boot`，使用`nacos-console`模块，并选择`com.alibaba.nacos.Nacos`这个启动项，并添加单机启动参数

```shell
-Dnacos.standalone=true
```

![image-20220614151000343](nacos源码解析-项目启动运行.assets/image-20220614151000343.png)

## 运行程序

看到端口号信息，说明运行成功

![image-20220614151954256](nacos源码解析-项目启动运行.assets/image-20220614151954256.png)

访问地址：http://localhost:8848/nacos

Nacos默认账号为:nacos/nacos

![image-20220614152012072](nacos源码解析-项目启动运行.assets/image-20220614152012072.png)

## 常见问题

### 程序包xxx不存在

启动时，提示`程序包com.alibaba.nacos.consistency.entity不存在`

![image-20220614151237787](nacos源码解析-项目启动运行.assets/image-20220614151237787.png)

原因：一般是没有进行自动编译导致

解决方法：启动前先进行一次`maven compile` 

![image-20220614151849218](nacos源码解析-项目启动运行.assets/image-20220614151849218.png)

## 参考资料

<a href="https://juejin.cn/post/7086279219512082439">深入微服务-Nacos 源码编译运行</a>

