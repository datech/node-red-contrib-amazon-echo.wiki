### Error: listen EACCES: permission denied 0.0.0.0:80

New generation of Echo devices will try to connect to port 80 of Amazon Echo Hub even if different port is configured. The TCP/IP port numbers below 1024 are special in that normal users are not allowed to run servers on them. In order to allow running the hub on port 80 you can do one of the following:

* run Node-Red as root
* configure hub to use port above 1024 and forward the traffic to port 80 - [Port Forward Tutorial](https://www.systutorials.com/816/port-forwarding-using-iptables/)

***

### Node-Red in a Docker container
Echo device will try to discover Amazon Echo Hub using SSDP protocol. In order to allow multicast messages to be routed you have to use host network.
```
docker run -it --network host --user 0 --name mynodered nodered/node-red-docker
```
Note: **--user 0** will run Node-Red with root user

***

### Echo cannot discover Amazon Echo Hub
Check that:
* Echo device and Node-Red machine are connected to one and the same network
* if docker container is used to run the Node-Red, it is configured to use host network
* the multicast traffic is not filtered

***

### Device settings are reset after Node-Red restart
Amazon Echo Hub uses Node-RED context feature to store device settings. By default, context is stored in memory only. In order to preserve the device settings after restart context storage has to be changed to **localfilesystem**. [Local File System Context](https://nodered.org/docs/user-guide/context#context-stores)
