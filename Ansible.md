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

`ansible servers -m ping`

`ansible servers --list-hosts 列出 servers 群組所管理的機器

`ansible servers -m shell -a "echo hi > /tmp/a.txt"`

`ansible servers -m shell -a "cat /tmp/a.txt"`

`ansible servers -m shell -a "chdir=/tmp cmd='echo hi>a.txt'"`

