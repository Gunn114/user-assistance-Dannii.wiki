## SNMP Status and Restart
This networking protocol may fail to start or be triggered by a trap alert, when monitoring network-connected devices running the command will restart the service to bring connectivity back to the device. A common alert is - Failed UDP-SNMP.

1. SSH to the device
2. Enter ``service snmpd status``
3. Enter ``service snmpd stop``
4. Enter ``service snmpd start``

## Certificate Expiry
In ScienceLogic devices certificates will alert with imminent expiry or have already expired. Running the below SQL commands will identify the certificate and remove it from the database.

SELECT FROM master_dev.device_certificates
WHERE did = 00000

DELETE FROM master_dev.device_certificates

* You must have the correct 'did' code to make sure that the expired certificate is removed.

## Data File Usage - Elasticsearch
On some devices a number of indices remain stuck when the device is running in the virtual environment, running the Linux commands will remove archived and outdated entries.

1. SSH to device
2. Enter ``sudo su``
3. ``curl localhost:9200/_cat/_indices | sort | less grep``
4. ``curl localhost:9200/index/type/document -XDELETE``

* Currently these commands are done manually and may have to be repeated until the logs are complete, creating an automated process of this would be a permanent solution to these alerts.

## Opsview Status
As a managed monitoring tool in the stages of implementation, it is important to keep an eye on the status whilst integrating into a new system.

1. SSH to device
2. Enter ``sudo su``

* Enter the following 5 commands, the output of each will identify the status for effective monitoring.

3. ``/opt/opsview/watchdog/bin/opsview-monit -V``
4. ``/opt/opsview/coreutils/bin/opsview_watchdog``
5. ``$ opsview_watchdog summary``
6. ``# /opt/opsview/watchdog/bin/opsview-monit status``
7. ``# /opt/opsview/watchdog/bin/opsview-monit summary``

* The outputs for the above commands will allow the System Administrator to monitor system health whilst automation, network and file changes are being carried out on Opsview.

## FTP Usage
Alerts for ftp usage will appear when the threshold has been reached, this is set to 80%. When this alerts the file usage needs to be investigated and reduced.

1. SSH to device
Run the following 3 commands to identify file usage, above the threshold of 80% a file system clean must be carried out.
2. ``cd/..``
3. ``df -h``
4. ``ls -lrh``

* Identifying where the file usage is above threshold will enable the System Administrator to run a file clean up. If the file usage is being used in ftp, there are a couple more commands that need to be run, before a clean can be implemented.

5. ``*/cd/dev*``
6. ``*cd mapper*``

* ftp is located in /dev/mapper, you need to be inside this file path before you can run the sudo su command.

7. Enter ``sudo su``
8. ``sudo find /ftp/*-mintime +30 -typef-exec rm``

* Sometimes a file search of 30+ days does not give any results, dropping down to 25 will bypass this error.