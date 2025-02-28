### Troubleshooting Guide for Amazon Echo Integration with Node-RED

<details>
  <summary>Error: listen EACCES: permission denied 0.0.0.0:80 ?</summary>
  All new generation of Echo devices, like Dot 3rd gen or Plus 2nd gen, will try to connect to port 80 of Amazon Echo Hub even if a different port is configured. The TCP/IP port numbers below 1024 are special in that normal users are not allowed to run servers on them. 

  In order to allow running the hub on port 80 you can do one of the following:

  **Solution 1**: Run Node-RED as root user
  ```bash
  sudo node-red
  ```

  **Solution 2**: Configure hub to use port above 1024 and forward the traffic from port 80. [Port Forward Tutorial](https://www.systutorials.com/816/port-forwarding-using-iptables/)
  
  Example iptables commands to redirect the traffic to port 8080:
  ```bash
  sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
  sudo iptables -A PREROUTING -t nat -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 8080
  ```

  Example commands to save iptables settings:
  ```bash
  sudo /etc/init.d/iptables-persistent save
  sudo /etc/init.d/iptables-persistent reload
  ```

  **Solution 3**: Proxy port 80

  Solution is described in [Issue #89](../issues/89).
</details>

<details>
  <summary>Node-RED in a Docker Container</summary>
  Echo device will try to discover Amazon Echo Hub using SSDP protocol. In order to allow multicast messages to be routed, you have to use the host network.

  ```bash
  docker run -it --network host --user 0 --name mynodered nodered/node-red-docker
  ```
  Note: **--user 0** will run Node-RED with the root user.
</details>

<details>
  <summary>Echo Cannot Discover Amazon Echo Hub</summary>

  Ensure the following:
  * Echo device and Node-Red machine are connected to the same network.
  * If using a Docker container, ensure it's configured to use the host network.
  * The multicast traffic is not filtered.
</details>

<details>
  <summary>Alexa: "I am not quite sure what went wrong"</summary>

  * Check that your Node-Red instance is not running on multiple network interfaces from the same network. For example, your Node-Red may be listening on both ethernet and WiFi interfaces. [Issue #77](../issues/77)
  * Restart your Alexa devices. [Issue #81](../issues/81)

</details>

<details>
  <summary>Device Settings Are Reset After Node-Red Restart</summary>

  Amazon Echo Hub uses Node-RED context feature to store device settings. By default, context is stored in memory only. To preserve the device settings after restart, context storage needs to be changed to **localfilesystem**. [Local File System Context](https://nodered.org/docs/user-guide/context#context-stores)
</details>
