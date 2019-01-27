### Error: listen EACCES: permission denied 0.0.0.0:80

New generation of Echo devices will try to connect to port 80 of Amazon Echo Hub even if different port is configured. The TCP/IP port numbers below 1024 are special in that normal users are not allowed to run servers on them. In order to allow running the hub on port 80 you can do one of the following:

* run Node-Red as root
* run Node-Red in a Docker container with root user - [Running under Docker](https://nodered.org/docs/platforms/docker)
* configure hub to use port above 1024 and forward the traffic to port to 80 - [Port Forward Tutorial](https://www.systutorials.com/816/port-forwarding-using-iptables/)