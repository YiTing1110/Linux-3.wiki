SELinux
getenforce
systemctl status firewalld

1. `netstat -tulnp | grep 53` 檢查53埠是否被佔用
    > 如已被占用 `kill -9 PID` 刪除原53埠

2. 用 Windows ping Linux VM IP 確認兩者可進行通訊

3. `yum install bind bind-chroot bind-utils`

4. 