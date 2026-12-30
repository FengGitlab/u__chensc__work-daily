# docker配置tls

因为安全考虑，在idea中使用docker-compose中需要在docker中配置tls，不然，会报`["TLS configuration is invalid"](https://stackoverflow.com/questions/36613755/tls-configuration-is-invalid-when-call-docker-compose-build)`错误，使得`docker-compose up`命令无法使用，虽然可以在使用该命令时使用tcp连接，增加`DOCKER_TLS_VERIFY=;DOCKER_CERT_PATH=`参数，但在idea上就无法使用图形用`docker-compose  down`,非常麻烦，所以就配置tls更好。

## 配置方式（https://www.gaoyaxuan.net/blog/324.html）

为了能够远程管理docker,就需要开启docker的远程访问的api,但是直接对外开启没有安全保护的2375是存在安全隐患的,[Docker暴露2375端口，引起安全漏洞](https://www.gaoyaxuan.net/zb_system/cmd.php?act=ajax&hk_url=aHR0cDovL2RvY2tvbmUuaW8vYXJ0aWNsZS8xMzQ2),那么我们就需要开启TLS认证的2376（通常）端口.

[开启非验证的2375端口参考](https://www.gaoyaxuan.net/blog/312.html)

下面我们针对CoreOS 7 系统进行配置：

## 一、利用系统自带的openssl生成相应的服务端和客户端证书

我们利用脚本自动生成，这样非常便捷，脚本（auto-tls-certs.sh）如下：

```bash
#!/bin/bash
# 
# -------------------------------------------------------------
# 自动创建 Docker TLS 证书
# -------------------------------------------------------------

# 以下是配置信息
# --[BEGIN]------------------------------

CODE="dp"
#此处填写的是docker服务器的ip
IP="192.168.1.50"
PASSWORD="密码"
COUNTRY="CN"
STATE="BEIJING"
CITY="BEIJING"
ORGANIZATION="公司"
ORGANIZATIONAL_UNIT="Dev"
COMMON_NAME="$IP"
EMAIL="邮箱"

# --[END]--

# Generate CA key
openssl genrsa -aes256 -passout "pass:$PASSWORD" -out "ca-key-$CODE.pem" 4096
# Generate CA
openssl req -new -x509 -days 365 -key "ca-key-$CODE.pem" -sha256 -out "ca-$CODE.pem" -passin "pass:$PASSWORD" -subj "/C=$COUNTRY/ST=$STATE/L=$CITY/O=$ORGANIZATION/OU=$ORGANIZATIONAL_UNIT/CN=$COMMON_NAME/emailAddress=$EMAIL"
# Generate Server key
openssl genrsa -out "server-key-$CODE.pem" 4096

# Generate Server Certs.
openssl req -subj "/CN=$COMMON_NAME" -sha256 -new -key "server-key-$CODE.pem" -out server.csr

echo "subjectAltName = IP:$IP,IP:127.0.0.1" >> extfile.cnf
echo "extendedKeyUsage = serverAuth" >> extfile.cnf

openssl x509 -req -days 365 -sha256 -in server.csr -passin "pass:$PASSWORD" -CA "ca-$CODE.pem" -CAkey "ca-key-$CODE.pem" -CAcreateserial -out "server-cert-$CODE.pem" -extfile extfile.cnf


# Generate Client Certs.
rm -f extfile.cnf

openssl genrsa -out "key-$CODE.pem" 4096
openssl req -subj '/CN=client' -new -key "key-$CODE.pem" -out client.csr
echo extendedKeyUsage = clientAuth >> extfile.cnf
openssl x509 -req -days 365 -sha256 -in client.csr -passin "pass:$PASSWORD" -CA "ca-$CODE.pem" -CAkey "ca-key-$CODE.pem" -CAcreateserial -out "cert-$CODE.pem" -extfile extfile.cnf

rm -vf client.csr server.csr

chmod -v 0400 "ca-key-$CODE.pem" "key-$CODE.pem" "server-key-$CODE.pem"
chmod -v 0444 "ca-$CODE.pem" "server-cert-$CODE.pem" "cert-$CODE.pem"

# 打包客户端证书
mkdir -p "tls-client-certs-$CODE"
cp -f "ca-$CODE.pem" "cert-$CODE.pem" "key-$CODE.pem" "tls-client-certs-$CODE/"
cd "tls-client-certs-$CODE"
tar zcf "tls-client-certs-$CODE.tar.gz" *
mv "tls-client-certs-$CODE.tar.gz" ../
cd ..
rm -rf "tls-client-certs-$CODE"

# 拷贝服务端证书
mkdir -p /etc/docker/certs.d
cp "ca-$CODE.pem" "server-cert-$CODE.pem" "server-key-$CODE.pem" /etc/docker/certs.d/
```

对脚本中的变量进行修改后运行，自动会创建好tls证书，服务器的证书在**/etc/docker/certs.d/**目录下:

[![img](docker配置tls.assets/9zddOvcJgQWC.png)](https://qntc.gaoyaxuan.net/blog/20190509/9zddOvcJgQWC.png)



客户端的证书在运行脚本的目录下，同时还自动打好了一个.tar.gz的包，很方便。

[![img](docker配置tls.assets/PT2EhKtFlcfo.png)](https://qntc.gaoyaxuan.net/blog/20190509/PT2EhKtFlcfo.png)

## 二、配置Docker服务

配置下docker.service
我的机器上在**/lib/systemd/system/docker.service**，每个机器可能不一样，自己找找吧。
更改ExecStart所在行为：

更改前的样子: 

[![img](docker配置tls.assets/Sffh5GUJDk9I.png)](https://qntc.gaoyaxuan.net/blog/20190509/Sffh5GUJDk9I.png)

 更改后: 



[![img](docker配置tls.assets/SmTTHjNpd31l.png)](https://qntc.gaoyaxuan.net/blog/20190509/SmTTHjNpd31l.png)



代码样例:

```bash
ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -D -H tcp://0.0.0.0:2376   \
		 --tlsverify --tlscacert=/etc/docker/certs.d/ca-dp.pem   \
	        --tlscert=/etc/docker/certs.d/server-cert-dp.pem     \
		--tlskey=/etc/docker/certs.d/server-key-dp.pem
```

上面文件编辑保存后执行，以下命令重载配置重启服务：

```bash
systemctl daemon-reload
systemctl restart  docker
```

**如果更改有误,docker 是无法启动的**

## 测试：

然后将客户端的几个pem(tls-client-certs-dp.tar.gz 里面的就是客户端的pem)文件发送到客户端。随便你怎么发送。

然后解压,进入到客户端的pem的文件夹,并执行如下命令

```bash
curl https://192.168.1.50:2376/info --cert ./cert-dp.pem --key ./key-dp.pem --cacert ./ca-dp.pem
```

如果你能成功看到一个json字符串，就表示成功了。
如果你看到的是curl: (35) gnutls_handshake() failed: Certificate is bad
那就是哪里没有配置配置正确,慢慢找问题吧!



## 配置Portainer远程TLS连接



[![img](docker配置tls.assets/mlgL3GnypkO8.png)](https://qntc.gaoyaxuan.net/blog/20190509/mlgL3GnypkO8.png)



证书对应选择：

1. ca.pem
2. cert.pem
3. key.pem

这样就完成了。注意如果之前开启了未认证的2375端口，请关闭并禁用，重启docker服务。

## IDEA 连接Docker的坑:

1、在用IDEA的 Docker integration 连接开启 TLS 的docker 时,使用tcp协议是不对的,导致无法连接成功!

[![img](docker配置tls.assets/NYulWE6b0s61.png)](https://qntc.gaoyaxuan.net/blog/20190509/NYulWE6b0s61.png)

2、idea（2022.3.1）配置证书路径，里面的文件名必须为`ca.pem`、`cert.pem`和`key.pem`，否则会提示找不到证书