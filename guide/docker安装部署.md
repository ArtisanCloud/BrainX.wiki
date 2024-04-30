# Docker部署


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

```

### 修改数据库配置信息
```
> cp backend/.env.example ./backend/.env

> vi ./backend/.env

# 正常数据库配置信息，修改你需要重新设置的数据库信息
# 容器访问，可以直接用postgres:5432请求
DATABASE_URL=postgresql+asyncpg://brainx:brainxpwd@postgres:5432/brain_x

```

```

# 使用了alembic组件，在migrate的数据库配置
> cp backend/alembic.ini.example ./backend/alembic.ini

> vi ./backend/alembic.ini

# 和env里保持一致
DATABASE_URL=postgresql+asyncpg://brainx:brainxpwd@postgres:5432/brain_x

```


使用docker-compose启动docker镜像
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
docker save -o brainx-backend-app.tar artisan-cloud/brainx-backend-app:0.0.1
docker save -o brainx-frontend-app.tar artisan-cloud/brainx-frontend-app:0.0.1
docker save -o brainx-gateway-app.tar artisan-cloud/brainx-gateway-app:0.0.1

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

可以继续走上面docker启动包流程