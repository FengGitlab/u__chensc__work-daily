# 宝塔面板nginx 增加nginx-http-flv 模块

1、备份旧版本nginx的配置文件，文件路径为`/www/server/nginx/conf`,此处也保存着nginx主配置文件

![image-20230717091116473](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20230717091116473.png)

2、去[nginx-http-flv](https://github.com/winshining/nginx-http-flv-module) 下载最新release源码

3、将下载的源码包解压放入`/www/server/panel/nginx-http-flv-module-1.2.11`中

![image-20230717091512970](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20230717091512970.png)

4、编写nginx安装前置脚本，文件名为`nginx_prepare.sh`,文件路径`/www/server/panel/install/nginx_prepare.sh`，脚本内容如下：

```sh
#!/bin/bash

#安装依赖库
yum install libmaxminddb-devel -y

#下载第三方扩展源码
mkdir /www/server/nginx/src/nginx-http-flv-module
cp -fr /www/server/panel/nginx-http-flv-module-1.2.11/* /www/server/nginx/src/nginx-http-flv-module/

echo "--with-http_xslt_module  --add-module=/www/server/nginx/src/nginx-http-flv-module" > /www/server/panel/install/nginx_configure.pl

```

5、通过宝塔面板选择切换为最新版本或者相进版本即可![image-20230717091847162](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20230717091847162.png)

也可以使用宝塔nginx脚本安装指定版本

```shell
sh /www/server/panel/install/nginx.sh install 1.22
```

6、恢复之前备份的nginx主要配置

## 注意

1、重新安装会删除nginx的安装目录`/www/server/nginx`下的所有内容，故要备份主要的配置文件，防止遗失。如`conf`、`html`、`logs`等你认为需要备份的内容



## 参考

[http-flv直播、宝塔nginx添加nginx-http-flv-module第三方模块教程、搭建流媒体服务器](https://blog.csdn.net/tanwenkai198809004/article/details/116172142)