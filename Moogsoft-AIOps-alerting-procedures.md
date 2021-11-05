# Moogsoft alerting procedure for Cloud Operations Engineers

This guide lists the best practices for working with Moogsoft AIOps software. Before you review this guide, complete the introductory Operator’s tutorial for new users. This guide supplements the processes for engaging alerts whilst following company procedures for reporting and recording, in line with KPI guidelines. In addition to the best practices in this guide, make sure you also install the latest version of the software. If you have suggestions for additions to the list of best practices, file an issue in the New Starters Guide documentation repository.

## Reporting and recording

![Flowchart](https://github.com/Gunn114/user-assistance-Dannii/blob/main/Moogsoft1.jpg)

_Fig 1_ – Once a situation has been created assign yourself to the situation so you can investigate the alert. Once done conduct the following steps:
1.	Create a JIRA ticket on the board (assign, own, resolve)
2.	Add the JIRA ticket number and summary to the Moog situation.
3.	Add the https link to the JIRA ticket in the ‘collaboration tab’ (this will allow other teams to see the alert especially if it is applicable to them, for example; OpenStack, VMWare, etc)
4.	Add the https link to the Moog situation in the JIRA ticket 

_Fig 2_
1.	Select alert(s) to add to the situation if there are multiple
2.	Right click 1 of the selected alerts
3.	Select “add to situation”
4.	Select the situation you want to add the alert to and select “done”
5.	Assign the alert to yourself, if not already picked up by another Operator (this is important for all critical alerts, in particular AzureStack)

_Fig 3_
1. This highlights to other Operators before performing any actions that the situation is under investigation


At the end of each day ensure anything that you currently are linked to should be unassigned from yourself and anything that needs handing over is mentioned to the next shift and processed accordingly.
This guide is designed to guide operators to use Moogsoft AIOps and JIRA to effectively manage alerts relating to system infrastructure. There is added value in following the processes to maintain company SLA target standards for all levels of alerts. 

## Investigations
It is good practice as an Operator to investigate all alerts, even if they are being caused due to change management BAU tasks, as there may be an underlying issue that could potentially cause an outage. 
A cause for many alerts with devices is usually down to connectivity within the environment of the host, one way to check this is to run an snmp check. To do this connect to the device via putty and run the following Linux commands:
* ``/etc/init.d/snmpd status``
* ``/etc/init.d/snmpd start``