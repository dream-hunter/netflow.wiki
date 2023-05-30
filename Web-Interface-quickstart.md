After you installed and configured server you have to manage your devices via Web Interface.

#### 1. Login to you web-interface as Admin.
Default logins and password:
* Full access Role - admin / admin
* Read only access role - user / user

#### 2. Open "Devices" tab

Here you will see the devices that send netflow data to your collector. They are disabled by default. If you want to collect information from these devices, you must enable them:
* select device;

![enable_device](https://github.com/dream-hunter/netflow/assets/25764692/f7fc0c89-25ec-419f-b58e-6a2fb30428e7)

* click "Enable selected" button on top menu. It turns to green.

![enabled_device](https://github.com/dream-hunter/netflow/assets/25764692/75ea8927-f9b1-41ba-b701-a7054abbf5df)

Also it's better to set SNMP community:
* select device;
* write SNMP community for your device that you configured on your device.

![community_device](https://github.com/dream-hunter/netflow/assets/25764692/d8acb8eb-4207-40f6-9096-a917b9f8e3ed)

#### 3. Open "Interfaces" tab

If you configured SNMP community on your router device and entered it in device settings, you will be able to retrieve interface list:
* Select device;
* Press Discover button.

![interfaces](https://github.com/dream-hunter/netflow/assets/25764692/2e093484-5335-46b0-b497-d2965c429e7e)

Enable required interfaces:
* Select interfaces in the list
* click "Enable selected" button on top menu. It turns to green.

![interfaces_enable](https://github.com/dream-hunter/netflow/assets/25764692/147ca478-ce27-4ffb-8945-89b7f0ced879)


If you configured netflow version 5 on your router device it should be enough to see data on "Raw data" tab: