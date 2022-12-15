


```php
# 从软件源同步最新的软件信息并缓存到本地 
apt update 
# 安装指定的包，并同时安装其依赖的其他包。 
apt install [package] 
# 更新软件版本 
apt upgrade 
# 查找软件，没有添加参数就是展示所有的软件包，加关键字就是搜索指定的包 
apt list zlib* 
# 列出已经安装的软件版本 
apt list --installed 
# 关键字搜索软件的名称和描述 
apt search zlib* 
# 卸载包，但是配置文件还是会保存着 
apt remove [package] 
# 卸载包，并删除配置文件 
apt purge [package] 
# 卸载因安装软件自动安装的依赖 
apt autoremove 
# 删除所有已下载的软件包 
apt clean 
# 类似clean，但删除的是过期的包（即已不能下载或者是无用的包） 
apt autoclean 
```

