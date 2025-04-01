# 开发部署，安装的 Python 环境

## 以下以 ubuntu 20.04 +为例

### Conda 环境安装

建议先独立创建一个用户

```
# 创建新用户
sudo adduser brainx

# 创建新用户
sudo adduser brainx
# 选项：配置docker使用全新啊，或者你可以直接在该用户下安装docker
sudo usermod -aG docker brainx
sudo usermod -aG ollama brainx

# 授予新用户sudo权限（可选）：
sudo usermod -aG sudo brainx

# 切换到新用户
su - brainx
```

```shell
mkdir -p ~/miniconda3

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh

bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3

rm -rf ~/miniconda3/miniconda.sh

```

当 conda 安装完后，初始化一下

```
echo $SHELL

# shell为bash
~/miniconda3/bin/conda init bash

# shell为zsh
~/miniconda3/bin/conda init zsh

```

可能需要重新打开一个终端

```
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

# 激活 Virtual Environment
poetry shell

# 如果网络有问题，你需要用点发自下载安装包

```

## Alembic 数据库迁移版本配置

```shell
cp alembic.ini.example alembic.ini
```

修改配置
将{xxx}换成你的配置信息

sqlalchemy.url = postgresql://{username}:{password}@localhost/{brain_x}

## Ollama

[ollama install](https://ollama.com/download)

- [linux](https://github.com/ollama/ollama/blob/main/docs/linux.md)

```
curl -fsSL https://ollama.com/install.sh | sh
```

```
# 查看日志
journalctl -fu ollama
```

# 启动后端项目

```shell

# 在后端启动
nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 &

```

# 启动前端项目

```
cd {your/project/dir}/BrainX/frontend
```

## 复制环境变量文件.env

```
cp .env.example .env
```

## 安装依赖包

```
npm install
```

## 启动

```
npm run dev
```
