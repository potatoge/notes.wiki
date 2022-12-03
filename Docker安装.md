Docker安装指南

***

### 准备工作

#### 更新包、安装组件

```
apt update -y 
```

```
apt install wget curl sudo vim git socat lsof ufw -y
```

#### 设置SWAP可以用脚本:

```javascript
wget -O box.sh https://raw.githubusercontent.com/BlueSkyXN/SKY-BOX/main/box.sh && chmod +x box.sh && clear && ./box.sh
```

### BBR

```bash
wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
```



***

### 非大陆服务器Docker安装

```javascript
wget -qO- get.docker.com | bash
```

```javascript
docker -v  #查看docker版本
```

```javascript
systemctl enable docker  # 设置开机自动启动
```

修改Docker配置（可选）（来自烧饼博客）

以下配置会增加一段自定义内网 IPv6 地址，开启容器的 IPv6 功能，以及限制日志文件大小，防止 Docker 日志塞满硬盘（泪的教训）：

```javascript
cat > /etc/docker/daemon.json <<EOF
{
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "20m",
        "max-file": "3"
    },
    "ipv6": true,
    "fixed-cidr-v6": "fd00:dead:beef:c0::/80",
    "experimental":true,
    "ip6tables":true
}
EOF
```

然后重启 Docker 服务

```javascript
systemctl restart docker
```

***



### 非大陆服务器Docker-compose安装

```javascript
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

```javascript
sudo chmod +x /usr/local/bin/docker-compose
```

```javascript
docker-compose --version  #查看docker-compose版本
```



***

### Nginx 代理管理器

创建一下安装的目录：

```javascript
sudo -i

mkdir -p /root/data/docker_data/npm

cd /root/data/docker_data/npm

vim docker-compose.yaml
```



[[Nginx Proxy Manager](https://nginxproxymanager.com/)](https://nginxproxymanager.com/)

```javascript
version: '3'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

```javascript
docker-compose up -d   ##通过运行调出你的堆栈
```

[http://127.0.0.1:81/](http://127.0.0.1:81/)

> 默认管理员用户：
>
> ```text
> Email:    admin@example.com
> Password: changeme
> ```





***

## 安装halo

```javascript
mkdir -p /root/data/docker_data/halo && cd /root/data/docker_data/halo
```

```
vim docker-compose.yaml
```



```javascript
version: "3"

services:
  halo_server:
    image: halohub/halo:1.6.0
    container_name: halo_server
    restart: on-failure:3
    depends_on:
      - halo_mysql
    networks:
      halo_network:
    volumes:
      - ./:/root/.halo
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "8090:8090"
    environment:
      - SERVER_PORT=8090
      - SPRING_DATASOURCE_DRIVER_CLASS_NAME=com.mysql.cj.jdbc.Driver
      - SPRING_DATASOURCE_URL=jdbc:mysql://halo_mysql:3306/halodb?characterEncoding=utf8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=o#dayzhu53542306
      - HALO_ADMIN_PATH=admin
      - HALO_CACHE=memory

  halo_mysql:
    image: mysql:8.0.27
    container_name: halo_mysql
    restart: on-failure:3
    networks:
      halo_network:
    command: --default-authentication-plugin=mysql_native_password
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_general_ci
      --explicit_defaults_for_timestamp=true
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ./mysql:/var/lib/mysql
      - ./mysqlBackup:/data/mysqlBackup
    ports:
      - "3306:3306"
    environment:
      # 请修改此密码，并对应修改上方 Halo 服务的 SPRING_DATASOURCE_PASSWORD 变量值
      - MYSQL_ROOT_PASSWORD=o#dayzhu53542306
      - MYSQL_DATABASE=halodb

networks:
  halo_network:
```

#### 启动 Halo 服务

```
docker-compose up -d
```

打开 `http://ip:端口号` 即可看到安装引导界面。

> - 提示
>
> 如果需要配置域名访问，建议先配置好反向代理以及域名解析再进行初始化。如果通过 `http://ip:端口号` 的形式无法访问，请到服务器厂商后台将运行的端口号添加到安全组，如果服务器使用了 Linux 面板，请检查此 Linux 面板是否有还有安全组配置，需要同样将端口号添加到安全组。
>
> ```bash
> ip addr show docker0     #查看docker容器IP
> ```
>
> 

***



## 安装wordpress

```javascript
mkdir -p /root/data/docker_data/wordpress && cd /root/data/docker_data/wordpress
```

```javascript
version: "3"
services:

   db:
     image: mysql:8.0
     command:
      - --default_authentication_plugin=mysql_native_password
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci     
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: dayzhu53542306
       MYSQL_DATABASE: wordpress
       MYSQL_USER: dayzhu
       MYSQL_PASSWORD: dayzhu53542306

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: dayzhu
       WORDPRESS_DB_PASSWORD: dayzhu53542306
volumes:
  db_data:
```



> halo yaml配置文件

创建 Halo + MySQL 的实例：

```javascript
version: "3"

services:
  halo_server:
    image: halohub/halo:1.6.0
    container_name: halo_server
    restart: on-failure:3
    depends_on:
      - halo_mysql
    networks:
      halo_network:
    volumes:
      - ./:/root/.halo
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "8090:8090"
    environment:
      - SERVER_PORT=8090
      - SPRING_DATASOURCE_DRIVER_CLASS_NAME=com.mysql.cj.jdbc.Driver
      - SPRING_DATASOURCE_URL=jdbc:mysql://halo_mysql:3306/halodb?characterEncoding=utf8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=o#DwN&JSa56
      - HALO_ADMIN_PATH=admin
      - HALO_CACHE=memory

  halo_mysql:
    image: mysql:8.0.27
    container_name: halo_mysql
    restart: on-failure:3
    networks:
      halo_network:
    command: --default-authentication-plugin=mysql_native_password
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_general_ci
      --explicit_defaults_for_timestamp=true
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ./mysql:/var/lib/mysql
      - ./mysqlBackup:/data/mysqlBackup
    ports:
      - "3306:3306"
    environment:
      # 请修改此密码，并对应修改上方 Halo 服务的 SPRING_DATASOURCE_PASSWORD 变量值
      - MYSQL_ROOT_PASSWORD=o#DwN&JSa56
      - MYSQL_DATABASE=halodb

networks:
  halo_network:
```



***



***2\***|***0\*****容器相关命令**

　　

***2\***|***1\*****查看容器**

　　

　　查看正在运行的容器。



```
[root@localhost ~]# docker ps
CONTAINER ID        IMAGE        COMMAND        CREATED        STATUS        PORTS        NAMES
```

- `CONTAINER ID`：容器 ID
- `IMAGE`：所属镜像
- `COMMAND`：
- `CREATED`：创建时间
- `STATUS`：容器状态
- `PORTS`：端口
- `NAMES`：容器名称

　　

　　查看停止的容器。



```
docker ps -f status=exited
```

　　

　　查看所有容器（包括运行和停止）。



```
docker ps -a
```

　　

　　查看最后一次运行的容器。



```
docker ps -l
```

　　

***2\***|***2\*****创建与启动容器**

　　



```
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

- `-i`：表示运行容器；
- `-t`：表示容器启动后会进入其命令行。加入这两个参数后，容器创建就能登录进去。即分配一个伪终端；
- `--name`：为创建的容器命名；
- `-v`：表示目录映射关系（前者是宿主机目录，后者是映射到宿主机上的目录），可以使用多个 -v 做多个目录或文件映射。注意：最好做目录映射，在宿主机上做修改，然后共享到容器上；
- `-d`：在 run 后面加上 -d 参数，则会创建一个守护式容器在后台运行（这样创建容器后不会自动登录容器，如果只加 -i -t 两个参数，创建容器后就会自动进容器里）；
- `-p`：表示端口映射，前者是宿主机端口，后者是容器内的映射端口。可以使用多个 -p 做多个端口映射。
- `-P`：随机使用宿主机的可用端口与容器内暴露的端口映射。

　　

**创建并进入容器**

　　

　　下面这行命令的意思就是通过镜像 AA 创建一个容器 BB，运行容器并进入容器的 `/bin/bash`。



```
docker run -it --name 容器名称 镜像名称:标签 /bin/bash
```

> 注意：Docker 容器运行必须有一个前台进程， 如果没有前台进程执行，容器认为是空闲状态，就会自动退出。

　　

**退出当前容器**



```
exit
```

　　

**守护式方式创建容器**

　　



```
docker run -di --name 容器名称 镜像名称:标签
```

　　

**登录守护式容器方式**



```
docker exec -it 容器名称|容器ID /bin/bash
```

　　

***2\***|***3\*****停止与启动容器**

　　



```
# 停止容器
docker stop 容器名称|容器ID
# 启动容器
docker start 容器名称|容器ID
```

　　

***2\***|***4\*****文件拷贝**

　　

　　如果我们需要将文件拷贝到容器内可以使用 cp 命令。



```
docker cp 需要拷贝的文件或目录 容器名称:容器目录
```

　　也可以将文件从容器内拷贝出来。



```
docker cp 容器名称:容器目录 需要拷贝的文件或目录
```

　　

***2\***|***5\*****目录挂载（容器数据卷操作）**

　　

　　我们可以在创建容器的时候，将宿主机的目录与容器内的目录进行映射，这样我们就可以通过修改宿主机某个目录的文件从而去影响容器，而且这个操作是双向绑定的，也就是说容器内的操作也会影响到宿主机，实现备份功能。

　　但是容器被删除的时候，宿主机的内容并不会被删除，因为底层是通过拷贝实现的。如果多个容器挂载同一个目录，其中一个容器被删除，其他容器的内容也不会受到影响，同理，底层是拷贝实现的。

　　但是容器被删除的时候，宿主机的内容并不会被删除。如果多个容器挂载同一个目录，其中一个容器被删除，其他容器的内容也不会受到影响。

> 　　　　容器与宿主机之间的数据卷属于引用的关系，数据卷是从外界挂载到容器内部中的，所以可以脱离容器的生命周期而独立存在，正是由于数据卷的生命周期并不等同于容器的生命周期，在容器退出或者删除以后，数据卷仍然不会受到影响，数据卷的生命周期会一直持续到没有容器使用它为止。

　　创建容器添加 `-v` 参数，格式为`宿主机目录:容器目录`，例如：



```
docker run -di -v /mydata/docker_centos/data:/usr/local/data --name centos7-01 centos:7
# 多目录挂载
docker run -di -v /宿主机目录:/容器目录 -v /宿主机目录2:/容器目录2 镜像名
```

> 目录挂载操作可能会出现权限不足的提示。这是因为 CentOS7 中的安全模块 SELinux 把权限禁掉了，在 docker run 时通过 `--privileged=true` 给该容器加权限来解决挂载的目录没有权限的问题。

　　

**匿名挂载**

　　

　　匿名挂载只需要写容器目录即可，容器外对应的目录会在 `/var/lib/docker/volume` 中生成。



```
# 匿名挂载
docker run -di -v /usr/local/data --name centos7-02 centos:7
# 查看 volume 数据卷信息
docker volume ls
```

[![img](https://mrhelloworld.com/resources/articles/docker/image-20200813201808718.png)](https://mrhelloworld.com/resources/articles/docker/image-20200813201808718.png)

　　

**具名挂载**

　　

　　具名挂载就是给数据卷起了个名字，容器外对应的目录会在 `/var/lib/docker/volume` 中生成。



```
# 匿名挂载
docker run -di -v docker_centos_data:/usr/local/data --name centos7-03 centos:7
# 查看 volume 数据卷信息
docker volume ls
```

[![img](https://mrhelloworld.com/resources/articles/docker/image-20200813202118346.png)](https://mrhelloworld.com/resources/articles/docker/image-20200813202118346.png)

　　

**指定目录挂载**

　　

　　一开始给大家讲解的方式就属于指定目录挂载，这种方式的挂载不会在 `/var/lib/docker/volume` 目录生成内容。



```
docker run -di -v /mydata/docker_centos/data:/usr/local/data --name centos7-01 centos:7
# 多目录挂载
docker run -di -v /宿主机目录:/容器目录 -v /宿主机目录2:/容器目录2 镜像名
```

　　

**查看目录挂载关系**

　　

　　通过 `docker volume inspect 数据卷名称` 可以查看该数据卷对应宿主机的目录地址。



```
[root@localhost ~]# docker volume inspect docker_centos_data
[
    {
        "CreatedAt": "2020-08-13T20:19:51+08:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/docker_centos_data/_data",
        "Name": "docker_centos_data",
        "Options": null,
        "Scope": "local"
    }
]
```

　　

　　通过 `docker inspect 容器ID或名称` ，在返回的 JSON 节点中找到 `Mounts`，可以查看详细的数据挂载信息。

[![img](https://mrhelloworld.com/resources/articles/docker/image-20200813203856160.png)](https://mrhelloworld.com/resources/articles/docker/image-20200813203856160.png)

　　

**只读/读写**

　　



```
# 只读。只能通过修改宿主机内容实现对容器的数据管理。
docker run -it -v /宿主机目录:/容器目录:ro 镜像名
# 读写，默认。宿主机和容器可以双向操作数据。
docker run -it -v /宿主机目录:/容器目录:rw 镜像名
```

　　

**volumes-from（继承）**

　　



```
# 容器 centos7-01 指定目录挂载
docker run -di -v /mydata/docker_centos/data:/usr/local/data --name centos7-01 centos:7
# 容器 centos7-04 和 centos7-05 相当于继承 centos7-01 容器的挂载目录
docker run -di --volumes-from centos7-01 --name centos7-04 centos:7
docker run -di --volumes-from centos7-01 --name centos7-05 centos:7
```

　　

***2\***|***6\*****查看容器 IP 地址**

　　

　　我们可以通过以下命令查看容器的元信息。



```
docker inspect 容器名称|容器ID
```

　　也可以直接执行下面的命令直接输出 IP 地址。



```
docker inspect --format='{{.NetworkSettings.IPAddress}}' 容器名称|容器ID
```

　　

***2\***|***7\*****删除容器**

　　



```
# 删除指定容器
docker rm 容器名称|容器ID
# 删除多个容器
docker rm 容器名称|容器ID 容器名称|容器ID
```

> 常用命令的练习就到这里，下文我们来一些简单的应用部署练习，加强 Docker 命令的使用。