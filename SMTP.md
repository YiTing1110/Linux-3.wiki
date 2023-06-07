1. 產生 Google 應用程式密碼

[https://security.google.com/settings/security/apppasswords?pli=1](https://security.google.com/settings/security/apppasswords?pli=1)

2. 編輯 `/etc/mail.rc`

```
...

set smtp-use-starttls

set ssl-verify=ignore

set nss-config-dir=/etc/pki/nssdb/

# 設定寄件者信箱
set from=Sender@gmail.com

# 設定 Gmail_Smtp 端口
set smtp=smtp://smtp.gmail.com:587

# 設定 Gmail_Smtp 認證帳號
set smtp-auth-user=Sender@gmail.com

# 設定 Gmail_Smtp 認證帳號之密碼
set smtp-auth-password=xxxxxxxx (替換為 Google 應用程式密碼)

set smtp-auth=login
```

3. 寄出信件

```
echo "hello world" | mail -v -s "Test1234" Receiver@google.com
```