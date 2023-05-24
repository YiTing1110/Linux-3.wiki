`sudo yum install epel-release`

`sudo yum install ansible`

`/etc/ansible/hosts` 新增

```
[server1]
192.168.56.117

[server2]
192.168.56.118

[servers]
192.168.56.117
192.168.56.118
```