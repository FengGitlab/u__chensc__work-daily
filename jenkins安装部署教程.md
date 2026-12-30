# Jenkins安装部署教程

**创建时间**： 2021年1月22日  更新时间： 2021年1月22日
**作者**： 陈盛聪

---------------------------------------------------------------------

## 文档说明

 Jenkins是一个开源的、提供友好操作界面的持续集成(CI)工具，起源于Hudson（Hudson是商用的），主要用于持续、自动的构建/测试软件项目、监控外部任务的运行（这个比较抽象，暂且写上，不做解释）。Jenkins用Java语言编写，可在Tomcat等流行的servlet容器中运行，也可独立运行。通常与版本管理工具(SCM)、构建工具结合使用。常用的版本控制工具有SVN、GIT，构建工具有Maven、Ant、Gradle。

本文档主要讲述Jenkins的安装部署流程，通过通过一个CI/CD流程来简述Jenkins的使用方法

## 部署前环境准备

1. 在https://www.jenkins.io/ 上下载最新版本的对应系统的安装包

2. **在服务器上准备好对应的运行环境：jdk**

3. 需要准备对应的构建工具，maven工程安装好Apache Maven，vue工程安装好node.js

4. 准备好对应的代码版本工具，svn、git等

   本次教程的各版本如下：

   | 名称         | 版本                 | 备注                                                         |
   | ------------ | -------------------- | ------------------------------------------------------------ |
   | jenkins      | 2.263.2 LTS          | 2.164 (2019-02) and newer: Java 8 or Java 11需要使用额外的OpenJDK JVM |
   | Apache Maven | apache-maven-3.3.9   |                                                              |
   | jdk          | HotSpot 64 1.8.0_181 |                                                              |
   | node         | 14.0                 |                                                              |
   | svn_client   |                      |                                                              |

## 在Windows下安装Jenkins

1. 官网上下载版本为Windows的msi安装包
2. 选定安装路径![image-20210122095146145](jenkins安装部署教程.assets/image-20210122095146145.png)
3. 设置对应的用户，本次安装使用Windows服务的方式，正式情况下请使用第二个选项为jenkins创建指定的用户![image-20210122095315634](jenkins安装部署教程.assets/image-20210122095315634.png)
4. 指定运行端口，本次使用18080端口，然后点击“Test”按钮保证该端口未被使用![image-20210122095424288](jenkins安装部署教程.assets/image-20210122095424288.png)
5. 指定jdk运行环境![image-20210122095448577](jenkins安装部署教程.assets/image-20210122095448577.png)
6. 其他选项，按需安装![image-20210122095526596](jenkins安装部署教程.assets/image-20210122095526596.png)
7. 下一步确认直到完成安装![image-20210122095609762](jenkins安装部署教程.assets/image-20210122095609762.png)
8. 完成后在浏览器使用ip+端口方式访问Jenkins控制台，初次安装使用需要进行一系列初始化工作![image-20210122095816995](jenkins安装部署教程.assets/image-20210122095816995.png)

## 在Centos7安装Jenkins

### yum安装方式

#### 官方yum（不推荐，下载缓慢）

1. 安装Jenkins yum源

   ```shell
   sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
     sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
   ```
   
2. 执行安装

   ```shell
    yum install jenkins
   ```

   注意：本机安装的jdk为Oracle时，需要额外安装一个OpenJDK JVM

#### rpm方式安装(推荐)

1.    进入阿里云镜像站，选择对应的版本的rpm安装包，https://mirrors.aliyun.com/jenkins/redhat-stable/

2. 使用安装命令进行安装

   ```shell
   rpm -ivh jenkins-2.263.2-1.1.noarch.rpm
   ```

   

### war安装方式

1. 方法1：官网下载Jenkins war包，放入对应的运行环境中（Tomcat、Jetty 即可）
2. 方法2：使用`java -jar jenkins.war --httpPort=18080`运行即可，此时端口为18080
3. 注意在一些服务配置中，可能需要使用www用户启动，需要在`/home/www`赋予该运行角色的权限。Jenkins会在该目录下创建`.jenkins`文件夹用做工作目录。修改请在系统环境变量中设置`JENKINS_HOME`变量

## Jenkins运行配置

1. 首次运行，需要在对应的提示目录下拷贝使用初始化系统管理 密钥，如在`C:\Windows\system32\config\systemprofile\AppData\Local\Jenkins\.jenkins\secrets\initialAdminPassword`![image-20210122100710177](jenkins安装部署教程.assets/image-20210122100710177.png)
2. 安装Jenkins插件，可以使用自定义或者推荐安装方式，如未联网，请点击右上角x跳过，以后使用离线安装插件方式安装![image-20210122100936421](jenkins安装部署教程.assets/image-20210122100936421.png)
3. Organization and Administration选项，建议默认![image-20210122101251352](jenkins安装部署教程.assets/image-20210122101251352.png)
4. Build Features，建议默认，按需勾选![image-20210122101625729](jenkins安装部署教程.assets/image-20210122101625729.png)
5. Build Tools，构建工具，按照工程类型来勾选![image-20210122101753078](jenkins安装部署教程.assets/image-20210122101753078.png)
6. Build Analysis and Reporting构建结果分析和报告，按需勾选![image-20210122101945068](jenkins安装部署教程.assets/image-20210122101945068.png)
7. Pipelines and Continuous Delivery，持续化集成构建工具，按需勾选![image-20210122102037125](jenkins安装部署教程.assets/image-20210122102037125.png)
8. Source Code Management源码管理工具，按需勾选![image-20210122102135429](jenkins安装部署教程.assets/image-20210122102135429.png)
9. 其他：Distributed Builds、User Management and Security、Notifications and Publishing、Languages，按需勾选即可![image-20210122102350147](jenkins安装部署教程.assets/image-20210122102350147.png)
10. 配置完成后，等待插件下载安装完成即可使用![image-20210122102424763](jenkins安装部署教程.assets/image-20210122102424763.png)

## 一些重要的Jenkins配置

1. 用户管理：![image-20210122135404826](jenkins安装部署教程.assets/image-20210122135404826.png)

2. 设置国内插件源：https://updates.jenkins-zh.cn/update-center.json

   ![image-20210122135507795](jenkins安装部署教程.assets/image-20210122135507795.png)

![image-20210122135548800](jenkins安装部署教程.assets/image-20210122135548800.png)

## Maven+java+Svn工程配置样例

### 配置前准备

#### Apache Maven配置

在配置-全局工具配置用，设置Apache maven的安装路径![image-20210122153017188](jenkins安装部署教程.assets/image-20210122153017188.png)

   ![image-20210122153240541](jenkins安装部署教程.assets/image-20210122153240541.png)

#### Svn插件安装

进入设置-插件管理，选择`可选插件`，输入`Subversion`,左下角点击安装，安装完成后重启Jenkins

![img](jenkins安装部署教程.assets/9d93e380c7b87a017821e37097d65c5f.png)

#### Svn密钥配置

1. ​	在设置-凭据管理中，添加svn的帐号密码![image-20210122153721839](jenkins安装部署教程.assets/image-20210122153721839.png)

### 工程配置

1. 首页-新建项目![image-20210122153906221](jenkins安装部署教程.assets/image-20210122153906221.png)

2. 配置项目信息，选择为maven项目![image-20210122154147715](jenkins安装部署教程.assets/image-20210122154147715.png)

3. 填写项目构建信息、保存版本数等基本项目信息![image-20210122154613121](jenkins安装部署教程.assets/image-20210122154613121.png)

4. 设置源码信息，配置svn项目信息![image-20210122154951350](jenkins安装部署教程.assets/image-20210122154951350.png)

5. 配置触发器，默认不需要特殊配置构建触发器，顾名思义，就是构建任务的触发器。

   ![img](https:////upload-images.jianshu.io/upload_images/6464255-f1c8d9414165328f.png?imageMogr2/auto-orient/strip|imageView2/2/w/972/format/webp)

   **触发远程构建(例如，使用脚本):** 该选项会提供一个接口，可以用来在代码层面触发构建。这里不做介绍，后期可能会用到。

   **Build after other projects are built：** 该选项意思是"在其他projects构建后构建"。这里不作介绍，后期可能会用到该选项。

   **Build periodically：** 周期性的构建。很好理解，就是每隔一段时间进行构建。日程表类似    linux crontab书写格式。如下图的设置，表示每隔30分钟进行一次构建。

   ![img](https:////upload-images.jianshu.io/upload_images/6464255-e7b1a18569d25dd9.png?imageMogr2/auto-orient/strip|imageView2/2/w/931/format/webp)

   **Build when a change is pushed to GitLab：**当有更改push到gitlab代码仓库，即触发构建。后面会有一个触发构建的地址，一般被称为webhooks。需要将这个地址配置到gitlab中，webhooks如何配置后面介绍。这个是常用的构建触发器。

   **Poll SCM：**该选项是配合上面这个选项使用的。当代码仓库发生改动，jenkins并不知道。需要配置这个选项，周期性的去检查代码仓库是否发生改动。

   

   ![img](https:////upload-images.jianshu.io/upload_images/6464255-10b8f531e0fb09fa.png?imageMogr2/auto-orient/strip|imageView2/2/w/959/format/webp)

   

   ![image-20210122155402697](jenkins安装部署教程.assets/image-20210122155402697.png)

6. 其他配置 构建后操作，就是对project构建完成后的一些后续操作，比如生成相应的代码测试报告。

   

   ![img](https:////upload-images.jianshu.io/upload_images/6464255-c3797c5affc64e41.png?imageMogr2/auto-orient/strip|imageView2/2/w/1059/format/webp)

   ![img](https:////upload-images.jianshu.io/upload_images/6464255-03fdd8935afecc88.png?imageMogr2/auto-orient/strip|imageView2/2/w/1009/format/webp)
   
**邮件通知**
   
**Publish Clover PHP Coverage Report：**发布代码覆盖率xml格式的文件报告。路径会在"build.xml"文件中定义
   
**Publish HTML reports**：发布代码覆盖率的HTML报告，需要插件
   
**Report Crap:** 发布crap报告，需要对应插件
   
**E-mail Notification:** 邮件通知，构建完成后发邮件到指定的邮箱。
   
![image-20210122155718899](jenkins安装部署教程.assets/image-20210122155718899.png)


### 构建执行

##### 执行构建

构建状态：

**Successful蓝色**：构建完成，并且被认为是稳定的。

**Unstable黄色**：构建完成，但被认为是不稳定的。

**Failed红色**：构建失败。

**Disable灰色**：构建已禁用

![image-20210122160049734](jenkins安装部署教程.assets/image-20210122160049734.png)

##### 构建信息

![image-20210122160219369](jenkins安装部署教程.assets/image-20210122160219369.png)

![image-20210122160401022](jenkins安装部署教程.assets/image-20210122160401022.png)

![image-20210122160432756](jenkins安装部署教程.assets/image-20210122160432756.png)

## vue+Svn工程配置样例

### 配置前准备

##### node.js插件安装

设置-插件管理中，搜索`NodeJS`，进行安装，然后重启

##### nodejs环境配置

进入设置-全局工具设置，设置nodejs![image-20210122170012691](jenkins安装部署教程.assets/image-20210122170012691.png)

### 工程配置

1. 新建一个项目，输入项目名称，选择为自由风格![image-20210122170751530](jenkins安装部署教程.assets/image-20210122170751530.png)

2. 添加项目描述信息以及构建版本管理![image-20210122170935895](jenkins安装部署教程.assets/image-20210122170935895.png)

3. 设置源码svn信息![image-20210122171059421](jenkins安装部署教程.assets/image-20210122171059421.png)

4. 添加node构建环境![image-20210122171227811](jenkins安装部署教程.assets/image-20210122171227811.png)

5. 保存

### 参考https://www.cnblogs.com/jakaBlog/p/11284457.html