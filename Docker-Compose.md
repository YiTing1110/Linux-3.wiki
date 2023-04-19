# 安裝

下載 stable release 的 docker-compose binary
```
curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

給予執行權限
```
chmod +x /usr/local/bin/docker-compose
```

查看 docker-compose 版本
```
docker-compose --version
```

```
docker-compose ps
```

關閉 docker-compose (關機前建議)
```
docker-compose down
```