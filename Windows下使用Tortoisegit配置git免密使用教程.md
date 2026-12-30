# Windows下使用Tortoisegit配置git免密教程

**创建时间**： 2021年4月28日  **更新时间**： 2021年4月28日
**作者**： 陈盛聪

----------------

## 文档说明

​	本文档将介绍在Windows下，使用TortoiseGit软件生成访问GitLab需要使用的SSH密钥操作教程，并通过一个例子说明如何使用GitLab的免密使用。

## 软件需求

- 线上GitLab地址：http://192.168.5.186:8099/

- 本教程的系统环境为Window7 64位企业版，本地安装Git与TortoiseGit，软件版本为：

  | 名称        | 版本           | 备注                     |
  | ----------- | -------------- | ------------------------ |
  | Git         | 2.31.1-64-bit  | https://git-scm.com/     |
  | Tortoisegit | 2.12.0.0-64bit | https://tortoisegit.org/ |

  软件使用默认安装配置，自定义安装请自行搜索教程，本文不做讨论。软件安装包可在`\\192.168.1.24\\weixindashuju_gongxiang\\平台系统开发部\\软件包\\Git`中下载，也可上官网下载最新安装包

## Tortoisegit生成SSH密钥

### 使用PutyyGen生产SSH密钥

1. 打开TortoiseGit软件自带的工具PuttyGen<img src="Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428133330957.png" alt="image-20210428133330957" style="zoom: 67%;" />

2. 选择加密方式为RSA并击软件的“Generate”按钮，等待自动生成一个密钥。此处可在“Key passphrase”中输入自定义的加密密钥，可留空，设置密钥后需要再次点击“Generate”按钮

   ![image-20210428133939591](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428133939591.png)

3. 保存RSA公钥。操作完成后，即可生成一个RSA密钥，密钥为上面多行文本框的内容，点击“Save public key”，将文件保存在当前用户的%home%\`.ssh`文件夹中，并命名带有`.pub`后续名的文件，**文件名必须命名为`id_rsa.pub`**，将RSA公钥进行保存。![image-20210430145950670](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210430145950670.png)

4. 保存TortoiseGit使用的RSA私钥。点击“Save private key”，选择保存位置后输入文件名，即可保存后续名为`ppk`的私钥文件。本教程将该文件保存到`C:\Users\Administrator\.ssh`，可保存在任意位置。![image-20210428141925472](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428141925472.png)

5. 导出Git使用的OpenSSH Key 文件。点击菜单栏上的“Conversions”-》“Export OpenSSH Key”，选择与RSA公钥保存位置相同的位置，即`.ssh`文件夹。保存文件名与RSA公钥文件名字相同的文件，但**无后续名！**。如上述保存的是`id_rsa.pub`，该文件为**`id_rsa`!**

   ![image-20210428142019691](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428142019691.png)![image-20210430150135006](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210430150135006.png)

6. 上述配置完成后即可开始使用SSH公钥进行GitLab配置使用

    

## GitLab配置SSH密钥

1. 使用用户名、密码登录gitlab，右上角点击头像->“Perferences”->"SSH 密钥"

   ![image-20210428142931255](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428142931255.png)

   ![image-20210430150305270](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210430150305270.png)

2. 复制RSA公钥，在输入框架输入生成**RSA公钥**，修改密钥标题和到期时间，点击“添加密钥”即可使用该密钥进行免密登录。密钥标题和到期时间可使用默认设置，RSA公钥为PuttyGen的多行文本框的文本，或者用记事本方式打开`id_rsa.pub`文件，赋值里面的文本即可。

   ![image-20210428143112997](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428143112997.png)

   

## TortoiseGit配置SSH私钥

​	在使用TortoiseGit导出界面中，勾选“Load Putty Key”，选择你之前保存ppk私钥文件即可

![image-20210428143830684](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428143830684.png)



## 使用演示

### Intellij Ideal 的git使用

1. 配置git命令，Setting ->Version Controll-> 选择git.exe安装路径![image-20210428144340580](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428144340580.png)

2. 复制项目的“SSH 克隆”路径![image-20210428144443727](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428144443727.png)

3. 新建项目，选择“Project from version Control” ，填入SSH地址即可

   ![image-20210428144539739](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428144539739.png)

### TortoiseGit使用

1. 选择导入项目“Git Clone”

2. 在导入界面勾选“Load Putty key” ，选择你保存的ppk文件

   ![image-20210428143830684](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428143830684.png)

3. 复制项目的SSH 地址，并填入到URL中![image-20210428144443727](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428144443727.png)

4. 确定即可

## 常见问题

### 不使用Tortoisegit生成SSH密钥

​	可以使用git自带的SSH-keygen.exe生成RSA密钥。该文件在git安装目录下的`/usr/bin`目录下。![image-20210428145324226](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428145324226.png)

操作步骤为:

1. 命令行打开ssh-keygen.exe文件

2. 按照提示输入或者一直回车即可生成RSA密钥，默认生产的RSA为用户路径的.ssh的文件名为`id_rsa.pub`和`id_rsa`文件，分别为RSA的公钥和私钥。

   ![image-20210428150029198](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428150029198.png)

   ![image-20210428145723472](Windows下使用Tortoisegit配置git免密使用教程.assets/image-20210428145723472.png)

### 无法查看.ssh文件夹

%home%下（~）的.ssh文件夹，一般windows 7以后的在c:\用户\“自己的用户名”下面。没有的话，可以新建。

## 拓展阅读

- git常见操作命令，可查看<a href="https://git-scm.com/book/zh/v2">git中文教程</a>

- 参考文章<a href="https://blog.csdn.net/chinabinlang/article/details/89886519">windows git 添加ssh</a>



