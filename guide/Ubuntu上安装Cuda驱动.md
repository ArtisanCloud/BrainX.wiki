# Ubunut上安装驱动显卡

检查硬件

```bash

lspci | grep -i nvidia

sudo lshw -C display

```

![alt text](./images/showDisplay.png)




## [Nvidia驱动安装](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=20.04&target_type=deb_network)



## [Linux驱动安装指南](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)



## [手动下载驱动](https://www.nvidia.com/Download/Find.aspx?lang=cn)

### 驱动安装

NVIDIA 驱动指令 (选择一个选项)

安装开放模块:

```bash

# 一些参数来禁用X服务器检查、禁用nouveau驱动检查，并选择仅安装内核模块。

sudo ./NVIDIA-Linux-x86_64-550.90.07.run  -no-x-check -no-nouveau-check -no-opengl-files -m=kernel-open

```

### 查看加载的模型
```bash
dkms status
```


### 插件显卡运行状态
```bash
watch -n 2 nvidia-smi

```