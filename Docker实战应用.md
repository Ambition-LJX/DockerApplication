# 1.Docker安装

## 1.1 Linux系统安装

### **1. 下载脚本**

```
$ curl -fsSL https://get.docker.com -o install-docker.sh
```

### **2. 验证脚本内容**

```
$ cat install-docker.sh
```

### **3. 以** `--dry-run` **模式运行脚本（验证执行步骤）**

```
$ sh install-docker.sh --dry-run
```

### **4. 以 root 权限或** `sudo` **执行安装**

```
$ sudo sh install-docker.sh
```

## 1.2 Windows系统安装

![image-20260618164849929](C:\Users\11397\AppData\Roaming\Typora\typora-user-images\image-20260618164849929.png)

打开 虚拟机平台和适用于Linux的windows子系统

cmd 右键管理员身份运行

wsl --set-default-version 2
wsl --update --web-download

# 2.Docker相关命令

docker pull docker.n8n.io/n8nio/n8n     下载一个开源的AI工作流工具n8n

Linux配置镜像站

sudo vi /etc/docker/daemo.json

复制一下的内容

```json
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io",
        "https://docker.1panel.live",
        "https://hub.rat.dev"
    ]
}
```

esc   :wq！

sudo service docker restart

sudo docker pull nginx

列出所有下载过的Docker镜像：  sudo docker images

删除镜像： sudo docker rmi 镜像ID或名字

拉取特定CPU架构的镜像： docker pull --platform=xxxxxx nginx

使用docker启动容器: sudo docker run nginx

查看进程状态：sudo docker ps

分离运行避免端口占用： sudo docker run -d nginx

宿主机和容器端口号映射：docker run -p 80:80 镜像的名字 例如nginx

挂载卷宿主机目录映射： docker run -v 宿主机目录:容器镜像目录  镜像名字

命名卷挂载： docker volume create 命名卷的名字

查看挂载卷： docker volume inspect 命名卷的名字

删除容器： docker rm -f 容器ID

列出所有创建的卷： docker volume list

删除指定的卷： docker volume rm 卷

删除所有没有任何容器在使用的卷：docker volume prune -a

自定义容器名字： docker run -d --namef 修改后的名字 要修改的名字

临时调试一个容器： docker run -it --rm alpine

只要容器停止了就会立即重启：docker run -d --restart always nginx

手动重启的容器就不会重启了： docker run -d --restart unless-stopped nginx

# 3.Dockerfile

创建Dockerfile文件 

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 8000

CMD ["python3","main.py"] 或者 ENTERPOINT ["python3","main.py"]
```

在当前目录执行构建镜像命令：

docker build -t docker_test .

基于镜像创建容器：

docker run -d - p 8000:8000 docker_test

将镜像上传到dockerhub上(先创建)：
docker build - t 用户名/docker_test .

docker push 用户名/docker_test

# 4.Docker网络

创建子网 同一个子网的容器可以通过名字进行访问

docker network create network1

sudo docker run -d \

![image-20260618181025684](C:\Users\11397\AppData\Roaming\Typora\typora-user-images\image-20260618181025684.png)

![image-20260618181057630](C:\Users\11397\AppData\Roaming\Typora\typora-user-images\image-20260618181057630.png)

![image-20260618181106289](C:\Users\11397\AppData\Roaming\Typora\typora-user-images\image-20260618181106289.png)

## Host模式

sudo docker run -d --network host nginx

apt update

apt install iproute2

ip addr show

查看网络模式

docker network list

# 5.DockerCompose

![image-20260618181714611](C:\Users\11397\AppData\Roaming\Typora\typora-user-images\image-20260618181714611.png)

vi docker-compose.yaml

启动文件中的所有的容器： sudo docker compose up -d   

停止和删除文件中的所有的容器： sudo docker compose down 

停止文件中的所有的容器： sudo docker compose stop

启动文件中的所有的容器： sudo docker compose start

修改文件名： mv docker-compose.yaml test.yaml

启动： sudo docker compose -f test.yaml up -d

# 6.总结

### **🐳 Docker 常用命令速查表**

#### **1. 镜像加速配置 (Linux)**

在国内使用 Docker 时，配置镜像源可以显著提升下载速度。

**修改配置文件：**

```
sudo vi /etc/docker/daemon.json
```

**配置内容（复制以下内容）：**

```
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io",
        "https://docker.1panel.live",
        "https://hub.rat.dev"
    ]
}
```

**重启服务生效：**

```
sudo service docker restart
```

#### **2. 镜像管理 (Images)**

| 功能             | 命令                                  | 说明                 |
| :--------------- | :------------------------------------ | :------------------- |
| **拉取镜像**     | `docker pull nginx`                   | 下载镜像             |
| **拉取特定架构** | `docker pull --platform=xxxx nginx`   | 指定 CPU 架构拉取    |
| **拉取特定镜像** | `docker pull docker.n8n.io/n8nio/n8n` | 下载 n8n 工作流工具  |
| **列出镜像**     | `docker images`                       | 查看本地所有镜像     |
| **删除镜像**     | `docker rmi <镜像ID或名字>`           | 删除指定镜像         |
| **构建镜像**     | `docker build -t docker_test .`       | 基于 Dockerfile 构建 |
| **推送镜像**     | `docker push <用户名>/docker_test`    | 上传到 DockerHub     |

#### **3. 容器管理 (Containers)**

| 功能             | 命令                                           | 说明                       |
| :--------------- | :--------------------------------------------- | :------------------------- |
| **启动容器**     | `docker run nginx`                             | 前台启动                   |
| **后台启动**     | `docker run -d nginx`                          | 分离模式运行，避免占用终端 |
| **端口映射**     | `docker run -p 80:80 nginx`                    | 宿主机端口:容器端口        |
| **目录挂载**     | `docker run -v /宿主机目录:/容器目录 nginx`    | 数据持久化                 |
| **命名卷挂载**   | `docker run -v 卷名:/容器目录 nginx`           | 使用 Docker 管理的卷       |
| **指定名称**     | `docker run -d --name 自定义名字 nginx`        | 给容器起个好记的名字       |
| **自动重启**     | `docker run -d --restart always nginx`         | 容器停止后立即重启         |
| **除非手动停止** | `docker run -d --restart unless-stopped nginx` | 手动停止后不再自动重启     |
| **临时调试**     | `docker run -it --rm alpine`                   | 退出即删除，适合临时测试   |
| **查看进程**     | `docker ps`                                    | 查看正在运行的容器         |
| **删除容器**     | `docker rm -f <容器ID>`                        | 强制删除指定容器           |

#### **4. 数据卷管理 (Volumes)**

| 功能         | 命令                           | 说明                 |
| :----------- | :----------------------------- | :------------------- |
| **创建卷**   | `docker volume create <卷名>`  | 创建一个命名卷       |
| **查看卷**   | `docker volume ls`             | 列出所有卷           |
| **查看详情** | `docker volume inspect <卷名>` | 查看卷的具体信息     |
| **删除卷**   | `docker volume rm <卷名>`      | 删除指定卷           |
| **清理卷**   | `docker volume prune -a`       | 删除所有未被使用的卷 |

#### **5. Dockerfile 构建**

**示例 Dockerfile 内容：**

```
FROM python:3.13-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 8000

# 注意：CMD 和 ENTRYPOINT 二选一，或者配合使用
CMD ["python3", "main.py"] 
```

**构建与运行：**

```
# 1. 构建镜像
docker build -t docker_test .

# 2. 运行容器
docker run -d -p 8000:8000 docker_test
```

#### **6. 网络管理 (Network)**

| 功能         | 命令                                 | 说明                             |
| :----------- | :----------------------------------- | :------------------------------- |
| **创建网络** | `docker network create network1`     | 创建子网，同网容器可通过名字互访 |
| **Host模式** | `docker run -d --network host nginx` | 使用宿主机网络模式               |
| **查看网络** | `docker network ls`                  | 列出网络列表                     |

------

#### **7. Docker Compose**

> **注意**：新版 Docker 命令为 `docker compose` (无中划线)，旧版为 `docker-compose`。

| 功能           | 命令                                | 说明                 |
| :------------- | :---------------------------------- | :------------------- |
| **启动**       | `docker compose up -d`              | 启动所有服务         |
| **停止并删除** | `docker compose down`               | 停止并移除容器       |
| **仅停止**     | `docker compose stop`               | 停止容器但不删除     |
| **仅启动**     | `docker compose start`              | 启动已停止的容器     |
| **指定文件**   | `docker compose -f test.yaml up -d` | 使用非默认文件名启动 |