Install MariaDB
```
yum install mariadb-server -y
```

啟動 MariaDB，並設定為開機自動啟動
```
systemctl enable --now mariadb
```

初始化 MariaDB
```
mysql_secure_installation
```

用 root 進入 mysql
```
mysql -uroot -p
```

```
create database zabbix_db character set utf8 collate utf8_bin;
create user zabbix@localhost identified by 'password';
grant all privileges on zabbix_db.* to zabbix@localhost;
quit;
```

[https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&components=server_frontend_agent&db=mysql&ws=apache](https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&components=server_frontend_agent&db=mysql&ws=apache)

![zabbix](https://user-images.githubusercontent.com/79678010/234460582-97c53430-6fc7-424f-a214-f9e47f77bd1e.png)

Admin
password