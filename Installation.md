There is the five big steps to get netflow data on your dashboard:

### 1. Netflow nodes pre-installation;
This step includes installation operation system and basic set of programs and libraries on your server infrastructure. Basically that servers will be configured as a collector, analyzer or dashboard. Also, depending on your architecture, you can use dedicated database servers but installing postgres on the same servers will be normal practice;

### 2. Netflow collector;
The purpose of netflow collector is gathering binary data from network devices and store it for subsequent analysis. It is better to install database server on the same system where the collector is installed to avoid data loss because of lost connection with database server.

### 3. Netflow analyzer;
Netflow analyzer used for several purposes:
* Explore the data from collectors and performs it's store in unified database for the following display on web interface;
* Synchronize access configurations and templates data between main servers and collectors.

It is not necessary to install database server on the same server with analyzer, but it's a quite good practices. Anyway if you have dedicated database server in your data center, it better use it instead of an extra installations.

### 4. Netflow web-interface;
Web interfaces used to show data in human-readable form. In a simple way, it can be installed on the same server where the central database and analyzer are installed.

### 5. Sensors configuration.
Sensors means network devices that can send data by netflow protocol. For example cisco, juniper, mikrotik devices and even servers with installed netflow sensors software.