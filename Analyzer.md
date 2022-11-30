## Ubuntu
*If you are going to install analyzer on the same server where collector already installed, skip steps 2-3.*

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -W -h 127.0.0.1 -a -f dbinstall.sql
```

### 4. Create analyzer and dashboard schema:
```
cd ~/netflow/netflow-collector/sql/ && psql -U netflow -W -a -f reinstall_analyzer_schema.sql
```
```
cd ~/netflow/netflow-collector/sql/ && psql -U netflow -W -a -f reinstall_dashboard_schema.sql
```

### 5. Try to launch analyzer:
```
cd ~/netflow/netflow-collector/
```
```
cp config.json.orig config.json
```
```
/usr/bin/perl ./netflow-analyzer.pl
```
If there is no error messages and it continue work press ctrl+c and start it as daemon:
```
cd ~/netflow/netflow-collector/ && /usr/bin/perl ./netflow-analyzer.pl -daemonize
```

### 6. To make sure that analyzer works, you can try the following commands:
```
ps -xjU netflow
```
If you see the following line, it works correct:
```
netflow  1069    1 1068 1068    0 I     -   0:00.03 /usr/bin/perl ./netflow-analyzer.pl -daemonize
```

### 7. To start analyzer after reboot simply add into cron the following line:
```
@reboot cd /home/netflow/netflow/netflow-collector/ && /usr/bin/perl netflow-analyzer.pl -daemonize > /dev/null 2>&1
```

## FreeBSD
*If you are going to install analyzer on the same server where collector already installed, skip steps 2-3.*

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f dbinstall.sql
```

### 4. Create analyzer schema:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f reinstall_analyzer_schema.sql
```
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f reinstall_dashboard_schema.sql
```

### 5. Try to launch analyzer:
```
cd ~/netflow/netflow-collector/
```
```
cp config.json.orig config.json
```
```
/usr/local/bin/perl ./netflow-analyzer.pl
```
If there is no error messages and it continue work press ctrl+c and start it as daemon:
```
/usr/local/bin/perl ./netflow-analyzer.pl -daemonize
```

### 6. To make sure that analyzer works, you can try the following commands:
```
ps -axjU netflow
```
If you see the following line, it works correct:
```
netflow  1069    1 1068 1068    0 I     -   0:00.03 /usr/local/bin/perl ./netflow-analyzer.pl -daemonize
```

### 7. To start analyzer after reboot simply add into cron the following line:
```
@reboot cd /usr/home/netflow/netflow/netflow-collector/ && /usr/local/bin/perl netflow-analyzer.pl -daemonize > /dev/null 2>&1
```