TODO: Insert sample output.

#Restoring Data

What good is backing up your data if there is no way to get to it when you need it most?  Caatinga includes a command called _lscaat_ that is used for viewing the contents of your backups and restoring data.  Before any data can be restored, you need to know what exists in your backup drive.  Lets start by examining what has been backed up and how many versions of the file(s) are available.


## Examining Backed up Data

Exploring data that has been backed up is based on your current working directory.  When working with data in your backup, you do not specify a path to examine or restore from since you are already at the desired location.  For example, if you wanted to list files that were backed up from you /etc directory, you would first run _cd /etc_ and then proceed to use _lscaat_ to finish your work.

Listing files is similar to using the _ls_ command on the command line to view information about files in your current directory.  In fact, _ls_ is the sub-command we will use to view our information:

`$ lscaat ls`

or

`$ lscaat list`

The output displays the _Backup id_, _owner_, _group_, _file size_, _last modified date_, and the _name_.

By default, every item from every backup image is displayed and is identified by a backup id number.  If you have many backup images, this output can become quite large and difficult to find what you need.  If you know the name of the item you are looking for, it can be provided as either the complete name, or including wildcards in quotes.  Lets take a look at some examples:

Listing all revisions of the passwd file.

`$ lscaat ls passwd`

or a wild card can be used

`$ lscaat ls "*swd"`

We can see all versions of the passwd file contained in the backup from the first example.  A few other files in the second output were matched from the wildcard, including the gpasswd file.

Files can also be listed from a specific backup id instead of listing all of them from your backup device.  If you know the backup id of which version of your data you want to examine, you can list items that only exist in that backup image:

`$ lscaat ls from backup 12`

Since we are still in the /etc directory, we can see all the files that are contained in backup 12 for the current directory.


## Restoring Data

Now we know how to peek at what is contained in our backup device, we can use that information to restore one or more files/directories to our current working directory.  Lets assume our passwd file has been corrupted and we want to restore the latest version from the backup.  This can be done using:

`$ lscaat restore passwd`

Notice that no backup id was provided.  When no backup id is provided, it is assumed you meant to restore from the most recent backup, since you would normally want the latest version anyways.  Just as with the list option, you can specify a backup id and restore a specific version of a file by including the backup id:

`$ lscaat restore passwd from backup 12`

When restoring a file that already exists, you will receive a prompt to confirm that you want to overwrite the file.  But, what if you wanted to leave the original file intact and not replace it with the backed up version?  This problem can be solved by including a new name for the item you are restoring using the _as_ option:

`$ lscaat restore passwd from backup 12 as passwd_old`

The _lscaat_ command can be used to restore more than one file at a time by using wildcards in quotes instead of just providing a single file name.  Directories and symbolic links can also be restored in the same way.

_Note: Permissions, ownership and access times for each item is preserved during the backup/restore process.  If you receive an error during restore regarding changing ownership, you will need to perform the restore as root for ownership to properly be updated._


## Viewing a Diff

In addition to being able to list files and view their access times and file size, _lscaat_ provides a way to perform a _diff_ on a file without having to restore it first.  To view changes to our passwd file compared to the latest version in our backup, use:

`$ lscaat diff passwd`

or specify a version

`$ lscaat diff passwd from backup 4`

This will output the entire file and include diff markers at the beginning of any line that has changed.  This is a great way to quickly know if this is the version you need to restore or not.


## Removing Files

Items that have been backed up can be removed from the backup device to free up space, or to completely purge a document that must be removed from your system.  When removing one or more items from your backup, the backup id must be provided in order to specify exactly what version to remove:

`$ lscaat rm passwd_old from backup 10`

or

`$ lscaat remove passwd_old from backup 10`

You can also remove all versions of a file instead of having to remove each of them one at a time:

`$ lscaat rm passwd_old from all`

_Note: Removing a singe item from the backup device may not recover any free space if it has been hard linked to another version.  In order to use the rm option to delete files to recover space, be sure to remove all identical versions of that file, or use the all option._


## Viewing What has Changed

Another way to get information regarding the current state of your system and what has been backed up is by asking what has changed since your last backup.  This is easy to accomplish by using:

`$ lscaat changes`

or specify a version

`$ lscaat changes from backup 7`


## Getting Information About your Backup Device

It is wise to monitor your systems usage and make sure your backups are being ran as you expect.  _lscaat_ offers an _info_ option to provide you with information about your backups to help you monitor their state.  This is done with:

`$ lscaat info`


## Getting Help

Each of the sub-commands we just talked about have additional help available directly from the _lscaat_ command and via _man lscaat_.  Use the _help_ option by itself to get basic usage:

`$ lscaat help`

and view help regarding a specific command by including it after the help command:

`$ lscaat help restore`


## Other Command Switches

Each of the command switches that are available to the _caat_ command when [creating backups](https://github.com/headmastersquall/caatinga/wiki/CreatingBackups) are also available to _lscaat_.  For example, you can view information for your backups being created as the hostname of school-usb on the same backup device.

`$ lscaat info -n school-usb`

or

`$ lscaat info --hostname=school-usb`