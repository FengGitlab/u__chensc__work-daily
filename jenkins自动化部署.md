# Jenkins自动化部署

**创建时间**： 2021年1月25日  **更新时间**： 2021年1月25日
**作者**： 陈盛聪

---------------------------------------------------------------------

### 文档说明

 Jenkins是一个开源的、提供友好操作界面的持续集成(CI)工具，起源于Hudson（Hudson是商用的），主要用于持续、自动的构建/测试软件项目、监控外部任务的运行（这个比较抽象，暂且写上，不做解释）。Jenkins用Java语言编写，可在Tomcat等流行的servlet容器中运行，也可独立运行。通常与版本管理工具(SCM)、构建工具结合使用。常用的版本控制工具有SVN、GIT，构建工具有Maven、Ant、Gradle。

本文档将通过使用**Publish Over SSH**插件部署一个java项目的例子，介绍Jenkins的利用Publish Over SSH插件完成自动化部署的流程。

## 部署前环境准备

1. 在https://www.jenkins.io/ 上下载最新版本的对应系统的安装包

2. **在服务器上准备好对应的运行环境：jdk**

3. 需要准备对应的构建工具，maven工程安装好Apache Maven，vue工程安装好node.js

4. 准备好对应的代码版本工具，svn、git等
   
   本次教程的各版本如下：
   
   | 名称           | 版本                    | 备注  |
   | ------------ | --------------------- | --- |
   | Jenkins      | 2.276                 |     |
   | Apache Maven | apache-maven-3.6.3    |     |
   | JDK          | HotSpot 1.8.0_261-b12 |     |

## Publish Over SSH 插件安装配置

### Publish Over SSH安装

Publish Over SSH插件是jenkins里面必不可少的插件之一，主要的功能有两个

1. 把jenkins服务器上的文件，如传输到远程tomcat服务器的指定目录。
2. 远程执行shell命令和脚本。

安装步骤：
系统管理->管理插件->可选插件->搜索“Publish Over SSH”->安装

![image-20210125153821708](jenkins自动化部署.assets/image-20210125153821708.png)

### Publish Over SSH配置

插件安装完成后，在系统管理->系统设置->Publish Over SSH 设置中添加相关部署服务器的信息，本次是通过配置服务器的ssh密码来进行连接，也可以通过ssh key方式配置免密方式。

![image-20210125154211435](jenkins自动化部署.assets/image-20210125154211435.png)

![image-20210125154733242](jenkins自动化部署.assets/image-20210125154733242.png)

![image-20210125155007331](jenkins自动化部署.assets/image-20210125155007331.png)

Passphrase：如果私钥设置了密码就是私钥的密码，私钥没设置密码可以不填

Path to key：私钥的位置

Key：私钥的内容。如果此处填入了值，则以此处的值为准，会忽略掉Path to key的配置

SSH Servers：服务器的配置

　　Name：名称（自定义）

　　Hostname：服务器地址

　　Username：用户名

　　Remote Directory：默认远程服务器的地址 ，此处不填写时，将默认为ssh帐号的工作区，如root用户，将使用到`/root`路径，建议填写为`/`或者需要上传的根路径，不要留空

注意：在配置上述内容时，要首先在jenkins服务器上生成私钥，然后将公钥推送到服务器上。 

设置完成后，点击右下角的”TEST Configuration“按钮，显示`success`表示配置成功

## 项目自动化部署配置

### 部署步骤选择

可在**Post Steps** 或者**构建后操作**这两个构建步骤进行自动化部署配置，但建议在**Post Steps** 中进行，因为可以在选择构建成功才执行部署，防止因为代码问题部署到一个构建失败的版本导致线上服务出错。

![Post Steps](jenkins自动化部署.assets/image-20210125160215021.png)

![构建后操作](jenkins自动化部署.assets/image-20210125160245407.png)

### 自动化部署设置

![image-20210125164008421](jenkins自动化部署.assets/image-20210125164008421.png)

- Source files `**/scheduler_master.jar` 表示gss这个job的工作目录下的`scheduler_master.jar`文件，`**/*`表示所有文件目录和文件
- Remove prefix 该操作是针对上面的source files目录，会移除匹配的目录。如，上述文件在`gss/master/target/scheduler_master.jar`，如不配置，将在配置的路径下生成路径为`/mnt/ground_system/scheduler/test/master/target/scheduler_master.jar`。
- Remote directory 该操作是基于设定的服务器目录进行。这里我的服务器配置是的`/`,上传路径`/mnt/ground_system/scheduler/test`,那么上传到服务器的地址为`/mnt/ground_system/scheduler/test/scheduler_master.jar`。
- 总结上述例子：在Jenkins服务器中，需要部署的文件路径为`JENKINS_HOME/gss/master/target/scheduler_master.jar`,需要上传到部署服务器路径为`/mnt/ground_system/scheduler/test/scheduler_master.jar`,在配置gss_test服务器时，配置的上传根路径为`/`，因此，需要配置Remote directory为`master/target`。
- Exec command 远程服务器执行的命令。可填写多个命令，注意，操作服务器的文件需要使用绝对路径。
- **高级**：
- Exclude files：排除的文件（在你传输目录的时候很有用，使用通配符，例如：**/\*.log,**/*.tmp,.Git/）
- Pattern separator：分隔符（配置Transfer Set Source files的分隔符。如果你这儿更改了，上面的内容也需要更改）
- No default excludes：禁止默认的排除规则（具体的自己看帮助）
- Make empty dirs：此选项会更改插件的默认行为。默认行为是匹配该文件是否存在，如果存在则创建目录存放。选中此选项会直接创建一个目录存放文件，即使是空目录。（个人理解）
- Remote directory is a date format:远程目录建立带日期的文件夹（需要在Remote directory中配置日期格式）
- Flatten files：只上传文件，不创建目录（除了远程目录）
- Exec timeout (ms)：运行脚步的超时时间（毫秒）
- Exec in pty：模拟一个终端执行脚步
- Add Transfer Set：增加一个配置
- Add Server：增加一个部署服务器以及相关部署路径

执行立即构建，当输出如下时，表示部署成功![image-20210125171742747](jenkins自动化部署.assets/image-20210125171742747.png)

## 常见问题

1. Jenkins使用Publish Over SSH插件不能将包发送到目标的问题
   
   请查看SSH Server的Remote Directory和项目配置的Source files、Remove prefix和Remote directory 配置，实际上传路径应为服务器配置根路径+项目配置路径+（是否去除文件前置路径）+文件名

2. 服务器链接错误
   
   请检查：目标服务器是否开启ssh、配置的服务ip、端口、用户名、密码是否正确，在配置完成后，必须点击右下角的"Test Configuration"，显示success才表示配置成功

3. 不能上传文件夹？
   
   上传文件夹需要在后面添加`/`，如`gss/master/target/a`文件夹，需要填写为`/target/a/`

4. 脚本执行不成功？
   
   执行脚本必须使用部署服务器上的绝对路径

## 阅读拓展

1. [Jenkins 持续集成综合实战](https://kefeng.wang/2017/01/06/jenkins/)

2. [Jenkins插件国内镜像](https://www.cnblogs.com/cfsxgogogo/p/12613211.html)

3. [Publish Over SSH插件使用详解及常见问题解析](https://blog.csdn.net/kouryoushine/article/details/92676719)
