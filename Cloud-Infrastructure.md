## Host clusters
Represents the combined compute resources of a group of hosts, for example: CLU-GRP-EL04 is a host cluster within a vCentre. Each of these hosts have 20 GCPU's at 2.80Ghz, there are a total of 8 in a cluster, this has a combined output of 447.84Ghz compute power and 3TB of memory.

## Resource Pools
These are used to reserve CPU and memory across a host cluster. These also contain the specific details of customer Virtual Machines (VM).

## vMotion
This can also be done manual and is the process of migrating the active state of a VM from one host to another without interrupting service. It is an active way of capacity and resource management to host clusters that are used by multiple customers with varying sizes of VM's. This also ensures that host clusters do not fail due to being overloaded, causing a Major Incident and loss of service on the platform.

## Distributed Resource Scheduler (DRS)
This is an automated load balancing scheduler that will run at specified times to balance host cluster resources and maintain infrastructure stability.
DRS can be set to be run manually by the system administrator, partially automated or fully automated.

## High Availability (HA)
This process monitors the hosts and VM's within a cluster in the vCentre. It is managed by heartbeat monitoring that sends a signal at intervals to the vCentre that maintains all health statuses.

## Datastores
The Storage Area Network (SAN) described in the hardware tab is made up up into logical divisions, a standard 4TB each, these are called Logical Unit Numbers (LUN).

## Virtual Machine (VM)
These are individual installations of Operating Systems that are abstracted from running directly on the hardware using a hypervisor. Per host there will be between 50 - 100 VM's.

## vCentre
This is where hosts and VM's are managed via the vSphere client. See the below image for the simplified structure.

[ESXi Hosts & Clusters](https://github.com/Gunn114/user-assistance-Dannii/blob/main/ESXi.jpg)