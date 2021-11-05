# Storage

## Replication Jobs
Process that takes the data from 1 storage location to another, this will copy the VM's and ensure they are backed up. However, this does create duplicates of snapshots that should be removed manually, as these duplicates will clash when the backup is being made, causing a backup failure.

## Filter activity
This will show all activity to find specific details for backups - failed, no proxy, on demand. 

### Steps
1. Navigate to Client tab in Avamar
2. Show more '...' 
3. Navigate to Activity - Monitor - filter
4. selecting a specific detail, here you can view a particular VM and the details of the backup log files when investigating a failed or timed out backup
5. The summary of errors from the log will identify the root cause of the VM backup failure that can then be raised with the customer and rectified in the next backup window

## Activity Report
This report generates all of the activity over the backup window in CSV format, but you will not be able to see the activity log.
To see this report:

* On the report click 'Ctrl + A' - Select All - Ctrl + C - open Excel spreadsheet and paste (Ctrl+ V) - Select filters in Excel and filter what you don't need to view. This will narrow down your search and the amount of devices backed up that can be on certain hosts, into the hundreds.

### Account Management 
This will enable you to view events and add a VM to one of the grids. Find the VM in the sub folders of the VM entity, select the folder, this will then automatically add the VM to that domain for backup.

### Troubleshooting

It is important to check that the current consumed amount of the storage pool is below 84% and that subscribed storage is below 100%. This is because storage pools require 10-15% free capacity to perform maintenance tasks, such as garbage collection. The storage becomes critical after 85%.

| Storage Pool | Subscribed Storage | free Capacity
--- | --- | ---
| 84% | Below 100% | 10-15% |

* When the scheduler state stops backups will not begin, there should be a specific time on when the backup window runs, for example between 1900-0700 hrs

* There should be a backup policy in place that manages the client, groups and members, if this is disabled, backups will not run

* An error for 'No VM' is one of two issues; there is a connection issue between the VM and the vCentre, this requires an investigation of the network. Or the customer has deleted the VM but the snapshot and copy is still within the system via the policy group. A System Administrator needs to manually  update the policy details and remove the snapshot from the vCentre.

Run the following commands on the grid:
* ``dpnctl status``
* ``status dpn``

### Things to note
Customers will want to run backups and snapshot protection of between 7-20 days, the garbage collection will clean up out of retention items and junk files.

Automated maintenance activity will carry out a Health File System (HFS) check that generates a Checkpoint, this needs to be complete and valid to ensure backups are synced and recorded, including snapshot protection.









