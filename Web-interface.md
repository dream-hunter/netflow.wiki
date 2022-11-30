## Ubuntu
*If you are going to install web-interface on the same server where analyzer already installed, skip steps 2-3.*

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -W -h 127.0.0.1 -a -f dbinstall.sql
```

### 4. Create dashboard schema:
```
cd ~/netflow/netflow-collector/sql/ && psql -U netflow -W -a -f reinstall_dashboard_schema.sql
```
### 5. Create a copy netflow web interface config file:
```
cd /home/netflow/netflow/netflow-web/php/ && cp config.php.orig config.php
```
### 6. Login as ***superuser*** and make a copy into www-root directory:
```
sudo cp -R /home/netflow/netflow/netflow-web /var/www/html
```
### 7. Check your dashboard in browser http://your.server.address/netflow-web/
Default users/passwords:
```
admin/admin
user/user
```

## FreeBSD
*If you are going to install web-interface on the same server where analyzer already installed, skip steps 2-3.*

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f dbinstall.sql
```

### 4. Configure and start Web-Server (make sure you installed it in step 3 the pre-installation guide). Edit file httpd.conf:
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
For proper config add your server name/ip address into httpd.conf. For example:
```
ServerName 10.10.10.10:80
```
Enable Apache server and (re)start it.
```
echo apache24_enable="YES" >> /etc/rc.conf
```
```
/usr/local/etc/rc.d/apache24 restart
```

### 5. Create a copy netflow web interface config file:
```
cd /usr/home/netflow/netflow/netflow-web/php/ && cp config.php.orig config.php
```

### 6. Make symlink into www-root directory:
```
cd /usr/local/www/apache24/data && ln -s /usr/home/netflow/netflow/netflow-web/
```

### 7. Check your dashboard in browser http://your.server.address/netflow-web/
Default users/passwords:
```
admin/admin
user/user
```
