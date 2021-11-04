# Storage

### Troubleshooting

It is important to check that the current consumed amount of the storage pool is below 84% and that subscribed storage is below 100%. This is because storage pools require 10-15% free capacity to perform maintenance tasks, such as garbage collection. The storage becomes critical after 85%.

Customer will want to run backups and snapshot protection between 7-20 days, the garbage collection will clean  up storage out of retention items and junk files.

Maintenance activity on storage will carry out a Health File System (HFS) check that generates a Checkpoint that needs to be complete and valid to ensure backups are synced and recorded, with snapshot protection.

When the scheduler state stops backups will not begin, there should be a specific time on when the backup window runs, for example between 1900-0700 hrs.