# Install

1. Install yum-utils 並設置儲存庫

```
sudo yum install -y yum-utils
sudo yum-config-manager \
--add-repo \
https://download.docker.com/linux/centos/docker-ce.repo
```

2. Install Docker Engine

`sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

# 開啟 docker

`sudo systemctl start docker`

# 官方 Docker

[Docker Hub (https://hub.docker.com/)](https://hub.docker.com/)

# Docker 基本操作

`docker info` 顯示 docker 的資訊

`docker version` 顯示 docker version

`docker images` 顯示 docker 的 images

`docker pull [Image 名稱]:[Image 版本]` 取得一個 image ( 不指定版本則為 latest )

`docker run [Image 名稱]:[Image 版本] [執行指令]` 透過 image 執行並產生一個新的 container (如無此 image 則自動取得)

`docker run -it [Image 名稱]:[Image 版本] [執行指令]` 透過 image 執行並產生一個新的 container

`docker ps` 查看正在執行的 containers

`docker ps -a` 查看 all containers

`docker rm [Container ID (前三碼)]` 刪除 container

`docker rm -f [Container ID]` 可刪除執行中的 container

`docker rm -f [Container ID] `docker ps -a -q``

`docker exec -it [Container ID (前三碼) bash]` 進入正在執行的容器

# 