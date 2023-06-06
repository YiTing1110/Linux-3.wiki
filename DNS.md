`netstat -tulnp | grep 53` 檢查53埠是否被佔用
    > 如已被占用 `kill -9 PID` 刪除原53埠

`sudo yum install bind bind-chroot bind-utils`

`vim /etc/named.conf`

```
options {
        listen-on port 53 { any; };
        listen-on-v6 port 53 { any; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        recursing-file  "/var/named/data/named.recursing";
        secroots-file   "/var/named/data/named.secroots";
        allow-query     { any; };
...
};
```

`systemctl start named`

windows cmd

`nslookup www.nqu.edu.tw 192.168.0.111`

## 正向解析

`vim a.com.zone`

```
$TTL 600 ;10 minutes

@ IN SOA        @ s110910526@student.nqu.edu.tw (
                2021031803 ;serial
                10800      ;refresh
                900        ;retry
                604800     ;expire
                86400      ;minimum
                )
@               NS    dns1.a.com.
dns.com.        A     192.168.0.111
dns1            A     192.168.0.111
www             A     192.168.0.100
eshop           CNAME www
ftp             A     192.168.0.150
abc             A     192.168.0.200
```

`vim /etc/named.rfc1912.zones`

```
...

zone "a.com" IN {
	type master;
	file "a.com.zone";
	allow-update { none; };
};
```

`named-checkconf`

`systemctl restart named`

windows cmd

`nslookup www.a.com 192.168.0.111`

## 反向解析

`vim /etc/named.rfc1912.zones`

```
...

zone "0.168.192.in-addr.arpa" IN {
        type master;
        file "0.168.192.in-addr.arpa.zone";
        allow-update { none; };
};
```

`vim /var/named/0.168.192.in-addr.arpa.zone`

```
@ IN SOA        @ ramy1231863.gmail.com (
                2021031803 ;serial
                10800      ;refresh
                900        ;retry
                604800     ;expire
                86400      ;minimum
                )

0.168.192.in-addr.arpa.    IN  NS dns1.a.com.
0.168.192.in-addr.arpa.    IN  NS dns2.a.com.

100.0.168.192.in-addr.arpa.  IN PTR www.a.com.
150.0.168.192.in-addr.arpa.  IN PTR ftp.a.com.
200.0.168.192.in-addr.arpa.  IN PTR abc.a.com.
```

`named-checkconf`

`systemctl restart named`

windows cmd

`nslookup 192.168.0.100 192.168.0.111`