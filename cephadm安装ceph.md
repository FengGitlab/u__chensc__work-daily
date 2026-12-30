# cephadm安装ceph

## 版本描述

| 软件名称       | 版本号             |     |
| ---------- | --------------- | --- |
| 系统         | Centos7.5       |     |
| ceph       | octopus 15.2.13 |     |
| docker     | 20.10.7         |     |
| **Python** | **3**           |     |
|            |                 |     |

必须要使用Python3，无先进行安装

```shell
yum install python3 -y
```

版本说明：pacific（16） 以上版本需要Centos8以上支持

## 环境

| 主机名   | 系统       | IP           | OSD盘     | 角色                  |
|:----- |:-------- |:------------ |:-------- |:------------------- |
| ceph1 | CentOS 7 | 172.100.2.86 | sdb(20G） | Mon、OSD、rgw、mds、mgr |
| ceph2 | CentOS 7 | 172.100.2.87 | sdb(20G） | Mon、OSD、rgw、mds、mgr |
| ceph3 | CentOS 7 | 172.100.2.88 | sdb(20G） | Mon、OSD、mds         |

## 主点安装cephadm

### 手动下载方式

#### 下载cephadmin

```shell
curl --silent --remote-name --location https://github.com/ceph/ceph/raw/octopus/src/cephadm/cephadm
```

#### 添加可执行权限

```shell
chmod +x cephadm
```

#### 放到命令添加到PATH目录下

```shell
mv cephadm /usr/sbin/cephadm
```

### ~~yum下载方式~~

```shell
yum install cephadm -y 
```

## 安装前环境准备

### 关闭所有节点下关闭防火墙和安全校验

PS: 正式环境实际部署时，最好通过加入IP白名单的方式来操作，而不是直接关闭防火墙。

```shell
systemctl disable --now firewalld
setenforce 0
sed -i s/SELINUX=enforcing/SELINUX=permissive/g /etc/selinux/config
```

#### 所有节点更新hosts文件

```shell
cat >> /etc/hosts <<EOF
172.100.2.86 ceph1
172.100.2.87 ceph2
172.100.2.88 ceph3
EOF
```

#### 配置时间同步

```shell
yum install -y chrony
systemctl enable --now chronyd
```

## 创建集群

在ceph1（主节点）上面运行以下命令，该命令将创建群集的第一个`monitor daemon`，并且该`Mon`守护程序需要一个IP地址，你必须将Ceph群集的第一个主机的IP地址传递给命令

```shell
#cephadm bootstrap --mon-ip 172.100.2.86
Creating directory /etc/ceph for ceph.conf
Verifying podman|docker is present...
Verifying lvm2 is present...
Verifying time synchronization is in place...
Unit chronyd.service is enabled and running
Repeating the final host check...
podman|docker (/usr/bin/docker) is present
systemctl is present
lvcreate is present
Unit chronyd.service is enabled and running
Host looks OK
Cluster fsid: 2716045e-cf53-11eb-bd02-000c296b8b99
Verifying IP 172.100.2.86 port 3300 ...
Verifying IP 172.100.2.86 port 6789 ...
Mon IP 172.100.2.86 is in CIDR network 172.100.0.0/16
Pulling container image docker.io/ceph/ceph:v15...
Extracting ceph user uid/gid from container image...
Creating initial keys...
Creating initial monmap...
Creating mon...
Waiting for mon to start...
Waiting for mon...
mon is available
Assimilating anything we can from ceph.conf...
Generating new minimal ceph.conf...
Restarting the monitor...
Setting mon public_network...
Creating mgr...
Verifying port 9283 ...
Wrote keyring to /etc/ceph/ceph.client.admin.keyring
Wrote config to /etc/ceph/ceph.conf
Waiting for mgr to start...
Waiting for mgr...
mgr not available, waiting (1/10)...
mgr not available, waiting (2/10)...
mgr not available, waiting (3/10)...
mgr is available
Enabling cephadm module...
Waiting for the mgr to restart...
Waiting for Mgr epoch 4...
Mgr epoch 4 is available
Setting orchestrator backend to cephadm...
Generating ssh key...
Wrote public SSH key to to /etc/ceph/ceph.pub
Adding key to root@localhost's authorized_keys...
Adding host ceph1...
Deploying mon service with default placement...
Deploying mgr service with default placement...
Deploying crash service with default placement...
Enabling mgr prometheus module...
Deploying prometheus service with default placement...
Deploying grafana service with default placement...
Deploying node-exporter service with default placement...
Deploying alertmanager service with default placement...
Enabling the dashboard module...
Waiting for the mgr to restart...
Waiting for Mgr epoch 12...
Mgr epoch 12 is available
Generating a dashboard self-signed certificate...
Creating initial admin user...
Fetching dashboard port number...
Ceph Dashboard is now available at:

         URL: https://ceph1:8443/
        User: admin
    Password: REDACTED_CREDENTIAL

You can access the Ceph CLI with:

    sudo /usr/sbin/cephadm shell --fsid 2716045e-cf53-11eb-bd02-000c296b8b99 -c /etc/ceph/ceph.conf -k /etc/ceph/ceph.client.admin.keyring

Please consider enabling telemetry to help improve Ceph:

    ceph telemetry on

For more information see:

    https://docs.ceph.com/docs/master/mgr/telemetry/

Bootstrap complete.
```

该命令将：

- 在ceph1节点上为Ceph集群创建`Mon`和`Mgr`服务
- 生成一个新的SSH Key，并将其添加到root用户的/root/.ssh/authorized_keys文件中
- 将默认的配置文件写入/etc/ceph/ceph.conf
- 创建client.admin密钥的副本到/etc/ceph/ceph.client.admin.keyring
- 将public key写入到/etc/ceph/ceph.pub

> 如果你通过Chorme打开管理后台网址，提示SSL错误并无法继续时候，请在浏览器页面任何位置输入`thisisunsafe`字符串就可以访问了。。。。。

## Ceph CLI

通过如下命令可以进入`ceph shell`

```shell
$cephadm shell
Inferring fsid 2716045e-cf53-11eb-bd02-000c296b8b99
Inferring config /var/lib/ceph/2716045e-cf53-11eb-bd02-000c296b8b99/mon.ceph1/config
Using recent ceph image ceph/ceph@sha256:056637972a107df4096f10951e4216b21fcd8ae0b9fb4552e628d35df3f61139
[ceph: root@ceph1 /]# ceph -v
ceph version 15.2.13 (c44bc49e7a57a87d84dfff2a077a2058aa2172e2) octopus (stable)
```

查看集群状态

```bash
[ceph: root@node0 /]# ceph -s
ceph version 15.2.13 (c44bc49e7a57a87d84dfff2a077a2058aa2172e2) octopus (stable)
[ceph: root@ceph1 /]# ceph -s
  cluster:
    id:     2716045e-cf53-11eb-bd02-000c296b8b99
    health: HEALTH_WARN
            OSD count 0 < osd_pool_default_size 3

  services:
    mon: 1 daemons, quorum ceph1 (age 2m)
    mgr: ceph1.mxpper(active, since 103s)
    osd: 0 osds: 0 up, 0 in

  data:
    pools:   0 pools, 0 pgs
    objects: 0 objects, 0 B
    usage:   0 B used, 0 B / 0 B avail
    pgs:     
```

查看Ceph版本

```bash
[ceph: root@node0 /]# ceph -v
ceph version 15.2.13 (c44bc49e7a57a87d84dfff2a077a2058aa2172e2) octopus (stable)
```

**以后我们操作ceph的时候都是在ceph shell环境中运行的.**

- 设置集群默认的Mon数量

一个典型的Ceph集群具有三个或五个Mon守护程序，这些守护程序分布在不同的主机上，默认情况下，Cephadm将设置5个Mon节点，可以通过以下指令将集群Mon数量设置为默认一个。

```bash
$ ceph orch apply mon 1
```

### 将ceph命令映射到本地

Cephadm不需要在主机上安装任何Ceph包。但是，建议启用对ceph命令的简单访问。

PS:ceph 的pacific版本无Centos7的安装包，会自动安装10的低版本，会导致版本不兼容。

cephadm shell命令在安装了所有Ceph包的容器中启动一个bash shell。默认情况下，如果在主机上的/etc/ceph中找到配置和keyring文件，它们将被传递到容器环境中，这样外壳就可以完全正常工作了。

##### 添加Octopus版本的yum源，配置为阿里yum源

vim /etc/yum.repos.d/ceph.repo

```shell
[Ceph]
name=Ceph packages for $basearch
baseurl=https://mirrors.aliyun.com/ceph/rpm-octopus/el7/$basearch
enabled=1
gpgcheck=0
type=rpm-md

[Ceph-noarch]
name=Ceph noarch packages
baseurl=https://mirrors.aliyun.com/ceph/rpm-octopus/el7/noarch
enabled=1
gpgcheck=0
type=rpm-md

[ceph-source]
name=Ceph source packages
baseurl=https://mirrors.aliyun.com/ceph/rpm-octopus/el7/SRPMS
enabled=1
gpgcheck=0
type=rpm-md
```

​    

```shell
$ yum makecache
# cephadm install ceph-common
Installing packages ['ceph-common']...
```

## 添加节点

设置public_network网段，提供给client访问（可选，非多网卡可使用默认的网关）

```shell
$ ceph config set mon public_network 172.100.0.0/16
```

在添加之前我们先查看现在集群中有多少节点

```bash
$ ceph orch host ls
HOST   ADDR          LABELS  STATUS  
ceph1  172.100.2.86   
```

在ceph1节点上将`/etc/ceph/ceph.pub`复制到ceph2和ceph3节点的root用户中

```shell
# ssh-copy-id -f -i  /etc/ceph/ceph.pub root@ceph2
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/etc/ceph/ceph.pub"
The authenticity of host 'ceph2 (172.100.2.87)' can't be established.
ECDSA key fingerprint is SHA256:vOOGUPch+Zt5jm7ULYqZJnpL/8vQfHYlKJIvIebuMSQ.
ECDSA key fingerprint is MD5:bb:99:70:2e:ea:65:d5:91:f7:38:66:a4:e7:11:80:a5.
Are you sure you want to continue connecting (yes/no)? yes
root@ceph2's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'root@ceph2'"
and check to make sure that only the key(s) you wanted were added.

[root@ceph1 ~]# ssh-copy-id -f -i  /etc/ceph/ceph.pub root@ceph3 #复制ssh key到ceph3中
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/etc/ceph/ceph.pub"
The authenticity of host 'ceph3 (172.100.2.88)' can't be established.
ECDSA key fingerprint is SHA256:updKkMcoWkaLyptqEAGOb/5JGPgy/645Ta+6i457DNA.
ECDSA key fingerprint is MD5:ac:8a:21:e5:41:a0:ea:c1:bb:57:e3:58:f7:12:11:9b.
Are you sure you want to continue connecting (yes/no)? yes
root@ceph3's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'root@ceph3'"
and check to make sure that only the key(s) you wanted were added.
```

告诉Ceph，新节点是集群的一部分

```bash
ceph orch host  add ceph2 --lables=ceph2
Added host 'ceph2'
ceph orch host  add ceph3
Added host 'ceph3'
```

查看现有的主机数量

```shell
ceph orch host ls
HOST   ADDR          LABELS  STATUS  
ceph1  172.100.2.86                  
ceph2  ceph2                         
ceph3  ceph3  
```

通过管理后台页面也可以查看现有主机数量

![cephadm dashboard](cephadm安装ceph.assets/1.png)

## 主机标签

添加标签可以更方便我们进行识别

- 在添加主机时通过–labels添加

```bash
$ ceph orch host add my_hostname --labels=my_label1
$ ceph orch host add my_hostname --labels=my_label1,my_label2
```

- 为现有的主机添加

```bash
$ ceph orch host label add node2 osd
```

查看主机数量

```bash
$ ceph orch host ls
HOST   ADDR   LABELS  STATUS
node0  node0
node1  node1
node2  node2  osd
```

- 要删除标签，请运行：

```bash
$ ceph orch host label rm node2 osd
```

查看主机数量

```bash
$ ceph orch host ls
HOST   ADDR   LABELS  STATUS
node0  node0
node1  node1
node2  node2
```

## Mon节点

我们将ceph2节点部署为监控节点

```bash
$ ceph orch apply mon ceph2
```

添加完成之后在管理后台可以看到`Monitors是2 (quorum 0, 1)`

- 通过标签的方式批量添加Mon节点

如果你有一组服务器需要批量更改为Mon节点，你可以先给他们添加一个mon标签

```bash
$ ceph orch host label add ceph1 mon
$ ceph orch host label add ceph2 mon
$ ceph orch host label add ceph3 mon
$ ceph orch host ls
```

然后执行以下指令

```bash
$ ceph orch apply mon label:mon
```

## OSD节点

 OSD服务是对象存储守护进程，负责把对象存储到本地文件系统，必须要有一块独立的磁盘作为存储。

### 如果没有独立磁盘，我们可以在Linux下面创建一个虚拟磁盘进行挂载，步骤如下：

 2.1. 初始化20G的镜像文件：

```shell
mkdir -p /usr/local/ceph-disk 
dd if=/dev/zero of=/usr/local/ceph-disk/ceph-disk-01 bs=1G count=20
```

 2.2. 将镜像文件虚拟成块设备：

```shell
losetup -f /usr/local/ceph-disk/ceph-disk-01
```

 2.3. 格式化（名称根据fdisk -l进行查询）：

```shell
mkfs.xfs -f /dev/loop0
```

### 如果有独立磁盘的话，那就简单一点

 3.1 直接格式化（ 名称根据fdisk -l进行查询）

mkfs.xfs -f /dev/sdb

我们需要在三个节点上面把设备`/dev/sdb`、`/dev/sdc\`、`/dev/sdd`这三块硬盘添加到存储中

- 查看设备列表

```bash
$ ceph orch device ls
Hostname  Path      Type  Serial               Size   Health   Ident  Fault  Available
ceph1     /dev/sdb  hdd           21.4G  Unknown  N/A    N/A    YES         
ceph2     /dev/sdb  hdd           21.4G  Unknown  N/A    N/A    YES         
ceph3     /dev/sdb  hdd           21.4G  Unknown  N/A    N/A    YES         
```

你也可以传递`--hostname`参数只查看某台主机的设备

```bash
$ ceph orch device ls --hostname=ceph1
Hostname  Path      Type  Serial               Size   Health   Ident  Fault  Available
ceph1     /dev/sdb  hdd           21.4G  Unknown  N/A    N/A    YES 
```

- 部署OSD

添加ceph1节点上面的`/dev/sdb`设备

```bash
$ ceph orch daemon add osd ceph1:/dev/sdb
Created osd(s) 0 on host 'ceph1'
```

添加将所有主机的所有可用设备

```bash
$ ceph orch apply osd --all-available-devices
```

运行以上命令后，如果集群检测到新设备将**自动添加到OSD**，要禁用在可用设备上自动创建OSD的功能，请使用以下unmanaged参数：

如果要避免此行为（禁用可用设备上的OSD自动创建），请使用unmanaged参数：

```bash
$ ceph orch apply osd --all-available-devices --unmanaged=true
```

`--dry-run`参数在不实际创建OSD的情况下呈现将要发生的情况的预览

```bash
$ ceph orch apply osd --all-available-devices --dry-run
NAME                  HOST  DATA      DB  WAL
all-available-devices ceph1 /dev/vdb  -   -
all-available-devices ceph2 /dev/vdc  -   -
all-available-devices ceph3 /dev/vdd  -   -
```

- 查看已挂载的OSD列表

```bash
$  ceph osd tree
ID  CLASS  WEIGHT   TYPE NAME       STATUS  REWEIGHT  PRI-AFF
-1         0.05846  root default                             
-3         0.01949      host ceph1                           
 0    hdd  0.01949          osd.0       up   1.00000  1.00000
-5         0.01949      host ceph2                           
 1    hdd  0.01949          osd.1       up   1.00000  1.00000
-7         0.01949      host ceph3                           
 2    hdd  0.01949          osd.2       up   1.00000  1.00000
```

- 激活现有的OSD

如果重新安装了主机的操作系统，则需要再次激活现有的OSD

```bash
$ ceph cephadm osd activate <host>...
```

## CephFS

CephFS需要一个或多个MDS守护程序,指定集群名及mds的数量

```shell
$ceph orch apply mds  testfs --placement=3
Scheduled mds.testfs update...
[root@ceph1 /]# ceph -s
  cluster:
    id:     40baac90-cfd3-11eb-b1c0-000c296b8b99
    health: HEALTH_OK

  services:
    mon: 3 daemons, quorum ceph1,ceph3,ceph2 (age 29m)
    mgr: ceph1.qvkjdj(active, since 29m), standbys: ceph2.djgteg
    mds: testfs:1 {0=testfs.ceph3.wudmni=up:active} 2 up:standby
    osd: 3 osds: 3 up (since 23m), 3 in (since 24m)

  data:
    pools:   3 pools, 65 pgs
    objects: 22 objects, 2.8 KiB
    usage:   3.0 GiB used, 57 GiB / 60 GiB avail
    pgs:     65 active+clean
```

查看创建的CephFS

```bash
$ ceph fs ls
name: testfs, metadata pool: cephfs.testfs.meta, data pools: [cephfs.testfs.data ]
```

- 使用CephFS

在ceph2节点上面通过`mount`的方式将CephFS挂载到本地

在ceph2创建挂载目录

```bash
$ mkdir /mnt/cephfs
```

在ceph1节点上面查看admin的key

```bash
cat /etc/ceph/ceph.client.admin.keyring 
[client.admin]
    key = AQAq9ctg5UJ8ARAAbILwg992ozfoY1D6VBw5kA==
```

通过mount挂载

```shell
$ mount -t ceph 172.100.2.86:6789:/ /mnt/cephfs -o name=admin,secret=REDACTED_CREDENTIAL
```

写入`/etc/fstab`自动挂载（可选）

```bash
$ umount /mnt/cephfs
$ vim /etc/fstab
ceph 172.100.2.86:6789:/     /mnt/cephfs    ceph    name=admin,secret=REDACTED_CREDENTIAL,noatime,_netdev    0 2
$ mount -a
```

查看挂载点

```bash
$ df -h | grep mnt
172.100.2.86:6789:/   18G     0   18G   0% /mnt/cephfs
```

写入数据测试

```bash
$ echo ping > /mnt/cephfs/pong
$ cat /mnt/cephfs/pong
ping
```

## RGW

### 领域创建（可选）

创建一个领域test:

```shell
[root@ceph1 /]# radosgw-admin realm create --rgw-realm=test --default
{
    "id": "99e26403-640b-4ee9-bc54-4308e52d10e7",
    "name": "rgw-org",
    "current_period": "48333f86-11b3-4668-8d8a-b2bbdf316cb5",
    "epoch": 1
}
```

创建一个zonegroup

```shell
[root@ceph1 /]# radosgw-admin zonegroup create --rgw-zonegroup=rgwgroup --master --default
{
    "id": "6927850a-d2dc-4ab9-8704-4a89015a39e0",
    "name": "rgwgroup",
    "api_name": "rgwgroup",
    "is_master": "true",
    "endpoints": [],
    "hostnames": [],
    "hostnames_s3website": [],
    "master_zone": "",
    "zones": [],
    "placement_targets": [],
    "default_placement": "",
    "realm_id": "99e26403-640b-4ee9-bc54-4308e52d10e7",
    "sync_policy": {
        "groups": []
    }
}
```

创建一个区域

```shell
[root@ceph1 /]# radosgw-admin zone create --rgw-zonegroup=rgwgroup --rgw-zone=zone-dc1 --master --default
{
    "id": "61700956-b216-4e2a-8a8e-48ffad98dae4",
    "name": "zone-dc1",
    "domain_root": "zone-dc1.rgw.meta:root",
    "control_pool": "zone-dc1.rgw.control",
    "gc_pool": "zone-dc1.rgw.log:gc",
    "lc_pool": "zone-dc1.rgw.log:lc",
    "log_pool": "zone-dc1.rgw.log",
    "intent_log_pool": "zone-dc1.rgw.log:intent",
    "usage_log_pool": "zone-dc1.rgw.log:usage",
    "roles_pool": "zone-dc1.rgw.meta:roles",
    "reshard_pool": "zone-dc1.rgw.log:reshard",
    "user_keys_pool": "zone-dc1.rgw.meta:users.keys",
    "user_email_pool": "zone-dc1.rgw.meta:users.email",
    "user_swift_pool": "zone-dc1.rgw.meta:users.swift",
    "user_uid_pool": "zone-dc1.rgw.meta:users.uid",
    "otp_pool": "zone-dc1.rgw.otp",
    "system_key": {
        "access_key": "",
        "secret_key": ""
    },
    "placement_pools": [
        {
            "key": "default-placement",
            "val": {
                "index_pool": "zone-dc1.rgw.buckets.index",
                "storage_classes": {
                    "STANDARD": {
                        "data_pool": "zone-dc1.rgw.buckets.data"
                    }
                },
                "data_extra_pool": "zone-dc1.rgw.buckets.non-ec",
                "index_type": 0
            }
        }
    ],
    "realm_id": "99e26403-640b-4ee9-bc54-4308e52d10e7"
}
```

为特定领域和区域部署一组radosgw守护进程，这里只指定了两个节点开启rgw

```shell
[root@ceph1 /]# ceph orch apply rgw test zone-dc1 --placement="2 ceph1 ceph2 "
Scheduled rgw.test.zone-dc1 update...
```

### 创建RGW

通过标签将多台主机创建rgw服务，以ceph1、ceph2创建

```bash
$ ceph orch host label add ceph1 rgw  # the 'rgw' label can be anything
$ ceph orch host label add ceph2 rgw
```

查看主机标签

```bash
$ ceph orch host ls
HOST   ADDR   LABELS   STATUS
ceph1  ceph1  mon rgw          
ceph2  ceph2  mon rgw          
ceph3  ceph3  mon
```

在标签为rgw的主机上面创建rgw服务，每个节点运行两个进程，端口从8000开始

```bash
$ ceph orch apply rgw test zone-dc1'--placement=label:rgw count-per-host:2' --port=8000
```

如果你只需要在一台主机上运行RGW服务，那么只需要执行以下指令

```bash
$ ceph orch apply rgw test
```

更多参数请通过如下指令查看

```bash
$ ceph orch apply rgw --help
```

### 测试

- 创建用户系统用户admin和普通用户csc

```bash
[root@ceph1 /]# radosgw-admin user create --uid=admin --display-name=admin --system
{
    "user_id": "admin",
    "display_name": "admin",
    "email": "",
    "suspended": 0,
    "max_buckets": 1000,
    "subusers": [],
    "keys": [
        {
            "user": "admin",
            "access_key": "IO4CYCS9TKWF8T1YKI0O",
            "secret_key": "3fvS9sFBJBXhPd961FFfAUCqUJF9o9EAEKGIvv2p"
        }
    ],
    "swift_keys": [],
    "caps": [],
    "op_mask": "read, write, delete",
    "system": "true",
    "default_placement": "",
    "default_storage_class": "",
    "placement_tags": [],
    "bucket_quota": {
        "enabled": false,
        "check_on_raw": false,
        "max_size": -1,
        "max_size_kb": 0,
        "max_objects": -1
    },
    "user_quota": {
        "enabled": false,
        "check_on_raw": false,
        "max_size": -1,
        "max_size_kb": 0,
        "max_objects": -1
    },
    "temp_url_keys": [],
    "type": "rgw",
    "mfa_ids": []
}
[root@ceph1 ceph]# radosgw-admin user create --uid=csc --display-name=csc
{
    "user_id": "csc",
    "display_name": "csc",
    "email": "",
    "suspended": 0,
    "max_buckets": 1000,
    "subusers": [],
    "keys": [
        {
            "user": "csc",
            "access_key": "0KAPV7JUOUT0L1LIBICW",
            "secret_key": "mBLQo3FXTKYJwrNto2K87qBEU10VEDRugi1nGbBn"
        }
    ],
    "swift_keys": [],
    "caps": [],
    "op_mask": "read, write, delete",
    "default_placement": "",
    "default_storage_class": "",
    "placement_tags": [],
    "bucket_quota": {
        "enabled": false,
        "check_on_raw": false,
        "max_size": -1,
        "max_size_kb": 0,
        "max_objects": -1
    },
    "user_quota": {
        "enabled": false,
        "check_on_raw": false,
        "max_size": -1,
        "max_size_kb": 0,
        "max_objects": -1
    },
    "temp_url_keys": [],
    "type": "rgw",
    "mfa_ids": []
}
```

在`/etc/ceph`中创建`rgw-api-access-key.txt` 和`rgw-api-secret-key.txt`，保存上面的`access_key`和`secret_key`

设置dashboard凭证

```shell
[root@ceph1 ceph]# vim rgw-api-access-key.txt
[root@ceph1 ceph]# vim rgw-api-secret-key.txt
[root@ceph1 ceph]# ceph dashboard set-rgw-api-access-key -i /etc/ceph/rgw-api-access-key.txt 
Option RGW_API_ACCESS_KEY updated
[root@ceph1 ceph]# ceph dashboard set-rgw-api-secret-key -i /etc/ceph/rgw-api-secret-key.txt 
Option RGW_API_SECRET_KEY updated
```

\#设置禁用证书验证、http访问方式及使用admin账号

```shell
[root@ceph1 ceph]# ceph dashboard set-rgw-api-ssl-verify False
Option RGW_API_SSL_VERIFY updated
[root@ceph1 ceph]# ceph dashboard set-rgw-api-scheme http
Option RGW_API_SCHEME updated
[root@ceph1 ceph]# ceph dashboard set-rgw-api-host 172.100.2.86
Option RGW_API_HOST updated
[root@ceph1 ceph]# ceph dashboard set-rgw-api-port 80
Option RGW_API_PORT updated
[root@ceph1 ceph]# ceph dashboard set-rgw-api-user-id admin
Option RGW_API_USER_ID updated
```

重启RGW

```shell
[root@ceph135 ~]# ceph orch restart rgw
```

![image-20210618142118246](cephadm安装ceph.assets/image-20210618142118246.png)

#### 代码测试

在ceph2中测试

- 安装boto3

```bash
$ pip3 install boto3
```

- 创建测试脚本$ vim testRGW.py，此处需要使用普通用户csc的密码和密钥，否则保存

```python
import urllib3
import boto3

urllib3.disable_warnings()

s3 = boto3.resource(
    service_name='s3',
    aws_access_key_id="0KAPV7JUOUT0L1LIBICW",
    aws_secret_access_key="REDACTED_CREDENTIAL",
    endpoint_url='http://172.100.2.86:80',
    verify=False
)
#location = {'LocationConstraint': 'zone-dc1'}#此处填写对应区域，不指定留空
str_bucket_name = "bucket-test"#不能有下划线，只能用-
s3.create_bucket(Bucket=str_bucket_name)


for bucket in s3.buckets.all():  # 获取所有bucket
    # 将实际转为本地时间
    print({"name": bucket.name})

# 存储文件流或字符串中的数据
s3.Object(str_bucket_name, 'hello.txt').put(Body=open('/root/hello.txt', 'rb'))
# 删除指定的bucket
#for bucket in s3.buckets.all():
 #   if bucket.name == str_bucket_name:
  #      bucket.objects.all().delete()   # 等价于下面两行
        # for obj in bucket.objects.all():
        #     obj.delete()
   #     bucket.delete()
```

执行脚本创建名为`test`的`bucket`

```bash
$ python3 testRGW.py
2021-04-20 04:01:06.952000+00:00 test
```

其他脚本的示例请参考[ceph-s3-examples](https://github.com/ronaldddilley/ceph-s3-examples)

- 通过s3fs-fuse将s3挂载到本地测试

安装[s3fs-fuse](https://github.com/s3fs-fuse/s3fs-fuse)

```bash
$ yum install epel-release -y
$ yum install s3fs-fuse -y
```

将密钥写入到配置文件中

```bash
$ echo IO4CYCS9TKWF8T1YKI0O:3fvS9sFBJBXhPd961FFfAUCqUJF9o9EAEKGIvv2p > ${HOME}/.passwd-s3fs
$ chmod 600 ${HOME}/.passwd-s3fs
```

创建挂载点

```bash
$ mkdir /mnt/s3
$ s3fs -o use_path_request_style -o url=http://cpeh1:80 test /mnt/s3
$ df -h | grep s3
s3fs                  38G  4.1G   34G  11% /mnt/s3
```

文件写入测试

```bash
$ echo ping > /mnt/s3/pong
$ cat /mnt/s3/pong
ping
```

## 结束

- 查看集群状态

```bash
$ ceph -s
  cluster:
    id:     523d520c-a179-11eb-b470-0800278a6302
    health: HEALTH_OK

  services:
    mon: 2 daemons, quorum node0,node1 (age 2h)
    mgr: node1.bvfakn(active, since 70m)
    mds: 1/1 daemons up, 1 standby
    osd: 9 osds: 9 up (since 2h), 9 in (since 2h)
    rgw: 4 daemons active (2 hosts, 1 zones)

  data:
    volumes: 1/1 healthy
    pools:   9 pools, 209 pgs
    objects: 389 objects, 33 KiB
    usage:   262 MiB used, 45 GiB / 45 GiB avail
    pgs:     209 active+clean
```

- 查看DashBoard

注意，如果你是部署了多个mgr，需要通过`ceph -s`查看mgr运行在那个节点上，上面可以看到mgr运行在node1节点，所以我们打开node1节点的IP+PORT

![cephadm dashboard](cephadm安装ceph.assets/2.png)

## 常见问题

### 卡在waiting for mon

在使用cephadm安装启动mon时，一直卡在waiting for mon 如下

```shell
Pulling container image docker.io/ceph/ceph:v16...
Ceph version: ceph version 16.2.4 (3cbe25cde3cfa028984618ad32de9edc4c1eaed0) pacific (stable)
Extracting ceph user uid/gid from container image...
Creating initial keys...
Creating initial monmap...
Creating mon...
firewalld ready
Waiting for mon to start...
Waiting for mon...
```

1、解决方案，查看防火墙是否开启，是否开放相应端口：3300、6789

2、查看docker版本，是否为低版本docker，更新docker版本到适应版本，已知1.x版本不支持

### dashbard密码多次输入导致帐号被禁用

如果用户帐户因多次无效登录尝试而被禁用，则需要由管理员手动启用。这可以通过以下命令完成：

```shell
ceph dashboard ac-user-enable <username>
```

## 参考资料

- Cephadm方式安装部署Ceph集群环境(octopus版)[https://www.ityww.cn/1588.html]
- CentOS8安装与配置Ceph Octopus教程[https://blog.csdn.net/caiyqn/article/details/106535070]
- [通过Cephadm部署容器化Ceph集群](https://ansheng.me/deploy-a-containerized-ceph-cluster-through-cephadm/)[https://ansheng.me/deploy-a-containerized-ceph-cluster-through-cephadm/]
- 官方教程[https://docs.ceph.com/en/latest/cephadm/rgw/]

ceph总是自动创建`zone-dc1`的rgw

使用：`  ceph orch rm rgw.rgw-org.zone-dc1` 删除rgw实例