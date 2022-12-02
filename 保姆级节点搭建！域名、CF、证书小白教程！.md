# 保姆级节点搭建！域名、CF、证书小白教程！

### 准备工作

#### 1.购买域名

购买地址：[[点击访问](https://www.namesilo.com/)](https://www.namesilo.com/)

freenom免费域名：[[点击访问](https://www.freenom.com/)](https://www.freenom.com/)

#### 2.注册 Cloudflare

注册地址：[[点击访问](https://cloudflare.com/)](https://cloudflare.com/)

##### 域名托管 Cloudflare

#### 3.下载SSH连接工具

下载地址：[[点击下载](http://www.hostbuf.com/t/988.html)](http://www.hostbuf.com/t/988.html)



***

#### 常用网站

```
https://tcp.ping.pe/    ##端口检测
https://scamalytics.com/        ##ip纯净度检测
https://tool.chinaz.com/port         ##站长工具>端口扫描
https://tools.ipip.net/traceroute.php    
IP125.com               ##查询我的 IP 地址

https://tool.chinaz.com/  ##站长工具
https://ping.pe/     ##端口、ip被墙查询
https://whoer.net/zh  ##检查ip伪装等信息

//域名托管 套cdn
https://www.cloudflare.com/    ## cf官网 域名解析...（一个神站）
https://gcore.com/          ##免费套cdn  被墙能用到
https://api.buliang0.cf/gcore   ##节点提取

https://www.freenom.com/   ##免费域名 （注册三要素：美国节点+无痕+全局）
```







### DD脚本

```
##Debian 10 64位

bash <(wget --no-check-certificate -qO- 'https://www.moeelf.com/attachment/LinuxShell/InstallNET.sh') -d 10 -v 64 -a

##Debian 11 64位

bash <(wget --no-check-certificate -qO- 'https://www.moeelf.com/attachment/LinuxShell/InstallNET.sh') -d 11 -v 64 -a

Ubuntu 20.04 64位

bash <(wget --no-check-certificate -qO- 'https://www.moeelf.com/attachment/LinuxShell/InstallNET.sh') -u 20.04 -v 64 -a
```

> 系统安装完成后的默认用户名为root，默认密码为:

```
MoeClub.org
```

更改root密码：  passwd root

输入你想要设置的密码即可，在ssh命令窗口输入密码`不显示是正常`的



#### SWAP脚本

```
wget -O box.sh https://raw.githubusercontent.com/BlueSkyXN/SKY-BOX/main/box.sh && chmod +x box.sh && clear && ./box.sh
```



#### 四合一 BBR Plus / 原版BBR / 魔改BBR （推荐）

> 支持环境 ：Centos 7, Debian 8/9, Ubuntu 16/18 测试通过, 不支持 OVZ

```
wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
```

#### Debian CentOS 开启自带BBR加速

> 本脚本只针对 **Debian≥9** 或是 **CentOS≥8** 以上的系统，可以开启系统自带BBR加速。

```
echo "net.core.default_qdisc=fq" >> 
/etc/sysctl.confecho 
"net.ipv4.tcp_congestion_control=bbr" >> 
/etc/sysctl.confsysctl -plsmod | grep bbr
```



***



## 实战篇

### 部署节点

测试 VPS 的 IP 是否可用，[[点击进入测试](https://ping.chinaz.com/)](https://ping.chinaz.com/)

用 SSH 工具连接 VPS，

输入相关代码

```
apt update -y          # Debian/Ubuntu 命令
```

```
apt install -y wget curl sudo vim git socat lsof ufw   #Debian/Ubuntu 命令
```

#### 安装x-ui面板

```
bash <(curl -Ls https://raw.githubusercontent.com/vaxilu/x-ui/master/install.sh) 
```



- 完成 X-ui 安装以后，我们可以输入 `VPSIP:端口`（如1.1.1.1:12345） 登录 X-ui 的管理面板（可以登录代表安装成功）
- 在 VPS 输入 `x-ui` 命令，进入 X-ui 的命令菜单

```
x-ui 面板管理脚本
  0. 退出脚本
————————————————
  1. 安装 x-ui
  2. 更新 x-ui
  3. 卸载 x-ui
————————————————
  4. 重置用户名密码
  5. 重置面板设置
  6. 设置面板端口
  7. 查看当前面板设置
————————————————
  8. 启动 x-ui
  9. 停止 x-ui
  10. 重启 x-ui
  11. 查看 x-ui 状态
  12. 查看 x-ui 日志
————————————————
  13. 设置 x-ui 开机自启
  14. 取消 x-ui 开机自启
————————————————
  15. 一键安装 bbr (最新内核)
  16. 一键申请SSL证书(acme申请)
```



***



### 申请证书

> 将`mydomain.com`替换成你的域名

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

##### 申请证书  

```bash
~/.acme.sh/acme.sh  --issue -d mydomain.com   --standalone
```

##### 安装证书 

```
~/.acme.sh/acme.sh --installcert -d mydomain.com --key-file /root/private.key --fullchain-file /root/cert.crt
```

##### 然后也可以开启自动更新：

```bash
acme.sh --upgrade --auto-upgrade
```





***



#### 如果默认CA无法颁发，则可以切换下列CA：

```bash
#切换 Let’s Encrypt： 

acme.sh --set-default-ca --server letsencrypt 

#切换 Buypass： 

acme.sh --set-default-ca --server buypass 

#切换 ZeroSSL： 

acme.sh --set-default-ca --server zerossl
```



***



#### 客户端配置示例：



![image_2022-11-17_18-29-36](https://user-images.githubusercontent.com/117555469/202451613-394b4224-576d-42bb-92f1-53deab680c75.png)



***