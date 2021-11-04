### Summary
Here you will find some of the features provided by ScienceLogic in terms of Virtual Machine (VM) monitoring management and status.
### Detailed Overview
Is a monitoring tool for collecting and receiving information about health, performance and infrastructure in a virtualisation environment. It can also be used in conjunction with JIRA to actively raise service tickets and effectively manage SLA targets within the operations department. 

ScienceLogic has 5 main alert types to be familiar with:
* Blue - Informational note being reported
* Green - No errors reported
* Yellow - Minor error being reported
* Orange - Major error being reported
* Red - Critical error being reported

### Example
This guide will outline the process to follow to check the validity and severity of alerts. It is most helpful when you have the VM name and nothing else, from this you can get the VDC, vCentre and vOrg details regarding the customer.

### Process
In this set of procedures you will be able to identify the VM within ScienceLogic to actively identify the customers' VM that is alerting and investigate accordingly. Having all the correct information will enable navigation of the vCenter to be more efficient and less time consuming.

### Prerequisites
Before you start, you should be familiar with the ScienceLogic search function and SQL queries under the Database tab. A guide on the Database can be found in the Site Reliability repository.

### Steps
1. Under Device Name enter the VM name or Unique Identification Number (UID)
2. Select the correct VM (if there are duplicates see _fig 1_)
3. Select and view Device Summary

_Fig 1_
Navigate to SINT and select Accounts, search for the VM name or UID (in full) and a list of customers will appear, cross reference the number of the account to that of what is displayed within the UID. This will identify the correct VM, for example: start_VM01 - UID: 2f7650-943-4gs8-2214.

### Result
After following the steps you will have the device name of the VM; location of the vCentre, location of the ESXi host and the storage pool to which the VM belongs to. This saves time on manually searching with just the VM name in vSphere.

