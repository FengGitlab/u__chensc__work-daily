# 摄像头RTSP流公网转发方案

## 需求

现有一个摄像头，自带RTSP流，需要将该流转发至公网，共享给其他互联网用户查看

## 技术实现

初步使用FFMPEG将该流转发，通过带公网地址的服务器Nginx+RTMP服务，共享给互联网用户

![image-20230707165829429](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707165829429.png)

## 实现流程

### 本地推流主机安装配置FFMPEG

#### 下载ffmpeg

下载地址：https://www.gyan.dev/ffmpeg/builds/

选择full构建，full为完整包，包含开发相关的所有功能。essential为简化版，只包含基础功能。

![image-20230707170118217](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707170118217.png)

#### 配置环境变量

windows下，将下载好的安装包解压，将bin目录配置在系统变量中，使用查看版本。

```shell
ffmpeg -version
```

![image-20230707170316286](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707170316286.png)![image-20230707170351590](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707170351590.png)

### 中转服务器配置Nginx+flv模块

#### 安装nginx+flv模块

这个插件需要编译，[教程： Windows下nginx-http-flv-module编译_KayChanGeek的博客-CSDN博客_nginx-http-flv-module 编译](https://blog.csdn.net/KayChanGEEK/article/details/105095844)

[nginx-flv: 自带nginx-http-flv-module模块的nginx](https://gitee.com/isyuesen/nginx-flv-file)

#### 配置conf

```nginx
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;
#pid        logs/nginx.pid;
events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;
    #access_log  logs/access.log  main;
    sendfile        on;
    #tcp_nopush     on;
    #keepalive_timeout  0;
    keepalive_timeout  65;

    server {
        listen       18080;
        
        location /live {
            flv_live on; #打开HTTP播放FLV直播流功能
            chunked_transfer_encoding on;
			add_header 'Access-Control-Allow-Credentials' 'true'; #add additional HTTP header
			add_header 'Access-Control-Allow-Origin' '*'; #add additional HTTP header
			add_header Access-Control-Allow-Headers X-Requested-With;
			add_header Access-Control-Allow-Methods GET,POST,OPTIONS;
			add_header 'Cache-Control' 'no-cache';
        }
       
        location /stat {
            rtmp_stat all;
            rtmp_stat_stylesheet stat.xsl;
        }

        location /stat.xsl {
            root html/nginx-http-flv-module/;
        }

        location /control {
            rtmp_control all;
        }

        location /rtmp-publisher {
            root html/nginx-http-flv-module/test;
        }
        
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root html/nginx-http-flv-module/test/www;
            index  index.html index.htm;
        }
		
		 location  ~ .*\.(gif|jpg|jpeg|png|js|css)$ {
		 root html/nginx-http-flv-module/test/www/;
		 }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

    }

}
#添加RTMP服务
rtmp {  
    server {  
        listen 1935;  #rtmp端口
        chunk_size 4000;  
        application liveapp { 
            live on;
			on_publish http://localhost:7774/g1/auth; #直播地址中的token校验回调链接
			on_publish_done http://localhost:7774/g1/auth;
        }  
    }  
}
```

#### 启动

windows下，使用shell

```shell
/nginx安装路径/nginx.exe
```

关闭，需要进入任务管理器，进行关闭

![image-20230707171010964](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707171010964.png)

### 第三方token认证接口

样例

```java
    //客户端推流转发到服务端验证密码
    private final String SUPER_RTSP_AUTH_TOKEN = "SvDpNM9c";
    @PostMapping("/auth")
    public void getVideo(String token, HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse) throws Exception {
        if (StringUtils.isNotBlank(token)){
            if (SUPER_RTSP_AUTH_TOKEN.equals(token)){
                httpServletResponse.setStatus(200);
                return;
            }
            
            try {
               	//处理token认证
                httpServletResponse.setStatus(200);
            }catch (Exception e){
                // 拒绝服务
                httpServletResponse.setStatus(500);
            }
            
        }else {
            // 拒绝服务
            httpServletResponse.setStatus(500);
        }
    }
```



### 推流

使用以下命令，将摄像rtsp流转发到中转服务器

```shell
ffmpeg  -i "rtsp://192.168.5.31:554/H264"  -vcodec copy -acodec copy -f flv "rtmp://127.0.0.1:1935/liveapp/test?token=SvDpNM9c"
```

![image-20230707171148787](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707171148787.png)

注意：token参数应该配置正确，如不需要进行第三方接口认证，把nginx配置的

```ng
on_publish http://localhost:7774/g1/auth; #直播地址中的token校验回调链接
			on_publish_done http://localhost:7774/g1/auth;
```

注释掉，否则会显示推流错误。

![image-20230707171400024](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707171400024.png)

### 访问

#### 使用vlc访问

打开vlc，选择媒体-->流-->网络-->输入地址-->播放

```txt
http://127.0.0.1:18080/live?port=1935&app=liveapp&stream=test&token=SvDpNM9c
```

![image-20230707171615881](E:\csc\work-daily\摄像头RTSP流公网转发方案.assets\image-20230707171615881.png)

参数说明：

- 18080 nginx 开放的flv控制端口
- live nginx指定的路径
- port 为rtmp服务的端口
- app rtmp指定点“application” 名称
- stream 为推流时指定的路径名
- token rtmp指定的第三方接口需要传的token值

#### 代码访问

使用flv.js访问，代码如下

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport"
        content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>播放http-flv</title>
</head>
<body>
<video id="videoElement"></video>
<script src="https://cdn.bootcdn.net/ajax/libs/flv.js/1.6.2/flv.min.js"></script>
<script>
  if (flvjs.isSupported()) {
      const videoElement = document.getElementById('videoElement');
      const flvPlayer = flvjs.createPlayer({
        type: 'flv',
        url: 'http://127.0.0.1:18080/live?port=1935&app=liveapp&stream=test&token=SvDpNM9c'
      });
      flvPlayer.attachMediaElement(videoElement);
      flvPlayer.load();
      flvPlayer.play();
	}
</script>
</body>
</html>

```

## 参考

[Java 监控直播流rtsp协议转rtmp、hls、httpflv协议返回浏览器](https://blog.csdn.net/Candyz7/article/details/126741970)

[ffmpeg实现rtsp转rtmp_http-flv](https://blog.51cto.com/u_16097317/6244862)

[FFmpeg 转封装 rtsp 到 rtmp（无需转码，低资源消耗）](https://my.oschina.net/syscde/blog/3186481)
