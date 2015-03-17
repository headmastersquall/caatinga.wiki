#Creating Backups

Creating backups on a regular basis is easy with Caatinga since it was designed to read it's configuration options from a [configuration file](https://github.com/headmastersquall/caatinga/wiki/Configuration).  Having this benefit relieves you of having to remember cryptic command line options to perform the main task the application was made for.  Once you have set your _backup_location_ in _caatinga.conf_, and any other options that apply to your needs, you are ready to register your backup location for use by Caatinga.


## Register the Backup Location

Caatinga requires the backup location to be registered as a safety measure to insure that backups are not accidentally created in a location they are not meant to be.  For example, if your backup drive was an external USB device and you forgot to mount it first, you would not want your backups to be created on the root file system and possibly use all your free space.

To register your backup location, use:

`$ caat -g`


## Creating a Backup

Now that our configuration file is setup to our liking and the backup location is registered for use by Caatinga, it's time to create our first backup.  The first backup that is created will take the most time since the entire file system will need to be copied to the backup media.  After this first backup is created, each subsequent backup that is ran will take a fraction of the time.  This is due it part from the fact that Caatinga is smart enough to see if a file has changed since it's last backup, and it it hasn't, a hard link is created instead of copying the file.  This will also save hard drive space on your backup media and allow several snapshots of your file system to be stored while consuming minimal disk space.

Backing up your system is as simple as running:

`$ caat`


## Deleting Backups

By default, old backups will be reduced by age to a frequency of daily then weekly. Daily backups are kept for 31 days before they are reduced to weekly.  Weekly backups will stick around until you decide to delete them, or until _max_images_ or _keep_days_ thresholds are met.  These to options are defined in the [configuration file](https://github.com/headmastersquall/caatinga/wiki/Configuration).

Deleting the oldest backup found in your backup media can be done with:

`$ caat -d`


## Cleaning up Expired Backups

When it is time for a backup to be removed, it is not deleted rite away.  Instead, the backup is marked to be deleted and Caatinga will delete these backups at the completion of the next successful backup.  In the event your backup drive reaches max capacity and a new backup cannot be created and some backups exist that are marked for deleting, you can manually clean these expired backups using:

`caat --clean`


## Being Verbose

By default, Caatinga is silent when it does it's job and no output will be printed to the screen.  It can be useful at times to see what is going on while a backup is being created.  Luckily, you can indicate that you would like to see the output by providing the verbose option:

`caat -v`