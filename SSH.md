centos7-1 -> centos7-2

# No password

`ssh-keygen`

`/etc/hosts` 新增
```
192.168.56.116 centos7-1
192.168.56.117 centos7-2
```

`ssh-copy-id root@centos7-2`

`ssh root@centos7-2`