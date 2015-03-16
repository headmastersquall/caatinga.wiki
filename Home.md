#Caatinga

Caatinga is a command line backup program written in Python.

##How It Works

When you backup your system, the entire file system is copied and stored as a date/time stamped snapshot.  This allows several versions of your file system to exists and enables you to go back in time and restore previous versions of files.  When a backup is being made, the files that have not been changed since the previous backup are simply hard linked.  This causes backups to execute very quickly and consume a minimal amount of disk space.

Backups are also organized by the systems hostname, allowing for more than one system to use the same backup drive.

##Backing Up Your System

Backups will be created in the _backup_location_ as defined in _caatinga.conf_.  This location must be formatted in a standard Linux file system that supports hard links (eg. ext3).  This drive can be an internal backup drive, external USB drive, nfs or ssh/fuse mounted location, or even on the same drive as the root file system, although not recommended.  After you have configured a drive to be used by Caatinga, simply run the _caat_ command to create a new snapshot.

The _caat_ command provides many options for [creating backups](https://github.com/headmastersquall/caatinga/wiki/CreatingBackups) as well as some administration options.

##Restoring Your Data

Use the _lscaat_ program that installs as part of Caatinga to [restore](https://github.com/headmastersquall/caatinga/wiki/Restore) files from a backup.  This program can also be used for listing and deleting files from your backups, displaying information about your backups, and view changes in your file system since the last backup.

To see _lscaat_ in action, lets restore a file called _book.txt_, by entering:

`$ lscaat restore book.txt`

You can also provide a backup ID to restore a specific version of this file from your backups, you will first want to use _lscaat ls_ to list the files found in your backups.  This listing will include a backup id, type of file, owner, group, file size, last modified date and the file name.  For this example, the version of the file we want to restore resides in backup id of 12:

`$ lscaat restore book.txt from backup 12`

A file can be restored to a different name and avoid overwriting the existing file by using the _as_ option when restoring the file:

`$ lscaat restore book.txt from backup 12 as book.txt.old`

The _lscaat_ command provides many options to help you [restore](https://github.com/headmastersquall/caatinga/wiki/Restore) exactly what you need.  Other options are available for finding out what has [changed](https://github.com/headmastersquall/caatinga/wiki/Restore) in a directory since the last backup, or viewing a diff of a particular file.

##Installation

Caatinga requires Python version 2.6, 2.7 or 3.x to run.

1.  Extract the downloaded archive, or clone this repository

`$ tar -xvf caatinga-X.X.X.tar.gz`

2.  Change to the extracted directory

`$ cd caatinga-X.X.X`

3.  As root, run the install command 

`# python setup.py install`

4.  Rename the sample configuration file:

`# cd /etc/caatinga`

`# mv caatinga.conf.sample caatinga.conf`

5.  Edit the configuration file and set the *backup_location* to where your backup drive will be mounted.

6.  Optionally set the *backup_group* to allow normal users to access their backed up files.

7.  Make sure your backup drive is mounted.

8.  Register the *backup_location*, found in caatinga.conf, as a backup device to be used

`# caat --register-backup`

9.  Run caat from the console.

`# caat`

##Help

Please refer to the [configuration](https://github.com/headmastersquall/caatinga/wiki/Configuration) page for details on all the options in caatinga.conf and where to find further information.