`yum install epel-release`

`yum install httpd`

`httpd -M | grep dav`

`mkdir /var/www/html/webdav`

`chown -R apache:apache /var/www/html`

`chmod -R 755 /var/www/html`

`vim /etc/httpd/conf.d/webdav.conf`

```
DavLockDB /var/www/html/DavLock
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/webdav/
    ErrorLog /var/log/httpd/error.log
    CustomLog /var/log/httpd/access.log combined
    Alias /webdav /var/www/html/webdav
    <Directory /var/www/html/webdav>
        DAV On
        #AuthType Basic
        #AuthName "webdav"
        #AuthUserFile /etc/httpd/.htpasswd
        #Require valid-user
        </Directory>
</VirtualHost>
```

`systemctl restart httpd`

![webdav](https://github.com/YiTing1110/Linux-3/assets/79678010/79899a6a-1d01-4b38-9397-759d0e9ba42d)