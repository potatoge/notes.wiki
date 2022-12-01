## 安装 [[acme.sh](http://acme.sh/)](http://acme.sh/)

#### acme证书指南

> 准备工作：

- 安装socat

```
apt install socat
```

- 开放80端口

```
ufw allow 80
```



##### 安装acme

```bash
curl https://get.acme.sh | sh
```

##### 重新加载 Bash

```bash
source ~/.bashrc
```

##### 注册账号

```bash
~/.acme.sh/acme.sh --register-account -m xxxx@xxxx.com
```

##### 申请证书  `将mydomain.com替换成你的域名`

```bash
~/.acme.sh/acme.sh  --issue -d mydomain.com   --standalone
```

##### 安装证书  `将mydomain.com替换成你的域名`

```
~/.acme.sh/acme.sh --installcert -d mydomain.com --key-file /root/private.key --fullchain-file /root/cert.crt
```

##### 然后也可以开启自动更新：

```bash
acme.sh --upgrade --auto-upgrade
```

至此，大功告成！

***





### 默认CA无法颁发，则可以切换下列CA：

> #### 选择默认 CA

目前 [[acme.sh](http://acme.sh/)](http://acme.sh/) 支持四个正式环境 CA，分别是 Let's Encrypt、Buypass、ZeroSSL 和 [[SSL.com](http://ssl.com/)](http://ssl.com/)，默认使用 ZeroSSL，如果需要更换可以使用如下命令：

切换 Let's Encrypt

```bash
acme.sh --set-default-ca --server letsencrypt
```

切换 Buypass

```bash
acme.sh --set-default-ca --server buypass
```

切换 ZeroSSL

```bash
acme.sh --set-default-ca --server zerossl
```