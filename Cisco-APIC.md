# Apic
This is a Cisco product that manages the network hardware. Within the menu you will be familiar with the topology overview via the 'Fabric' tab. This will show all the asc controllers and their respective hardware configurations and connections.This includes but is not limited to:
* Spines
* leafs
* b & s leafs

### Leafs
These are switches that are connected to physical devices on the infrastructure, that require network traffic. There is resiliency if a leaf (or spine) has an outage or downtime, there will be coverage through multiple links to devices to ensure a consistent network connection to the device.

![leaf connection](https://github.com/Gunn114/user-assistance-Dannii/blob/main/leaf.jpg)

### Troubleshooting
For example, 2 leafs down could mean both physical hardware cables are damaged or disconnected or there is a problem with host or a connection on the other side within the vCentre.

* Alerts for 'redundancy lost' can indicate either 1 of the leafs is down or one of the link cables is down
* Switch upgrades - host will lose the link but will still be online and connected by another leaf

### Interfaces
There are two types of interface within the APIC manager that will help identify connectivity, maintenance and other functions of network management.
* Physical - operational which identifies up and down statuses 
* Virtual - for network maintenance and architecture



 
