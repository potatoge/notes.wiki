# 搭建开源的 Telegram 人形自走机器人

> 本教程基于 Ubuntu 20.04 系统，搭建 Pagermaid-Pyro ，其他系统请自行修改命令安装。理论上支持 AMD64 和 ARM 架构。
> GitHub 开源地址：https://github.com/TeamPGM/PagerMaid-Pyro
> GitLab 开源地址：https://gitlab.com/Xtao-Labs/PagerMaid-Pyro
> 官方网站：https://xtaolabs.com/
> 官方 Telegram 频道：@PagerMaid_Modify
>
> -------------------------

#### [[Telegram机器人(TGbot)交互申请指南](https://www.kejiwanjia.com/jiaocheng/zheteng/5132.html)](https://www.kejiwanjia.com/jiaocheng/zheteng/5132.html)

> ##### [**BOT_API_ID**、**BOT_API_HASH**获取](https://my.telegram.org/)



一键安装

```
wget https://cdn.staticaly.com/gh/TeamPGM/PagerMaid-Pyro/development/utils/install.sh -O install.sh&& chmod +x install.sh && bash install.sh
```

docker一键安装

```
wget https://raw.githubusercontent.com/TeamPGM/PagerMaid-Pyro/development/utils/docker.sh -O docker.sh && chmod +x docker.sh && bash docker.sh
```

> 按照本教程的步骤会将 Pagermaid-Pyro 安装至 /var/lib/pgp 目录下。
> 这样可以实现双版本同时运行，同时也可以在不同目录同时搭建以实现一机多账号，例如：
> /var/lib/pgp1, /var/lib/pgp2, …
>
> ~~都一键脚本了还要啥教程~~
>
> -------------------------



Docker 版手动部署可以看这篇文章：[[人形自走 BOT PagerMaid 在 ARM 平台的搭建](https://blog.ixiaocai.net/2022/05/28/PagerMaid-ARM-Docker.html)](https://blog.ixiaocai.net/2022/05/28/PagerMaid-ARM-Docker.html)
使用 Docker 版同样可以实现一机多账号，新建多个容器即可，这里不展开讲。

环境要求
Ubuntu>=16.04 / Debian>=9 (Debian 的操作与 Ubuntu 相似)
Python>=3.8
Python 版本查询：
Python3 -V
如版本低于 3.8 请自行搜索教程更新 Python 版本。



#### 手动安装

```
apt install -y sudo iptables vim
```



```
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
```



### 拉取项目

在拉取项目之前，首先更新 git ，否则之后可能出现无法更新的情况。

```
sudo apt install --upgrade git -y
```

拉取项目至 `/var/lib/pgp` 目录。

```
sudo -i
cd /var/lib && git clone https://github.com/TeamPGM/PagerMaid-Pyro.git pgp && cd pgp
```

### 安装软件包

首先更新 apt 包：

```
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip imagemagick libwebp-dev neofetch libzbar-dev libxml2-dev libxslt-dev tesseract-ocr tesseract-ocr-all -y
```

```
pip3 install -r requirements.txt
```

> 如果出现 `ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'requirements.txt'` 报错，请先检查当前目录是否为 `/var/lib/pgp` ，如果位于该目录仍然报错，请重新执行 **拉取项目** 步骤。
> 出现以下提示代表安装成功。



![img](https://static.collei.net/blog/images/p32_03.png)



### 修改配置文件

执行以下命令，将配置文件 `config.gen.yml` 复制一份并且命名为 `config.yml`

```
cp config.gen.yml config.yml
```

修改 `config.yml`

```
vim config.yml
```



- 生成后，只需要复制 api_id 和 api_hash 值并分别填入 api_key 和 api_hash ，编辑时请注意不要删掉引号。
  当然也可以使用部分程序的 API Key（公开的 API Key 可能会受到限制，导致无法登录，此时仍需自行申请 API 。）

- 公开的API（点击展开）



![img](https://static.collei.net/blog/images/p32_04.png)



按以上图片中格式填写即可。
关于日志及报错信息记录（非必须修改）：
[![img](https://static.collei.net/blog/images/p32_05.png)](https://static.collei.net/blog/images/p32_05.png)

```
log: "False"    # False 代表禁用，True 代表启用
log_chatid: "503691334"    # 这里填写记录用的群组或频道ID
```

`config.yml` 中其他字段无需修改，暂不做说明。

### 登录账号

运行以下命令：

```
python3 -m pagermaid
```

此步需要填入完整的电话号码（eg：+18888888888，需要带上国际区号）然后 Telegram 会向你的其他客户端发送验证码，少数用户会向手机号发送验证码，填入验证码后，回车，如有两步验证密码，则再输入两步验证密码即可。

```
Enter phone number or bot token:    #此处填入手机号
Is "+18888888888" correct? (y/N):    # 号码显示正确输入 y ,错误输入 n
The confirmation code has been sent via Telegram app
Enter confirmation code:    # 此处输入 Telegram APP 中收到的验证码
# 如果设置了两步验证，则会出现以下提示
The two-step verification is enabled and a password is required
Password hint: None
Enter password (empty to recover):    # 此处输入两步验证密码
```

![img](https://static.collei.net/blog/images/p32_08.png)



出现已启动提示，代表登录成功，此时可以去 Telegram 任意聊天发送 `,help` 进行测试。

![img](https://static.collei.net/blog/images/p32_09.png)

> 请注意保护好您已登录的 `pagermaid.session` （该文件在 Pagermaid 运行目录下）。此文件可以进行账号所有操作，请不要分享给他人使用。

![img](https://static.collei.net/blog/images/p32_10.png)

### 进程守护

首先按下 Ctrl 键和 C 键停止运行
然后输入以下命令：

```
cat <<'TEXT' > /etc/systemd/system/pgp.service
[Unit]
Description=PagerMaid-Pyro telegram utility daemon
After=network.target

[Install]
WantedBy=multi-user.target

[Service]
Type=simple
WorkingDirectory=/var/lib/pgp
ExecStart=/usr/bin/python3 -m pagermaid
Restart=always
TEXT
```



![img](https://static.collei.net/blog/images/p32_11.png)



设置完成后启动程序：

```
systemctl start pgp
```

设置为开机自启：

```
systemctl enable pgp
```

> **
> 至此 Pagermaid-Pyro 搭建完成，enjoy ~**



如需停止程序，使用以下命令即可：

```
systemctl stop pgp
```





## 插件安装

安装后只能使用自带功能，但 Pagermaid 支持通过插件扩充功能。

官方 GitHub 插件仓库：https://github.com/TeamPGM/PagerMaid_Plugins_Pyro
官方 GitLab 插件仓库：https://gitlab.com/Xtao-Labs/PagerMaid_Plugins_Pyro
**请选择 v2 分支，master 分支为 Pagermaid-Modify（旧版）的插件，二者插件不兼容。**



![img](https://static.collei.net/blog/images/p32_12.png)

如上图，插件名即为文件夹名称，在任意聊天中发送 `,apt install <插件名>` 即可安装。
如需安装第三方/自制插件，发送插件 Python 文件至任意聊天，然后回复该文件并发送 `,apt install` 即可安装。

![img](https://static.collei.net/blog/images/p32_13.png)



如安装插件后遇到插件加载失败的情况（如图所示），请按照以下步骤排除解决：
1.重新安装插件。
2.使用 `,restart` 命令或在终端中输入 `systemctl restart pgp` 使程序重启。
3.在任意对话中发送 `,sh rm -rf ./plugins/*` 删除全部插件，然后重新安装插件。
4.检查环境 Python 版本是否为 `Python 3.8+` 。
5.重新搭建 PagerMaid-Pyro 。
如仍然不能解决，请前往 [[PagerMaid Telegram 群组](https://t.me/PagerMaid_Pyro)](https://t.me/PagerMaid_Pyro) 反馈。



插件使用

```
-apt install 插件名 #安装插件
#插件安装也可以一次性多个，用空格隔开。
-apt install dme eat autochangename bc
-apt disabled 插件名 #禁用插件
-apt remove 插件名 #卸载插件
-update 插件名 #更新插件
-alias set 旧命令 新命令 #重定向原插件命令，例如-alias set dme d，以后就只需要-d执行，而不是-dme。
-speedtest #测试机器速度
-sysinfo #查看机器信息
-status #查看机器运行状态
-restart #重启人形bot
```

```
sendat 定时发送消息
pmcaptcha -  #私聊简单数学验证#默认开启主动对话加入白名单
yvlu 
eat 
lottery 举行单群抽奖活动
atadmins 一键 AT 本群管理员
getdel 获取当前群组的死号数
unban 解除封禁一位用户
listusernames 列出所有属于自己的公开群组/频道
jikipedia 小鸡词典，梗查询
crazy4 天天疯狂！随机输出KFC疯狂星期四文案
 dictionary 查询英语单词的意思
 da 删除群内所有消息
 rate 货币汇率查询
 Autochangename 适配新版emoji库 (#56)
 google 谷歌搜索
  stickertopic 将你回复的静态贴纸转换为图片
  pictosticker 将你回复的图片转换为贴纸
  set_status 快速设置大会员自定义 emoji 状态
  get_status 获取自己或者他人的大会员自定义 emoji 状态
  trace 根据用户或者关键词自动点赞消息 (Sourcery 
  clear_private_chat 通过指定关键词清除私聊
```

> 安装常用插件

```
,apt install sendat pmcaptcha yvlu eat lottery atadmins unban crazy4 da  rate  google set_status get_status dme speed_test
```

> 重定向插件命令

```
，alias set dme d
，alias set atadmins a
，alias set speedtest s
```

> eat 插件包

```
，eat /https://raw.githubusercontent.com/lowking/PagerMaid_Plugins/modify/eat/config.json
```

> eat玩法

```
"tui": "tuì～",
    "jm": "揪咪～",
    "jgg": "举高高",
    "ez": "儿贼～",
    "sh": "鲨画",
    "sa": "啊～",
    "xchi": "小熊吃饼干",
    "qv": "去你的",
    "xkl": "小恐龙",
    "kf": "狂粉",
    "tc": "老汉推车",
    "sb": "鲨抱送葬",
    "av": "女优",
    "sp": "鲨炮",
    "dl": "多啦打人",
    "ssha": "鲨了你",
    "stun": "嗝",
    "stun1": "一口吞了你",
    "syao": "咬死你",
    "sy": "鲨鱼",
    "sz": "赞一下",
    "st": "踢你哦",
    "ss": "坑爹啊",
    "ri": "日一下",
    "zou": "揍你哦",
    "ada": "给爷死",
    "qx": "骑熊熊～",
    "tx": "踢熊熊～",
    "kg": "快滚～",
    "bb": "抱抱～",
    "qm": "骑马儿～",
    "jy": "监狱圈禁～",
    "dsb": "大傻逼啊～",
    "dsb1": "大傻逼～",
    "xf": "真下饭～",
    "dl2": "大佬！～",
    "love": "爱你！～",
    "cy": "大哥抽烟！～",
    "sn": "等我磨好刀！你没了！",
    "cb": "吃饱了！～",
    "wenh": "你什么意思？～",
    "hq": "真晦气！踩到屎了！～",
    "cs": "吃屎吧你！～",
    "bbt": "吃棒棒糖啦！～",
    "cg": "吃瓜瓜！～",
    "xhs": "看的什么小黄书？～",
    "cy2": "大哥抽烟！～",
    "diaoy": "姜太公钓鱼，愿者上钩！～",
    "shuy": "想你的液！～",
    "shuy2": "想你的液！～",
    "baib": "拜拜大佬！～",
    "daif": "起飞！！大佬带飞！～",
    "jtx": "举个头像",
    "rbq": "绒布球",
    "rrbq": "认做绒布球",
    "nc": "脑残"
```

```
,apt install yvlu eat bc base64 crazy4 dc dme epic google icp whois moyu netease sb unban pmcaptcha speed_test ip atadmins alicloud bingwall
```# 搭建开源的 Telegram 人形自走机器人

> 本教程基于 Ubuntu 20.04 系统，搭建 Pagermaid-Pyro ，其他系统请自行修改命令安装。理论上支持 AMD64 和 ARM 架构。
> GitHub 开源地址：https://github.com/TeamPGM/PagerMaid-Pyro
> GitLab 开源地址：https://gitlab.com/Xtao-Labs/PagerMaid-Pyro
> 官方网站：https://xtaolabs.com/
> 官方 Telegram 频道：@PagerMaid_Modify
>
> -------------------------

#### [[Telegram机器人(TGbot)交互申请指南](https://www.kejiwanjia.com/jiaocheng/zheteng/5132.html)](https://www.kejiwanjia.com/jiaocheng/zheteng/5132.html)

> ##### [**BOT_API_ID**、**BOT_API_HASH**获取](https://my.telegram.org/)



一键安装

```
wget https://cdn.staticaly.com/gh/TeamPGM/PagerMaid-Pyro/development/utils/install.sh -O install.sh&& chmod +x install.sh && bash install.sh
```

docker一键安装

```
wget https://raw.githubusercontent.com/TeamPGM/PagerMaid-Pyro/development/utils/docker.sh -O docker.sh && chmod +x docker.sh && bash docker.sh
```

> 按照本教程的步骤会将 Pagermaid-Pyro 安装至 /var/lib/pgp 目录下。
> 这样可以实现双版本同时运行，同时也可以在不同目录同时搭建以实现一机多账号，例如：
> /var/lib/pgp1, /var/lib/pgp2, …
>
> ~~都一键脚本了还要啥教程~~
>
> -------------------------



Docker 版手动部署可以看这篇文章：[[人形自走 BOT PagerMaid 在 ARM 平台的搭建](https://blog.ixiaocai.net/2022/05/28/PagerMaid-ARM-Docker.html)](https://blog.ixiaocai.net/2022/05/28/PagerMaid-ARM-Docker.html)
使用 Docker 版同样可以实现一机多账号，新建多个容器即可，这里不展开讲。

环境要求
Ubuntu>=16.04 / Debian>=9 (Debian 的操作与 Ubuntu 相似)
Python>=3.8
Python 版本查询：
Python3 -V
如版本低于 3.8 请自行搜索教程更新 Python 版本。



#### 手动安装

```
apt install -y sudo iptables vim
```



```
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
```



### 拉取项目

在拉取项目之前，首先更新 git ，否则之后可能出现无法更新的情况。

```
sudo apt install --upgrade git -y
```

拉取项目至 `/var/lib/pgp` 目录。

```
sudo -i
cd /var/lib && git clone https://github.com/TeamPGM/PagerMaid-Pyro.git pgp && cd pgp
```

### 安装软件包

首先更新 apt 包：

```
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip imagemagick libwebp-dev neofetch libzbar-dev libxml2-dev libxslt-dev tesseract-ocr tesseract-ocr-all -y
```

```
pip3 install -r requirements.txt
```

> 如果出现 `ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'requirements.txt'` 报错，请先检查当前目录是否为 `/var/lib/pgp` ，如果位于该目录仍然报错，请重新执行 **拉取项目** 步骤。
> 出现以下提示代表安装成功。



![img](https://static.collei.net/blog/images/p32_03.png)



### 修改配置文件

执行以下命令，将配置文件 `config.gen.yml` 复制一份并且命名为 `config.yml`

```
cp config.gen.yml config.yml
```

修改 `config.yml`

```
vim config.yml
```



- 生成后，只需要复制 api_id 和 api_hash 值并分别填入 api_key 和 api_hash ，编辑时请注意不要删掉引号。
  当然也可以使用部分程序的 API Key（公开的 API Key 可能会受到限制，导致无法登录，此时仍需自行申请 API 。）

- 公开的API（点击展开）



![img](https://static.collei.net/blog/images/p32_04.png)



按以上图片中格式填写即可。
关于日志及报错信息记录（非必须修改）：
[![img](https://static.collei.net/blog/images/p32_05.png)](https://static.collei.net/blog/images/p32_05.png)

```
log: "False"    # False 代表禁用，True 代表启用
log_chatid: "503691334"    # 这里填写记录用的群组或频道ID
```

`config.yml` 中其他字段无需修改，暂不做说明。

### 登录账号

运行以下命令：

```
python3 -m pagermaid
```

此步需要填入完整的电话号码（eg：+18888888888，需要带上国际区号）然后 Telegram 会向你的其他客户端发送验证码，少数用户会向手机号发送验证码，填入验证码后，回车，如有两步验证密码，则再输入两步验证密码即可。

```
Enter phone number or bot token:    #此处填入手机号
Is "+18888888888" correct? (y/N):    # 号码显示正确输入 y ,错误输入 n
The confirmation code has been sent via Telegram app
Enter confirmation code:    # 此处输入 Telegram APP 中收到的验证码
# 如果设置了两步验证，则会出现以下提示
The two-step verification is enabled and a password is required
Password hint: None
Enter password (empty to recover):    # 此处输入两步验证密码
```

![img](https://static.collei.net/blog/images/p32_08.png)



出现已启动提示，代表登录成功，此时可以去 Telegram 任意聊天发送 `,help` 进行测试。

![img](https://static.collei.net/blog/images/p32_09.png)

> 请注意保护好您已登录的 `pagermaid.session` （该文件在 Pagermaid 运行目录下）。此文件可以进行账号所有操作，请不要分享给他人使用。

![img](https://static.collei.net/blog/images/p32_10.png)

### 进程守护

首先按下 Ctrl 键和 C 键停止运行
然后输入以下命令：

```
cat <<'TEXT' > /etc/systemd/system/pgp.service
[Unit]
Description=PagerMaid-Pyro telegram utility daemon
After=network.target

[Install]
WantedBy=multi-user.target

[Service]
Type=simple
WorkingDirectory=/var/lib/pgp
ExecStart=/usr/bin/python3 -m pagermaid
Restart=always
TEXT
```



![img](https://static.collei.net/blog/images/p32_11.png)



设置完成后启动程序：

```
systemctl start pgp
```

设置为开机自启：

```
systemctl enable pgp
```

> **
> 至此 Pagermaid-Pyro 搭建完成，enjoy ~**



如需停止程序，使用以下命令即可：

```
systemctl stop pgp
```





## 插件安装

安装后只能使用自带功能，但 Pagermaid 支持通过插件扩充功能。

官方 GitHub 插件仓库：https://github.com/TeamPGM/PagerMaid_Plugins_Pyro
官方 GitLab 插件仓库：https://gitlab.com/Xtao-Labs/PagerMaid_Plugins_Pyro
**请选择 v2 分支，master 分支为 Pagermaid-Modify（旧版）的插件，二者插件不兼容。**



![img](https://static.collei.net/blog/images/p32_12.png)

如上图，插件名即为文件夹名称，在任意聊天中发送 `,apt install <插件名>` 即可安装。
如需安装第三方/自制插件，发送插件 Python 文件至任意聊天，然后回复该文件并发送 `,apt install` 即可安装。

![img](https://static.collei.net/blog/images/p32_13.png)



如安装插件后遇到插件加载失败的情况（如图所示），请按照以下步骤排除解决：
1.重新安装插件。
2.使用 `,restart` 命令或在终端中输入 `systemctl restart pgp` 使程序重启。
3.在任意对话中发送 `,sh rm -rf ./plugins/*` 删除全部插件，然后重新安装插件。
4.检查环境 Python 版本是否为 `Python 3.8+` 。
5.重新搭建 PagerMaid-Pyro 。
如仍然不能解决，请前往 [[PagerMaid Telegram 群组](https://t.me/PagerMaid_Pyro)](https://t.me/PagerMaid_Pyro) 反馈。



插件使用

```
-apt install 插件名 #安装插件
#插件安装也可以一次性多个，用空格隔开。
-apt install dme eat autochangename bc
-apt disabled 插件名 #禁用插件
-apt remove 插件名 #卸载插件
-update 插件名 #更新插件
-alias set 旧命令 新命令 #重定向原插件命令，例如-alias set dme d，以后就只需要-d执行，而不是-dme。
-speedtest #测试机器速度
-sysinfo #查看机器信息
-status #查看机器运行状态
-restart #重启人形bot
```

```
sendat 定时发送消息
pmcaptcha -  #私聊简单数学验证#默认开启主动对话加入白名单
yvlu 
eat 
lottery 举行单群抽奖活动
atadmins 一键 AT 本群管理员
getdel 获取当前群组的死号数
unban 解除封禁一位用户
listusernames 列出所有属于自己的公开群组/频道
jikipedia 小鸡词典，梗查询
crazy4 天天疯狂！随机输出KFC疯狂星期四文案
 dictionary 查询英语单词的意思
 da 删除群内所有消息
 rate 货币汇率查询
 Autochangename 适配新版emoji库 (#56)
 google 谷歌搜索
  stickertopic 将你回复的静态贴纸转换为图片
  pictosticker 将你回复的图片转换为贴纸
  set_status 快速设置大会员自定义 emoji 状态
  get_status 获取自己或者他人的大会员自定义 emoji 状态
  trace 根据用户或者关键词自动点赞消息 (Sourcery 
  clear_private_chat 通过指定关键词清除私聊
```

> 安装常用插件

```
,apt install sendat pmcaptcha yvlu eat lottery atadmins unban crazy4 da  rate  google set_status get_status dme speed_test
```

> 重定向插件命令

```
，alias set dme d
，alias set atadmins a
，alias set speedtest s
```

> eat 插件包

```
，eat /https://raw.githubusercontent.com/lowking/PagerMaid_Plugins/modify/eat/config.json
```

> eat玩法

```
"tui": "tuì～",
    "jm": "揪咪～",
    "jgg": "举高高",
    "ez": "儿贼～",
    "sh": "鲨画",
    "sa": "啊～",
    "xchi": "小熊吃饼干",
    "qv": "去你的",
    "xkl": "小恐龙",
    "kf": "狂粉",
    "tc": "老汉推车",
    "sb": "鲨抱送葬",
    "av": "女优",
    "sp": "鲨炮",
    "dl": "多啦打人",
    "ssha": "鲨了你",
    "stun": "嗝",
    "stun1": "一口吞了你",
    "syao": "咬死你",
    "sy": "鲨鱼",
    "sz": "赞一下",
    "st": "踢你哦",
    "ss": "坑爹啊",
    "ri": "日一下",
    "zou": "揍你哦",
    "ada": "给爷死",
    "qx": "骑熊熊～",
    "tx": "踢熊熊～",
    "kg": "快滚～",
    "bb": "抱抱～",
    "qm": "骑马儿～",
    "jy": "监狱圈禁～",
    "dsb": "大傻逼啊～",
    "dsb1": "大傻逼～",
    "xf": "真下饭～",
    "dl2": "大佬！～",
    "love": "爱你！～",
    "cy": "大哥抽烟！～",
    "sn": "等我磨好刀！你没了！",
    "cb": "吃饱了！～",
    "wenh": "你什么意思？～",
    "hq": "真晦气！踩到屎了！～",
    "cs": "吃屎吧你！～",
    "bbt": "吃棒棒糖啦！～",
    "cg": "吃瓜瓜！～",
    "xhs": "看的什么小黄书？～",
    "cy2": "大哥抽烟！～",
    "diaoy": "姜太公钓鱼，愿者上钩！～",
    "shuy": "想你的液！～",
    "shuy2": "想你的液！～",
    "baib": "拜拜大佬！～",
    "daif": "起飞！！大佬带飞！～",
    "jtx": "举个头像",
    "rbq": "绒布球",
    "rrbq": "认做绒布球",
    "nc": "脑残"
```

```
,apt install yvlu eat bc base64 crazy4 dc dme epic google icp whois moyu netease sb unban pmcaptcha speed_test ip atadmins alicloud bingwall
```