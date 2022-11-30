## Ubuntu

### 1. Login as superuser.

### 2. Make sure that you installed Apache2 according to [step 3 pre-installation guide](https://github.com/dream-hunter/netflow/wiki/Server-pre-installation#3-install-required-software)

### 3. Make a copy into www-root directory:
```
sudo cp -R /home/netflow/netflow/netflow-web /var/www/html
```

### 4. Create a copy of netflow web interface config file:
```
cd /var/www/html/netflow-web/php/ && cp config.php.orig config.php
```

### 5. Check your dashboard in browser http://your.server.address/netflow-web/
Default users/passwords:
```
admin/admin
user/user
```

## FreeBSD

### 1. Login as superuser.

### 2. Configure and start Web-Server
Make sure that you installed it according to [step 3 the pre-installation guide](https://github.com/dream-hunter/netflow/wiki/Server-pre-installation#3-install-required-software-1).

Edit file httpd.conf:
```
ee /usr/local/etc/apache24/httpd.conf
```
Find section <dir_module> and change it like this:
```
<IfModule dir_module>
    DirectoryIndex index.html index.htm index.php
    <FilesMatch "\.php$">
        SetHandler application/x-httpd-php
    </FilesMatch>
    <FilesMatch "\.phps$">
        SetHandler application/x-httpd-php-source
    </FilesMatch>
</IfModule>
```
(optional) For a proper config add your server name/ip address into httpd.conf. For example:
```
ServerName 10.10.10.10:80
```
### 3. Enable Apache server and (re)start it.
```
echo apache24_enable="YES" >> /etc/rc.conf
```
```
/usr/local/etc/rc.d/apache24 restart
```

### 4. Create a copy netflow web interface config file:
```
cd /usr/home/netflow/netflow/netflow-web/php/ && cp config.php.orig config.php
```

### 5. Make symlink into www-root directory:
```
cd /usr/local/www/apache24/data && ln -s /usr/home/netflow/netflow/netflow-web/
```

### 6. Check your dashboard in browser http://your.server.address/netflow-web/
Default users/passwords:
```
admin/admin
user/user
```
