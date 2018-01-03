# Network Configuration

Table of Contents:
* [IPs](#ips)
* [Diagram](#diagram)

### IPs

 * Storage
   * CAPP: 192.168.30.1 (10Gb fiber)   -> microscope (switch) - storage
   * TEM: 192.168.10.2 (1Gb cuper) -> storage - PC (scipionbox, PC EPU, etc) (DISABLED)
   * TEM_fiber: 192.168.10.3 (10Gb fiber) -> storage - PC (scipionbox, PC EPU, etc)
 * ScipionBox
   * enp0s25, 192.168.10.100  -> scipiobox - storage
   * enp5s0, 150.244.87.252 -> scipionbox - LAN

### Diagram
![netDiagram](https://github.com/rmarabini/Talos-User-Guide/blob/master/Images/NetworkConfiguration/configuration.png)
