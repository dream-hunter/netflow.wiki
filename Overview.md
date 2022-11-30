## About

The Netflow project used to gather netflow data from sensors such as Cisco routers. Also it used to store, and process data. The project includes collector, analyzer and web-interface (netflow-web).

* **Netflow-collector**: This is a multi-threaded application that works as a daemon. After receiving the data from sensors (router devices), it recognizes the netflow version, data template and passes the data to the database. Collector written on perl.
* **Netflow-analyzer**: This program reads binary data from collectors nodes and pulls into the main database. Analyzer works on perl as well.
* **Netflow-web**: This is the set of html, php and javascrips that used as front-end to display processed data.

## Features

* separated collectors nodes allows deployment of reliable and productive system;
* multithreading gives more performance for the processing data;
* working with netflow v5 and v9 - the most commonly used versions of netflow protocol;
* processing data on fly;
* storing data in PostgreSQL.

## How it works

![netflow-schema](https://user-images.githubusercontent.com/25764692/204842421-f292c9fb-72b9-4627-9a96-a5f71e133bd0.png)

In networks, hosts exchange information through a router that generates statistics and sends it to the collector servers. The data is sent to the collector via the netflow protocol in binary form.

Netflow version 5 has a fixed structure. Here it is enough to convert binary data into a convenient form.

Netflow version 9 has a more complex structure. Before processing the data, it is necessary to obtain data about its structure - a template. After that, you can start converting binary data.

Netflow data transfers via UDP, so there are no retransmits. Main point here get and store data as fast as it's possible. That is why in distributed networks it is better to use collector nodes as close as possible to routing devices. Some types of routers can generate a lot of netflow traffic, so the administrator must take into account the load on the network and collector servers.

After receiving the data, the analyzer takes them from the collector and converts them into the desired form for further display on the dashboard. In addition to converting binary data, the analyzer also forms and aggregates it.

As mentioned above, the result data is displayed on the web interface. The web interface is also provided with an administration section that controls data incoming and its processing.