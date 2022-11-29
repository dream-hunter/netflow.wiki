## About

The Netflow project used to gather netflow data from sensors such as Cisco routers. Also it used to store, and process data. The project includes collector, analyzer and web-interface (netflow-web).

* **Netflow-collector**: This is a multi-threaded application that works as a daemon. After receiving the data from sensors (router devices), it recognizes the netflow version, data template and passes the data to the database. Collector written on perl.
* **Netflow-analyzer**: This program reads binary data from collectors nodes and pulls into the main database. Analyzer works on perl as well.
* **Netflow-web**: This is the set of html, php and javascrips that used as front-end to display processed data.

## Features

* separated collectors nodes;
* multithreading;
* working with netflow v5 and v9;
* processing data on fly;
* storing data in PostgreSQL;