## Summary
Here you will find some of the features provided by ScienceLogic in terms of Virtual Machine (VM) monitoring management and status.
### Detailed Overview
ScienceLogic is a monitoring tool for collecting and receiving information about health, performance and infrastructure in a virtualisation environment. It can also be used in conjunction with JIRA to actively raise service tickets and effectively manage SLA targets within the operations department. 

### Main Alert Types
ScienceLogic has 5 main alert types to be familiar with:
* Blue - Informational note being reported
* Green - No errors reported
* Yellow - Minor error being reported
* Orange - Major error being reported
* Red - Critical error being reported

## Example
This guide will outline the process to follow to check the validity and severity of alerts. It is most helpful when you have the VM name, from this you can get the Virtual Data Centre (VDC), vCentre and Virtual Organisation(vOrg) details regarding the customer.

## Process
In this set of procedures you will be able to identify the VM within ScienceLogic to actively identify the customers' VM that is alerting and investigate accordingly. Having all the correct information will enable navigation of the vCenter to be more efficient and less time consuming.

## Prerequisites
Before you start, you should be familiar with the ScienceLogic search function and SQL queries under the Database tab. A guide on the Database can be found in the Site Reliability repository.

There are a couple of columns in SL that you should understand and use when conducting investigations of errors and alerts:
* **Organisation** - Categorises devices into different zones (dependent on the virtualised environment)
* **Name** - The device that is alerting, an event will be created with details, this is critical data that should always be mentioned in every ticket raised
* **Event Message** - Describes the problem  and error that the device is experiencing in the environment. This column is use to determine the root cause, checking this with Alert resolution page on Confluence will have steps to known issues
* **Severity** - Denotes the impact of the event (under the five types as listed in Main Alert Types)
* **Acknowledge** - Shows if an alert has been picked up by an operator, will have their initials in the box
* **Note** - Is used by operators to input the JIRA ticket number that correlates to the alert being investigated
* **Source** - Shows the type of communication that has triggered the event
* **Dynamic** - Informational data that has been collected by ScienceLogic
* **API** - Shows some of the code in the infrastructure that has been highlighted by the event
 
## Steps
1. Under Device Name enter the VM name or Unique Identification Number (UID)
2. Select the correct VM 
3. Select and view Device Summary
4. Check customer details in SINT

Unacknowledged alerts - in the Acknowledge field enter !* (! stands for 'not' and * 'anything')to find any device that starts with a specific name use ^ (^ means 'start', for example; ^esx0). Using $ will allow a search of the environment of the device (tier 1 or 2).

## Result
After following the steps you will have the device name of the VM; location of the vCentre, location of the ESXi host and the storage pool to which the VM belongs to. This saves time on manually searching with just the VM name in vSphere.

