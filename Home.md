#Caatinga

Caatinga is a command line backup program written in Python.

##How It Works

When you backup your system, the entire file system is backed up and stored as a date/time stamped snapshot.  This allows several versions of your file system to exists and enables you to go back in time and restore previous versions of files.  When a backup is being made, the files that have not been changed since the previous backup are simply hard linked.  This causes backups to execute very quickly and consume a minimal amount of disk space.

Backups are also organized by the systems hostname.  This allows for more than one system to use the same backup drive.

##Backing Up Your System

Backups will be created on any mounted drive that is formatted in a standard Linux file system.  This drive can be an internal backup drive or external USB drive.  After you have configured a drive to be used by Caatinga, simply call _caat_ as root to create a full system backup.

##Restoring Your Data

Use the _lscaat_ program that installs as part of Caatinga to restore files from a backup.  This program can also be used for listing files, deleting files from your backups, displaying information about your backups, and view changes in your file system since the last backup.

Using the _lscaat_ utility is very easy to learn and remember.  The commands are written in a similar way that you would normally speak.  For example, if you were in your home directory and needed to restore a file called _book.txt_, this can be done by entering:

`$ lscaat restore book.txt`

If you wanted to restore a specific version of this file from your backups, you will first want to use _lscaat ls_ to list the files found in your backups.  This listing will include a backup id, type of file, owner, group, file size, last modified date and the file name.  Lets say the version of the file we want to restore resides in backup id of 12.  To restore this file use:

`$ lscaat restore book.txt from backup 12`

In some cases an old version of a file needs to be restored but you don't want to override the existing file.  This can easily be done using the _as_ option when restoring the file.  Continuing from the previous example, lets restore the file as book.txt.old:

`$ lscaat restore book.txt from backup 12 as book.txt.old`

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

Please refer to the [Documentation](https://github.com/headmastersquall/caatinga/wiki/Documentation) page for details on all the options in caatinga.conf and where to find further information.