# 问题：

在公司电脑的windows7下，安装的gitbash打开bash窗口非常缓慢，基本几分钟到几十分钟才响应，但在idea上使用没有问题。

![image-20211231160245697](记一次Window下git非常缓慢的问题.assets/image-20211231160245697.png)

一直卡在这个界面，过几十分钟才有输入，执行一次ls也很久，但安装2.34.1安装在其他电脑上完成没有这个问题。

# 解决过程

1. 尝试使用管理员权限使用，没解决
2. 尝试关闭360，没解决
3. 参照此教程，取消证书验证相关的，无效![image-20211231160603227](记一次Window下git非常缓慢的问题.assets/image-20211231160603227.png)
4. 禁用网络连接，有效，但不是解决方案
5. 加入HOME 环境变量参数，无效

# 最终解决方案

根据https://stackoverflow.com/questions/42888024/git-bash-mintty-is-extremely-slow-on-windows-10-os 此项，看到此回答

>Is your PATH full of junk? Simple commands were taking 20 seconds or more for me sometimes until I removed unnecessary things from my PATH.

> Windows: echo %PATH%

> Search "edit environment variables" to change.

> Other: echo $PATH

排查自己的环境变量配置

```bash
C:\Program Files (x86)\NetSarang\Xftp 6\;D:\xshell6\Xshell 6\;D:\devEnv\Python27\ArcGIS10.6\Scripts;D:\devEnv\Python27\ArcGIS10.6\;C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;D:\devEnv\JDK_1.8\bin;D:\devEnv\erl10.4\bin;D:\devEnv\rabbitmq_server-3.7.15\sbin;D:\devEnv\apache-maven-3.3.9\bin;D:\devEnv\flutter\bin;https://storage.flutter-io.cn;https://pub.flutter-io.cn;D:\devEnv\Android_SDK\platform-tools;D:\devEnv\Android_SDK\tools;C:\Program Files\TortoiseSVN\bin;D:\devEnv\nvm;D:\devEnv\nodejs;C:\ProgramData\ComposerSetup\bin;C:\Program Files\MySQL\MySQL Shell 8.0\bin\;D:\devTools\Microsoft VS Code\bin;D:\devEnv\nvm;D:\devEnv\nodejs;C:\Users\Administrator\AppData\Roaming;C:\Users\Administrator\Desktop\chromedriver_win32;%SCALA_HOME%\bin;%SCALA_HOME%\jre\bin;%HADOOP_HOME%\bin;%SPARK_HOME%\bin;D:\devEnv\Redis\;%SONAR_SCANER_HOME%\bin;%PYTHON_HOME%;%PYTHON_HOME%\Scripts;%OPENVCV_HOME%\x64\vc15\bin;%OPENVCV_HOME%\x64\vc15\lib;C:\Program Files\TortoiseGit\bin;C:\Program Files\dotnet\;C:\Program Files\Pandoc\;%DOCKER_TOOLBOX_INSTALL_PATH%;C:\Program Files\Git\cmd;C:\Program Files\Git\mingw64\bin;C:\Program Files\Git\usr\bin;C:\Program Files\Git\bin;C:\Program Files\Git
```

发现在里面不知怎么多了`https://storage.flutter-io.cn;https://pub.flutter-io.cn;`这个不知啥的网络链接，删掉，保存，问题解决。

# 感悟

环境变量别瞎配置，尤其在Windows7下，很难分辨清楚，建议先复制到文本编辑器，编辑好再更新。尤其有一些没有`;`之类的问题很难排查