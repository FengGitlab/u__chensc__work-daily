# Windows使用ffmpeg推流

## 本地推流主机安装配置FFMPEG

### 下载ffmpeg

下载地址：https://www.gyan.dev/ffmpeg/builds/

选择full构建，full为完整包，包含开发相关的所有功能。essential为简化版，只包含基础功能。

![image-20230707170118217](E:\csc\work-daily\windows使用ffmpeg推流.assets\image-20230707170118217.png)

### 配置环境变量

windows下，将下载好的安装包解压，将bin目录配置在系统变量中，使用查看版本。

```shell
ffmpeg -version
```

![image-20230707170316286](E:\csc\work-daily\windows使用ffmpeg推流.assets\image-20230707170316286.png)![image-20230707170351590](E:\csc\work-daily\windows使用ffmpeg推流.assets\image-20230707170351590.png)

## 启动推流

启动命令,使用windows的`powershell`

```bash
ffmpeg -fflags +genpts -rtsp_transport tcp -i "rtsp://192.168.5.31:554/H264" -vcodec copy -f flv -an "rtmp://127.0.0.1:1935/liveapp/test?token=SvDpNM9c"
```

![image-20230717095835163](E:\csc\work-daily\windows使用ffmpeg推流.assets\image-20230717095835163.png)

脚本各项参数解析

| 参数                                              | 参数解析                               | 备注 |
| ------------------------------------------------- | -------------------------------------- | ---- |
| rtsp://192.168.5.31:554/H264                      | 摄像头的rtsp流地址                     |      |
| rtmp://127.0.0.1:1935/liveapp/test?token=SvDpNM9c | 推流到公网服务器地址，仅修改ip地址即可 |      |
|                                                   |                                        |      |

注意：

如果断流了自动停止了，重新执行一次脚本即可