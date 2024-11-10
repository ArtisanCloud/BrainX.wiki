# Docker部署

# 请确保你的服务器能够访问到Docker服务器，否则后面的流程走不通

## 私有化Docker服务器
https://lework.github.io/2020/06/11/workers/
使用 Cloudflare Workers 加速镜像下载

https://github.com/cmliu/CF-Workers-docker.io 这是github源码

https://www.cnblogs.com/KubeExplorer/p/18264358 这是教程



## 安装Docker

```bash
sudo apt install docker.io docker-compose

agisvr:~/workspace$ docker --version 
Docker version 24.0.7, build 24.0.7-0ubuntu2~20.04.1
agisvr:~/workspace$ docker-compose --version
docker-compose version 1.25.0, build unknown

```

## 手动安装docker-compose
```bash
# 如果docker-compose 版本低了
# 可以删除低版本
sudo apt-get remove docker-compose

# 手动安装
# 获取最新的版本号并将其赋值给 DOCKER_COMPOSE_VERSION 环境变量：

DOCKER_COMPOSE_VERSION=$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep 'tag_name' | cut -d\" -f4)

# 下载最新版本的 docker-compose 二进制文件：
sudo curl -L "https://github.com/docker/compose/releases/download/$DOCKER_COMPOSE_VERSION/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 设置执行权限：
sudo chmod +x /usr/local/bin/docker-compose

# 验证安装：
docker-compose --version
> Docker Compose version v2.28.1

```

## 检查docker是否启动

```bash

sudo systemctl status docker

# 如果未启动，启动docker 服务
sudo systemctl start docker

```

步骤 1：创建 Docker 组（如果尚未存在）
首先，检查系统是否已有 Docker 组，如果没有，则创建一个。

```bash
sudo groupadd docker
```

步骤 2：将用户添加到 Docker 组
将当前用户添加到 Docker 组中。请替换 yourusername 为你的用户名，通常是执行以下命令的用户。

```bash
sudo usermod -aG docker $USER
```

步骤 3：重新登录
用户需要重新登录以使更改生效。你可以注销并重新登录，或者使用以下命令重新加载组成员身份：

```bash
newgrp docker
```

步骤 4：验证权限
再次检查 Docker 版本，确保权限问题已经解决。

```bash
docker version
```





## [选项] 如果是linux系统
[建议先独立创建一个用户](https://github.com/ArtisanCloud/BrainX/wiki/服务器Ubuntu环境安装)，比如brainx


```bash
#查看系统是什么架构
uname -m
```

## docker启动包

```shell
git clone git@github.com:ReDeployment/BrainXDocker.git

cd BrainXDocker
cp .env.example .env

```

### 修改docker环境变量参数
```
# 这里可以不用改，或者用最新的商业版本/自己的打包镜像
DOCKER_IMAGE_VERSION=0.0.1
DOCKER_IMAGE_BACKEND_NAME=artisan-cloud/brainx-backend-app
DOCKER_IMAGE_FRONTEND_NAME=artisan-cloud/brainx-frontend-app
DOCKER_IMAGE_GATEWAY_NAME=artisan-cloud/brainx-gateway-app

# 工具的版本
PYTHON_VERSION=3.12.2-slim
POETRY_VERSION=1.8.2

# 按照实际的环境，设置你的应用端口
DATABSE_PORT=5432
BACKEND_PORT=8000
FRONTEND_PORT=3000
GATEWAY_PORT=8080

# ollama的端口
OLLAMA_PORT_1=11434
OLLAMA_DATA_1=docker-data/ollama_data_1
OLLAMA_PORT_2=11435
OLLAMA_DATA_2=docker-data/ollama_data_2

# 系统cache目录
CACHE_FOLDER='~/.cache/'
# 自建model目录，用于模型下载后，放入自定义模型管理目录
# 如果backend里的.env，设置的相关模型保持默认的存储位置，那么这里可以忽略。
MODEL_FOLDER='~/brainx/model/'

```

### 修改数据库配置信息
```
> cp backend/config.example.yaml ./backend/config.yaml

> vi ./backend/config.yaml

# 正常数据库配置信息，修改你需要重新设置的数据库信息
# 容器访问，可以直接用postgres:5432请求
database
    url: postgresql+asyncpg://brainx:brainxpwd@postgres:5432/brain_x

```

```

# 使用了alembic组件，在migrate的数据库配置
> cp backend/alembic.ini.example ./backend/alembic.ini

> vi ./backend/alembic.ini

# 和env里保持一致
DATABASE_URL=postgresql+asyncpg://brainx:brainxpwd@postgres:5432/brain_x

```

### 前端项目的配置
```
cp frontend/env.example frontend/env.production.docker 

vi frontend/env.production.docker 
> NEXT_PUBLIC_FRONTEND_URL=http://101.35.112.159:8001
> NEXT_PUBLIC_BACKEND_URL=http://101.35.113.169:3001

修改服务器前端地址，FRONTEND是前端资源地址，是后台服务的地址


```


Docker镜像编译
```
docker-compose build --no-cache

```

使用docker-compose启动docker镜像

先要确认.env文件中的DOCKER_IMAGE_VERSION=0.0.1,版本号是你需要运行的版本号，0.0.1可以按照你自己的格式来修改。

```
# 启动所有镜像
docker-compose up -d

# 单独启动镜像
docker-compose up backend -d
docker-compose up frontend -d
docker-compose up gateway -d

```



# 二次开发的项目，生成自己的镜像

## Makefile 编译镜像

在你本地的项目中，如果你是用mac或者windows，执行如下命令：

```
# 进入你的二开项目路径
cd /BrainX

# 确保你的虚拟环境，是和你开发的环境下，比如brainx
conda activate brainx

# 编译所有镜像
make docker-buildx

# 你也可以一个一个编译镜像
make docker-buildx-backend
make docker-buildx-frontend
make docker-buildx-gateway

```

查看编译后的镜像列表

```
❯ docker images
REPOSITORY                         TAG           IMAGE ID       CREATED       SIZE
artisan-cloud/brainx-backend-app   0.0.1         12cf4417f8b6   2 hours ago   5.14GB
artisan-cloud/brainx-gateway-app   0.0.1         ddefef84a060   4 hours ago   187MB

```

如果你要有自己的docker hub，直接push上去
```
docker login

docker push artisan-cloud/brainx-backend-app:0.0.1
docker push artisan-cloud/brainx-frontend-app:0.0.1
docker push artisan-cloud/brainx-gateway-app:0.0.1

```

远程服务器拉取
```
docker pull artisan-cloud/brainx-backend-app:0.0.1
docker pull artisan-cloud/brainx-frontend-app:0.0.1
docker pull artisan-cloud/brainx-gateway-app:0.0.1

```



如果你是手动上传，需要先将本地的镜像打包
```
docker save -o brainx-backend-app.tar artisan-cloud/brainx-backend-app:0.0.x
docker save -o brainx-frontend-app.tar artisan-cloud/brainx-frontend-app:0.0.x
docker save -o brainx-gateway-app.tar artisan-cloud/brainx-gateway-app:0.0.x

ls 
brainx-backend-app.tar brainx-frontend-app.tar brainx-gateway-app.tar

```
然后把backend 上传到服务器

```
# 远程服务器上加载镜像

docker load -i brainx-backend-app.tar
docker load -i brainx-frontend-app.tar
docker load -i brainx-gateway-app.tar


```

这时候你就可以看到
```
# docker images
REPOSITORY                          TAG           IMAGE ID       CREATED        SIZE
artisan-cloud/brainx-backend-app    0.0.1         12cf4417f8b6   2 hours ago    5.14GB
artisan-cloud/brainx-frontend-app   0.0.1         48b093660e9b   22 hours ago   1.98GB
artisan-cloud/brainx-gateway-app   0.0.1         3b0936zfe9b   22 hours ago   1.2GB

```

如果你要删除镜像
```
 docker rmi 12cf4417f8b6 48b093660e9b 3b0936zfe9b
 
```

可以继续走上面docker启动包流程