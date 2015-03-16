#Configuration

A configuration file called _/etc/caatinga/caatinga.conf_ is used by the main executables _caat_ and _lscaat_. This file contains several options that are described below. These should appear as _option = value_ and only one option per line. Lines beginning with # define a comment and are ignored. 

**root**: The root directory of the system being backed up.  Defaults to /.

**backup_location**: Mount point of where the the backup drive is located. This is the only option that must be set before making a backup.

**hostname**: Used to provide an alternate hostname. Defaults to the systems hostname.

**backup_group**: Group name that backups are created for. Be sure to add users to this group that you want to grant access to the backup drive. This option should be set prior to registering a backup device to insure proper ownership is set.

**max_file_size**: Provide a size in MB. Files larger than this size will not be backed up.

**ignore**: If there is ever a file or directory you do not wish to backup, you may specify that here. This option can appear as many times in the file as needed--once per file/directory to be ignored (e.g., ignore = /dev). Glob patterns may also be used to ignore a group of files or directories.

**max_images**: Specifies the maximum number of backup images that will exist.  Backup count will be reduced to this number after a successful backup has completed.  Defaults to zero to represent unlimited images.[1]

**keep_days**: Specifies the number of days a backup image should be kept. After a successful backup has completed, any backup image older that this number of days will be deleted.  Defaults to zero to represent disabled.[1]

**reduce_backups**: Can be set to yes or no. If yes, the backups will be reduced by age to a frequency of daily then weekly. Daily backups are kept for 31 days before they are reduced to weekly.  Defaults to yes.

**pre_backup_hooks**: Defines a directory that contains scripts to be executed prior to a backup.[2]

**post_backup_hooks**: Defines a directory that contains scripts to be executed after a backup completes.[2]

**pre_restore_hooks**: Defines a directory that contains scripts to be executed prior to a restore.[2]

**post_restore_hooks**: Defines a directory that contains scripts to be executed after a restore completes.[2]

[1] It is recommended that you set either one or both of these options to avoid having your backup drive completely filling up.

[2] The pre and post hook options are available in case some setup and tear down requirements need to be met when performing a backup. For example, an lvm snapshot needs to be created, mounted, then destroyed, an SQL dump needs to run, the backup destination needs to be mounted and unmounted, etc... Each executable script in these directories will be ran in alphabetical order. In the event a script exits with a non zero exit status, any remaining scripts will not execute and the backup/restore will terminate.
