## Ubuntu

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -W -h 127.0.0.1 -a -f dbinstall.sql
```

### 4. Create collector schema:
```
cd ~/netflow/netflow-collector/sql/ && psql -U netflow -W -a -f reinstall_collector_schema.sql
```

### 5. Configure and launch collector
```
cd ~/netflow/netflow-collector && cp config.json.orig config.json
```
```
/usr/bin/perl ./netflow-collector.pl
```

### 6. If there is no error messages and it continue work press ctrl+c and start it as daemon:
```
/usr/bin/perl ./netflow-collector.pl -daemonize
```

### 7. To make sure collector works, you can try the following commands:
```
ps -xjU netflow
```
If you see the following line, it works correct:
```
netflow  1069    1 1068 1068    0 I     -   0:00.03 /usr/bin/perl ./netflow-collector.pl -daemonize
```

### 8. To start collector after reboot simply add into cron the following line:
```
@reboot cd /usr/home/netflow/netflow/netflow-collector/ && /usr/bin/perl netflow-collector.pl -daemonize > /dev/null 2>&1
```

## FreeBSD

### 1. Login as netflow user.

### 2. Install Netflow
```
git clone https://github.com/dream-hunter/netflow.git
```

### 3. Create database:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f dbinstall.sql
```

### 4. Create collector schema:
```
cd ~/netflow/netflow-collector/sql/ && psql -U postgres -a -f reinstall_collector_schema.sql
```

### 5. Configure and launch collector
```
cd ~/netflow/netflow-collector && cp config.json.orig config.json
```
```
/usr/local/bin/perl ./netflow-collector.pl
```

### 6. If there is no error messages and it continue work press ctrl+c and start it as daemon:
```
/usr/local/bin/perl ./netflow-collector.pl -daemonize
```

### 7. To make sure collector works, you can try the following commands:
```
ps -axjU netflow
```
If you see the following line, it works correct:
```
netflow  1069    1 1068 1068    0 I     -   0:00.03 /usr/local/bin/perl ./netflow-collector.pl -daemonize
```
Also you can check opened port (9998 by default):
```
netstat -an | grep 9998
```
Normal output:
```
udp4       0      0 *.9998
```

### 8. To start collector after reboot simply add into cron the following line:
```
@reboot cd /usr/home/netflow/netflow/netflow-collector/ && /usr/local/bin/perl netflow-collector.pl -daemonize > /dev/null 2>&1
```