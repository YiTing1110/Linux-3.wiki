[HTTP-IPv6](https://github.com/YiTing1110/Linux-3/wiki/HTTP-IPv6)

`sudo yum install epel-release mod_ssl certbot`

`certbot certonly --webroot -w /var/www/html -d yiting1110.dynv6.net --email s110910526@student.nqu.edu.tw --agree-tos`

`vim /etc/httpd/conf.d/ssl.conf`

```
...
SSLCertificateFile /etc/letsencrypt/live/yiting1110.dynv6.net/cert.pem
...
SSLCertificateKeyFile /etc/letsencrypt/live/yiting1110.dynv6.net/privkey.pem
...
SSLCACertificateFile /etc/letsencrypt/live/yiting1110.dynv6.net/fullchain.pem
...
```

`systemctl restart httpd`

![https](https://github.com/YiTing1110/Linux-3/assets/79678010/0df9c576-f3e6-4c09-a653-6fb6b25c5b08)