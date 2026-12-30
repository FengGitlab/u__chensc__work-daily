# 	docker centos7下的安装配置

## 替换阿里yum源

### 1、打开centos的yum文件夹

输入命令

```shell
cd  /etc/yum.repos.d/
```

### 2、用wget下载repo文件

输入命令

```shell
wget  http://mirrors.aliyun.com/repo/Centos-7.repo
```

如果wget命令不生效，说明还没有安装wget工具，输入yum -y install wget 回车进行安装。

当前目录是/etc/yum.repos.d/，刚刚下载的Centos-7.repo也在这个目录上

### 3、备份系统原来的repo文件

```shell
mv  CentOS-Base.repo CentOS-Base.repo.bak
```

即是重命名 CentOs-Base.repo -> CentOs-Base.repo.bak

### 4、替换系统原理的repo文件

```shell
mv Centos-7.repo CentOS-Base.repo
```

即是重命名 Centos-7.repo -> CentOs-Base.repo

### 5、执行yum源更新命令

```shell
yum clean all

yum makecache

yum update
```

## yum安装docker

1、卸载旧版本(如果安装过旧版本的话)

```shell
$ sudo yum remove docker  docker-common docker-selinux docker-engine
```

2、安装需要的软件包， yum-util 提供yum-config-manager功能，另外两个是devicemapper驱动依赖的

```shell
$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

3、设置yum源

```shell
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

4、可以查看所有仓库中所有docker版本，并选择特定版本安装

```shell
$ yum list docker-ce --showduplicates | sort -r
```

5、安装docker

```shell
$ sudo yum install docker-ce  #由于repo中默认只开启stable仓库，故这里安装的是最新稳定版17.12.0
$ sudo yum install <FQPN>  # 例如：sudo yum install docker-ce-17.12.0.ce
```

或

```shell
yum install docker -y
```

**或使用以下指令直接安装最新版本**

```shell
 curl -fsSL https://get.docker.com/ | sh
```



6、启动并加入开机启动

```shell
$ sudo systemctl start docker
$ sudo systemctl enable docker
```

7、验证安装是否成功(有client和service两部分表示docker安装启动都成功了)

```shell
$ docker version
```

## docker配置

#### 配置远程访问

编辑docker.service文件

```shell
vim /usr/lib/systemd/system/docker.service
```

在**ExecStart**行编辑

![image-20210607131407203](docker安装配置.assets/image-20210607131407203.png)

修改为

```text
ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:2375 -H fd:// --containerd=/run/containerd/containerd.sock
```

表示允许所有ip地址访问，如需指定ip地址，新增多个即可

```text
-H tcp://x.x.x.x:2375 
```

重新加载配置

```shell
systemctl daemon-reload
```

重启docker

```shell
systemctl restart docker
```

#### 配置国内仓库

创建文件夹

```shell
sudo mkdir -p /etc/docker
```

编辑/etc/docker/daemon.json文件，并输入国内镜像源地址

```shell
sudo vim /etc/docker/daemon.json
```

Docker中国官方镜像加速

```json
{
  "registry-mirrors": ["https://registry.docker-cn.com"]
}
```

网易163镜像加速

```json
{
"registry-mirrors": ["http://hub-mirror.c.163.com"]
}
```

中科大镜像加速

```json
{
    "registry-mirrors": ["https://docker.mirrors.ustc.edu.cn"]     
}
```

修改完成后，重新加载配置+重启

```shell
systemctl daemon-reload
systemctl restart docker
```

完整配置

```json
{
 "registry-mirrors" : [
 "https://mirrors.cloud.tencent.com/docker-ce",
 	"https://15wuus9o.mirror.aliyuncs.com",
   "https://2a6bf1988cb6428c877f723ec7530dbc.mirror.swr.myhuaweicloud.com",
"https://docker.m.daocloud.io",
"https://hub-mirror.c.163.com",
"https://mirror.baidubce.com",
"https://docker.registry.cyou",
"https://docker-cf.registry.cyou",
"https://dockercf.jsdelivr.fyi",
"https://docker.jsdelivr.fyi",
"https://dockertest.jsdelivr.fyi",
"https://dockerproxy.com",
"https://docker.m.daocloud.io",
"https://docker.nju.edu.cn",
"https://docker.mirrors.sjtug.sjtu.edu.cn",
"https://docker.mirrors.ustc.edu.cn",
"https://mirror.iscas.ac.cn",
"https://docker.rainbond.cc"
 ],
 "debug" : false,
 "experimental" : true,
  "log-opts": {
        "max-size": "10m",
        "max-file": "3"
      }
}
```

docker安装软件

#### 安装mysql

```shell
docker run -itd --name mysql-test -p 3306:3306 -e MYSQL_ROOT_PASSWORD=REDACTED_CREDENTIAL mysql
```

参数说明：

- **-p 3306:3306** ：映射容器服务的 3306 端口到宿主机的 3306 端口，外部主机可以直接通过 **宿主机ip:3306** 访问到 MySQL 的服务。
- **MYSQL_ROOT_PASSWORD=REDACTED_CREDENTIAL MySQL 服务 root 用户的密码。

#### 安装nacos server

```shell
docker run --env MODE=standalone --env JVM_XMS=256m --env JVM_XMX=512m  --env NACOS_AUTH_ENABLE=true --name nacos -d -p 8848:8848 -p 9848:9848 -p 9849:9849  nacos/nacos-server:v2.4.0.1
```

nacos的默认端口是8848，默认账号密码是nacos/nacos

2.0版本需要开放9848、9849端口用于grpc通讯，详情查看：https://nacos.io/zh-cn/docs/2.0.0-compatibility.html

nacos的启动参数：

| name                          | description                     | option                                 |
| ----------------------------- | ------------------------------- | -------------------------------------- |
| MODE                          | cluster模式/standalone模式      | cluster/standalone default **cluster** |
| NACOS_SERVERS                 | nacos cluster地址               | eg. ip1,ip2,ip3                        |
| PREFER_HOST_MODE              | 是否支持hostname                | hostname/ip default **ip**             |
| NACOS_SERVER_PORT             | nacos服务器端口                 | default **8848**                       |
| NACOS_SERVER_IP               | 多网卡下的自定义nacos服务器IP   |                                        |
| SPRING_DATASOURCE_PLATFORM    | standalone 支持 mysql           | mysql / empty default empty            |
| MYSQL_MASTER_SERVICE_HOST     | mysql 主节点host                |                                        |
| MYSQL_MASTER_SERVICE_PORT     | mysql 主节点端口                | default : **3306**                     |
| MYSQL_MASTER_SERVICE_DB_NAME  | mysql 主节点数据库              |                                        |
| MYSQL_MASTER_SERVICE_USER     | 数据库用户名                    |                                        |
| MYSQL_MASTER_SERVICE_PASSWORD | 数据库密码                      |                                        |
| MYSQL_MASTER_SERVICE_PASSWORD | 数据库密码                      |                                        |
| MYSQL_SLAVE_SERVICE_HOST      | mysql从节点host                 |                                        |
| MYSQL_SLAVE_SERVICE_PORT      | mysql从节点端口                 | default :3306                          |
| MYSQL_DATABASE_NUM            | 数据库数量                      | default :2                             |
| JVM_XMS                       | -Xms                            | default :2g                            |
| JVM_XMX                       | -Xmx                            | default :2g                            |
| JVM_XMN                       | -Xmn                            | default :1g                            |
| JVM_MMS                       | -XX:MaxMetaspaceSize            | default :320m                          |
| JVM_MS                        | -XX:MetaspaceSize               | default :128m                          |
| NACOS_DEBUG                   | 开启远程调试                    | y/n default :n                         |
| TOMCAT_ACCESSLOG_ENABLED      | server.tomcat.accesslog.enabled | default :false                         |
| NACOS_AUTH_ENABLE             | 是否开启鉴权                    | 默认false                              |

#### 安装sentinel

##### 1.拉取镜像

```shell
docker pull bladex/sentinel-dashboard:1.7.0
```

##### 2.创建容器

```shell
docker run --name sentinel -d  -p 8858:8858  bladex/sentinel-dashboard:1.7.0
```

#### 安装postgis

```shell
docker run --name obdreq-postgis -e POSTGRES_PASSWORD=REDACTED_CREDENTIAL -d   -p 5432:5432 -v /root/pgdata:/var/lib/postgresql/data postgis/postgis:13-3.3-alpine
```

#### 安装rocketmq

参考https://juejin.cn/post/6885148456814379021

#### 安装redis

##### 取最新版的 Redis 镜像

这里我们拉取官方的最新版本的镜像：

```shell
$ docker pull redis:latest 
```

##### 运行容器

安装完成后，我们可以使用以下命令来运行 redis 容器：

```shell
$ docker run -itd --name redis-test -p 6379:6379 redis --requirepass "123456"
```

参数说明：

- **-p 6379:6379**：映射容器服务的 6379 端口到宿主机的 6379 端口。外部可以直接通过宿主机ip:6379 访问到 Redis 的服务。
- 参考https://blog.csdn.net/qq_17623363/article/details/106418353

#### 安装minio

```shell
docker run -p 9000:9000 -p 9001:9001 --net=host --name minio -d --restart=always -e "MINIO_ACCESS_KEY=REDACTED_CREDENTIAL" -e "MINIO_SECRET_KEY=minio123" -v /minio/data:/data -v /minio/config:/root/.minio minio/minio server /data --console-address ":9000" -address ":9001"
```

参数说明

- `-net=host`表示使用主机网络，既使用主机的ip
- `-v /minio/data:data` 表示挂载本机的`/minio/data`目录为容器的`data`目录

## 常见问题

### [-bash: docker-compose: command not found解决办法](https://www.wangfuchao.com/670/)

#### 安装Docker-Compose

```shell
# curl -L https://github.com/docker/compose/releases/download/v2.15.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose 
 
# chmod +x /usr/local/bin/docker-compose
```

运行以上命令后,检查是否安装成功,输入`docker-compose -version`,没报错即可