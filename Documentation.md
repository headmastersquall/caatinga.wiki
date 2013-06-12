# Documentation

This page covers the options found in the caatinga.conf configuration file and shows where to find the complete documentation.

## Configuration File Options

A configuration file called /etc/caatinga/caatinga.conf is used by the main executables _caat_ and _lscaat_.  This file contains several options that are described below.  These should appear as `option = value` and only one option per line.  Lines beginning with # define a comment and are ignored. 

**root:** The root directory of the system being backed up (defaulted to /).

**hostname:** Used to provide an alternate hostname.  Defaults to the systems hostname.

**backup_location:** Mount point of where the the backup drive is located.  This is the only option that must be set before making a backup.

**drive_percentage:** After a backup is performed, this value will be compared with the percentage of used space on the backup drive.  Old backups will be deleted until the free disk percentage is less than the specified drive percentage.

**max_file_size:** Provide a size in MB.  Files larger than this size will not be backed up.

**backup_group:** Group name that backups are created for.  Be sure to add users to this group that you want to grant access to the backup drive.  This option should be set prior to registering a backup device to insure proper ownership is set.

**reduce_backups:** Can be set to yes or no.  If yes, the backups will be reduced by age to a frequency of daily then weekly.  Daily backups are kept for 31 days before they are reduced to weekly.

**ignore:** If their is ever a file or directory you do not wish to backup, you may specify that here.  This option can appear as many times in the file as needed--once per file/directory to be ignored (eg. `ignore = /dev`).  Glob patterns may also be used to ignore a group of files or directories.

**pre_hooks** Defines a directory that contains scrips to be executed prior to a backup.  Each executable script in this directory will be ran in alphabetical order.  In the event a script exits with a non zero exit status, any remaining scripts will not execute and the backup will terminate.

**post_hooks** Defines a directory that contains scrips to be executed after a backup completes.  Each executable script in this directory will be ran in alphabetical order.  In the event a script exits with  a non zero exit status, any remaining scripts will not execute and the backup will terminate.

Note: The pre_hooks and post_hooks options are available in case some setup and tear down requirements need to be met when performing a backup.  For example, an lvm snapshot needs to be made and destroyed, an SQL dump needs to run, the backup destination needs to be mounted and unmounted, etc...

## Further Reading
Both caat and lscaat programs are very configurable and easy to use.  Their options are described in the following man pages and help options:

  * man caat(1)
  * man lscaat(1)
  * man caat.conf(5)
  * caat --help
  * lscaat help