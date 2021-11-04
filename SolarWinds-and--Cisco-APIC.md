# Apic
This is a Cisco product that manages the network hardware. Within the menu you will be familiar with the topology overview via the 'Fabric' tab. This will show all the asc controllers and their respective hardware configurations and connections.This includes but is not limited to:
* Spines
* leafs
* b & s leafs

### Leafs
These are switches that are connected to physical devices on the infrastructure, that require network traffic. There is resiliency if a leaf (or spine) has an outage or downtime, there will be coverage through multiple links to devices to ensure a consistent network connection to the device.

![leaf connection](https://github.com/Gunn114/user-assistance-Dannii/blob/main/leaf.jpg)