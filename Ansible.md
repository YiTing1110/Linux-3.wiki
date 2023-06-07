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

`ansible servers --list-hosts` 列出 servers 群組所管理的機器

`ansible servers -m shell -a "echo hi > /tmp/a.txt"`

`ansible servers -m shell -a "cat /tmp/a.txt"`

`ansible servers -m shell -a "chdir=/tmp cmd='echo hi>a.txt'"`


***

`mkdir playbook`

`cd playbook`

`hello.yml`

```
---
- hosts: servers # 應用在哪個主機，hosts:前後需有空白
  remote_user: root # 遠端使用哪個使用者操作

  tasks:
    - name: hello world # 工作名稱
      command: /usr/bin/wall hello world # 執行的指令
```

`ansible-playbook hello.yml`

![ansible1](https://github.com/YiTing1110/Linux-3/assets/79678010/198b97ee-ca86-4ab7-b695-4978615c387e)
