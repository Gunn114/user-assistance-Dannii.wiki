### Host clusters
Represents the combined compute resources of a group of hosts, for example: CLU-GRP-EL04 is a host cluster within a vCentre. Each of these hosts have 20 GCPU's at 2.80Ghz, there are a total of 8 in a cluster, this has a combined output of 447.84Ghz compute power and 3TB of memory.

### ESXi (bare metal hypervisor)
These are enterprise-class, type-1 hypervisors developed by VMware for deploying and serving virtual computers. As a type-1 they are used to abstract processor, memory, storage and networking resources. They are not specifically software that is installed on an operating system; as they integrate vital OS components.

### Resource Pools
These are used to reserve CPU and memory across a host cluster. These also contain the specific details of customer Virtual Machines (VM).

### vMotion
This can also be done manual and is the process of migrating the active state of a VM from one host to another without interrupting service. It is an active way of capacity and resource management to host clusters that are used by multiple customers with varying sizes of VM's. This also ensures that host clusters do not fail due to being overloaded, causing a Major Incident and loss of service on the platform.

### Distributed Resource Scheduler (DRS)
This is an automated load balancing scheduler that will run at specified times to balance host cluster resources and maintain infrastructure stability.
DRS can be set to be run manually by the system administrator, partially automated or fully automated.

### High Availability (HA)
This process monitors the hosts and VM's within a cluster in the vCentre. It is managed by heartbeat monitoring that sends a signal at intervals to the vCentre that maintains all health statuses.

### Datastores
The Storage Area Network (SAN) described in the hardware tab is made up up into logical divisions, a standard 4TB each, these are called Logical Unit Numbers (LUN).

### Virtual Machine (VM)
These are individual installations of Operating Systems that are abstracted from running directly on the hardware using a hypervisor. Per host there will be between 50 - 100 VM's. Virtual machines run their own operating system and applications, such as windows of Linux.

### vCentre
This is where hosts and VM's are managed via the vSphere client. See the below image for the simplified structure.

![Hosts and Clusters](https://github.com/Gunn114/user-assistance-Dannii/blob/main/ESXi.jpg)

### vSphere Client
This is installed on the vCentre itself, and accessed via the web URL in the browser or the VI client in the Windows app.

### vCloud
This is the customer facing management layer that sits on top one or more vCentre's. This environment is what the customer will see when they access the vCloud Director to manage their VM's.

### Portal
The portal is where customers get onto vCloud to manage their Organisation's Virtual Data Center (OrgVDC), Edge Gateways, Networks, vApps and other features.

### Virtual Machine File System (VMFS)
This is a clustered file system from VMware that provides storage virtualization. Within these, VMFS are where virtual machine disk images, and snapshots are stored. Multiple servers can read/write the same filesystem concurrently while individual virtual machine files are locked.

### Storage Area Network (SAN)
These use VMFS datastores backed by SAN's for the environment.

* SAN - A collection of Hard Disks in a rack presented as 1 block of storage
* Managed by Unisphere (software) and divided into Logical Unit numbers (LUN)
* LUN's are presented to the ESXi hosts over fiber optic cabling
* From vSphere a datastore can be created by taking one of the LUN's and formatting to VMFS

### Unified Computing System (UCS)
They are converged data center architecture that integrates computing, networking and storage resources to increase efficiency and enable centralised management. Simplifying the number of devices that need to be connected, configured, cooled and secured.

Known products like Cisco UCS have the ability to support traditional operating system (OS) and application stacks in physical environments, and optimized for virtualised environments. Similar systems include HP BladeSystem Matrix, Liquid Computing's LiquidIQ, Sun Modular Datacenter and InteliCloud 360.

### Unisphere
Unified Storage Management from Dell, EMC Unisphere uses replication and host I/O limits to protect stored data. 