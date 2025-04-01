# 开发部署，安装的 Python 环境

## 下载项目

```
如果你的git已经配置了密钥，直接用ssh地址
git clone git@github.com:ArtisanCloud/BrainX.git

或者你可以用git https下载
git clone https://github.com/ArtisanCloud/BrainX.git

```

## 进入后端路径

```

cd BrainX/backend

```

## Conda 环境安装

### Mac 安装

```
# 直接homebrew
brew install conda

conda env list
# conda environments:
#
base                  *  ~/miniconda3

```

下一步

```
# 创建一个新的env, 并且安装python版本
conda create -n brainx python==3.12.1

# 激活环境
conda activate brainx

#查看python版本
python --version
Python 3.12.1

```

## Poetry 项目包版本管理

基于当前 conda 的 env，我们可以用 poetry 来操作依赖包

```shell
# 然后基于当前激活的conda env，安装poetry
pip install poetry==1.8.2

# 确保poetry可以被shell环境识别
which poetry
~/miniconda3/envs/brainx/bin/poetry

# 安装依赖包
poetry install

# 激活 Virtual Environment
poetry shell

# 如果网络有问题，你需要用点发自下载安装包


```

```json

# 复制etc/config.example.yaml 成 etc/config.yaml
> cp etc/config.example.yaml etc/config.yaml

# 复制etc/alembic.example.ini 成 etc/alembic.ini
> cp etc/alembic.example.ini etc/alembic.ini
```

请对照核心的几个配置

```json
{
server:
  project_name: "BrainX"

database:
  dsn: "postgresql+asyncpg://user:pass@127.0.0.1:5432/brain_x"
  db_schema: "brainx"

agent:
  framework_driver: langchain
  vdb: pgvector
  vector_store_table_name: "langchain_pg_embedding"
  vector_store_collection: "rag_embeddings"
  pgvector:
    url: "postgresql+psycopg://user:pass@127.0.0.1:5432/brain_x"
    use_jsonb: True

cache:
  redis:
  url: redis://localhost:6379/0

storage:
  driver: "minio"
  host: "http://127.0.0.1:9001"
  minio:
    endpoint: "127.0.0.1:9001"
    access_key: "IKTaHC6Hm5oWcfbUmbze"
    secret_key: "HUcWip7CPNvcjWVuWi"
    use_ssl: False
    region: 'AsiaShanghai'
    bucket_name: 'bucket.brainx'
}

```

## Alembic 数据库迁移版本配置

修改配置
将{xxx}换成你的配置信息

sqlalchemy.url = postgresql://{username}:{password}@localhost/{brain_x}

### 需要创建新的表

```shell
# 比如需要添加一个MediaResource对象
alembic revision -m "Add MediaResource model"

# migrate 你的定义
alembic upgrade head
# 或者
alembic upgrade <revision_number>

# 执行的时候，输出sql语句
alembic upgrade head --sql

# 撤回一步
alembic downgrade -1

# 撤回到base，慎用，特别是表里有你自己的业务数据，请先备份数据库
alembic downgrade base

```

## 安装 postgres

```
# mac 安装
brew install postgres

# 其他OS系统到官网下载安装
https://www.postgresql.org/download/

#创建数据库
createdb -U postgres apqp
```

### 安装 PGVector

## Ollama

[ollama install](https://ollama.com/download)

- [windows](https://github.com/ollama/ollama/blob/main/docs/windows.md)/mac 直接下载安装包

启动或查看日志，运行

```
ollama serve

```

## Minio 存储对象方案

### mac

```
brew install minio

```

设置账号密码

```
cat ~/.minio/config.json
{
  "version": "9",
  "credential": {
    "accessKey": "brainx_access_key",
    "secretKey": "brainx_secret_key"
  },
  "region": "AsiaShanghai",
  "browser": true
}

```

# 初始化项目

## 初始化数据库

```
# 若安装了make，可以使用make指令
make app-init-db

# 如果没有安装make，通过python指令执行

# migrate数据库
python server.py --database --migrate

# seed 数据库
python server.py --seed

```

# 启动项目

```shell
# 开发模式启动
uvicorn app.main:app
uvicorn app.main:app --host 0.0.0.0 --port 8000

# 使用python 直接启动
poetry run python server.py --start
> or
poetry shell
python server.py --start


```

启动 Celery worker

```shell
celery -A app.service.task.celery_worker worker -Q rag_queue -n brainx@worker_rag --loglevel=info -P gevent


# 并发多个worker， 比如并发4个
celery -A app.service.task.celery_worker worker -Q rag_queue -n brainx@worker_rag --loglevel=info -P gevent --concurrency=4

```

# 前端启动

```
cd {your/project/dir}/BrainX/frontend
```

## 复制环境变量文件.env

```
cp .env.example .env

确保
HOST=0.0.0.0
PORT=8081

* 是和后台你启动的端口相同

```

## 安装依赖包

```
npm install
```

## 启动

```
npm run dev
```
