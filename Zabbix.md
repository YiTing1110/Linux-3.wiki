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

Install Zabbix repository

```
rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm
yum clean all
```

Install Zabbix server, frontend, agent

```
yum install zabbix-server-mysql zabbix-agent
```

Install Zabbix frontend

```
yum install centos-release-scl
```

`/etc/yum.repos.d/zabbix.repo`

```
[zabbix-frontend]
...
enabled=1
...
```

Install Zabbix frontend packages.

```
yum install zabbix-web-mysql-scl zabbix-apache-conf-scl
```

导入zabbix数据，zabbix_db数据库用户为zabbix，密码为password

```
zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix_db
```

`/etc/zabbix/zabbix_server.conf`

```
DBName=zabbix_db
DBUser=zabbix
DBPassword=password
```

`/etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf`

```
php_value[date.timezone] = Asia/Taipei
```

```
systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm
systemctl enable zabbix-server zabbix-agent httpd rh-php72-php-fpm
```

`http://ip/zabbix`

![zabbix-2](https://user-images.githubusercontent.com/79678010/236820663-086e292c-21a2-450a-9cc5-309749203632.png)

![zabbix-3](https://user-images.githubusercontent.com/79678010/236821819-f8814ffb-b026-4404-ad68-ffe3230e4165.png)

Admin
zabbix


```
yum install https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm
```

```
yum install vim zabbix-agent zabbix-sender
```

`vi /etc/zabbix/zabbix_agentd.conf`

```
Server=[Server IP]
ServerActive=[Server IP]
Hostname=[Client 主機名稱]
```

```
systemctl start zabbix-agent
systemctl enable zabbix-agent
```