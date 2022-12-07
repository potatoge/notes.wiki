# Debian VPS 配置ssh密码root登录



#### 修改root密码

sudo passwd root

su root

> 然后修改 vi /etc/ssh/sshd_config文件内容 具体参考

1、查看是否安装 openssh-server，执行命令：yum list installed | grep openssh-server

![img](https://www.pianshen.com/images/397/5c38ba8e0f99008a6ea9f14cb93a9525.png)

如果有openssh-server，则是已安装，如果没有则需要安装，执行安装命令：yum install openssh-server

 

2、打开sshd配置文件sshd_config ，执行命令：vi /etc/ssh/sshd_config 

![img](https://www.pianshen.com/images/445/a76292710f509cb57425b2f1397172ad.png)

去掉监听端口、地址前的注释：

![img](https://www.pianshen.com/images/448/09ce000e6cbfeeb9c5a8af3218228858.png)

 

3、开启远程登录：

![img](https://www.pianshen.com/images/188/480124bc6aa9d8086418b8d2cd02a14c.png)

 

4、开启用户密码作为连接验证，保存退出

![img](https://www.pianshen.com/images/563/ac19830b1d16d2d9c2301a37cc0e5573.png)

引用该链接：https://www.pianshen.com/article/80791885627/

 

最后用 下面这个命令重启服务

systemctl restart ssh



***



宝塔重启ssh

/etc/init.d/bt restart

 

顺带提一下

想kill -9 pid 杀对应端口进程

查看对应端口进程的ID命令参数

netstat -nltp|grep 22



***



# 修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆



### 介绍

甲骨文VPS默认是通过密钥文件登陆机器，无法直接用账户密码，所以需要做一些改动 让机器能直接通过root密码登陆。



### 登陆

首先我们需要用密钥登陆VPS，甲骨文Centos系统默认用户是：opc 

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第1张](https://img.laoxu.cc/2022/98b90b5fe1d14.png)



**点击连接以后选择导入密钥，确定登陆机器**

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第2张](https://img.laoxu.cc/2022/527d8ee66c34a.png)



- **输入命令切换到root权限并修改密码：**

```
 sudu su      #切换root权限
 
 psddwd       #修改密码
```



- **修改登陆方式**

1. **输入命令：**

```
 vi /root/.ssh/authorized_keys
```



**找到 “ssh-rsa”字样， 按键盘 ” i " 进入编辑模式，将 ssh-rsa 前面的内容全部删除**

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第3张](https://img.laoxu.cc/2022/b9f5a33b421f1.png)



**修改以后按 "Esc" 键退出编辑模式，" :wq " 回车保存**

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第4张](https://img.laoxu.cc/2022/22953ffa7bfd8.png)



1. **修改第二处，输入命令：**

```
 vim /etc/ssh/sshd_config
```

**找到 “#PermitRootLogin” 字样，去掉前面的 “#” 号，如下：**

（注意 ” YES “ 后面有一个空格）

```
 PermitRootLogin yes         #允许root登录
```

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第5张](https://img.laoxu.cc/2022/d701f9fc1c22e.png)

**修改以后按 "Esc" 键退出编辑模式，" :wq " 回车保存**



- **找到 “ PasswordAuthentication no ” 字样，把 "no" 改成 "yes" 如下**

（注意 ” NO “ 后面有一个空格需要保留的）

```
 PasswordAuthentication yes            #开启密码登录
```

![修改甲骨文免费VPS登陆方式，用ROOT密码直接登陆  第6张](https://img.laoxu.cc/2022/67eb7a76c5099.png)

**修改以后按 "Esc" 键退出编辑模式，" :wq " 回车保存**



### 最后

到这一步基本完成，reboot 重启VPS后用root密码登陆即可。