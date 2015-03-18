#Creating Backups

Creating backups on a regular basis is easy with Caatinga since it was designed to read it's configuration options from a [configuration file](https://github.com/headmastersquall/caatinga/wiki/Configuration).  Having this benefit relieves you of having to remember cryptic command line options to perform the main task the application was made for.  Once you have set your _backup_location_ in _caatinga.conf_, and any other options that apply to your needs, you are ready to register your backup location for use by Caatinga.


## Register the Backup Location

Caatinga requires the backup location to be registered as a safety measure to insure that backups are not accidentally created in a location they are not meant to be.  For example, if your backup drive was an external USB device and you forgot to mount it first, you would not want your backups to be created on the root file system and possibly use up all of your free space.

To register your backup location, use:

`$ caat -g`

or

`$ caat --register`


## Creating a Backup

Now that our configuration file is setup to our liking and the backup location is registered for use by Caatinga, it's time to create our first backup.  The first backup that is created will take the most time since the entire file system will need to be copied to the backup media.  After this first backup is created, each subsequent backup that is ran will take a fraction of the time.  This is because Caatinga is smart enough to see if a file has changed since it's last backup, and if it hasn't, a hard link is created instead of copying the file.  This will also save hard drive space on your backup media and allow several snapshots of your file system to be stored while consuming minimal disk space.

Backing up your system is as simple as running:

`$ caat`


## Deleting Backups

By default, old backups will be reduced by age to a frequency of daily then weekly. Daily backups are kept for 31 days before they are reduced to weekly.  Weekly backups will stick around until you decide to delete them, or until _max_images_ or _keep_days_ thresholds are met.  These to options are defined in the [configuration file](https://github.com/headmastersquall/caatinga/wiki/Configuration).

Deleting the oldest backup found in your backup media can be done with:

`$ caat -d`

or

`$ caat --delete-oldest`


## Cleaning up Expired Backups

When it is time for a backup to be removed, it is not deleted rite away.  Instead, the backup is marked to be deleted and Caatinga will delete these marked backups at the completion of the next successful backup.  In the event your backup drive reaches max capacity and a new backup cannot be created and some backups exist that are marked for deleting, you can manually clean these expired backups using:

`$ caat --clean`


## Being Verbose

By default, Caatinga is silent when it does it's job and no output will be printed to the screen.  It can be useful at times to see what is going on while a backup is being created.  Luckily, you can indicate that you would like to see the output by providing the verbose option:

`$ caat -v`

or

`$ caat --verbose`


## Using an Alternate Configuration File

Each time a backup or [restore](https://github.com/headmastersquall/caatinga/wiki/Restore) operation is performed, Caatinga will look for a file called caatinga.conf in four different locations for it's primary [configuration](https://github.com/headmastersquall/caatinga/wiki/Configuration) settings.  It will first look in the current working directory, then in the same location as the main executable, next in /etc/caatinga, and finally /usr/local/etc/caatinga.  If a configuration file cannot be located, an error message will be presented.

If you are only running backups for your main system, using the primary configuration file will handle your needs.  However, there may come a time where another configuration is desired such as, backing up your usb flash drive, or just a specific directory.  In these cases, you can specify an alternate configuration file to be read by using:

`$ caat -c /path/to/my/file.conf`

or

`$ caat --config=/path/to/my/file.conf`


## Overriding Config Options

The [configuration file](https://github.com/headmastersquall/caatinga/wiki/Configuration) we talked about earlier contains all the options needed for Caatinga to perform a backup or [restore](https://github.com/headmastersquall/caatinga/wiki/Restore) operation.  Several of these settings can be overridden via command line switches, including: the backup location, the root filesystem, and the host name.  Being able to alter these values at the command line opens up a wide variety of options that would allow you to use one primary configuration as a default setup, then create custom commands that pass these options for performing backups for different scenarios.


### Using an Alternate Root Location

Specify the location of the root file system to be backed up.  Use this to backup a root file system of a mounted drive, or usb flash drive.

`$ caat -r /mnt/sdb2`

or

`$ caat --root=/mnt/sdb2`

### Using an Alternate Host Name

If a host name is not specified in the configuration file, or provided as a command line option, the system host name will be used when creating a backup.  Backups are organized in the backup destination by host name.  This allows multiple machines, or root file systems, to be backed up to the same backup media without conflicting with each other.  At any time you specify an alternate root location, it is highly recommended to also provide an alternate host name for storing this file system to prevent backups from multiple systems from overwriting each other.  Provide an alternate host name with:

`$ caat -n school-usb`

or

`$ caat --hostname=school-usb`


### Using an Alternate Backup Destination

Redundancy is always a good thing when it comes to backups.  As it is, Caatinga will potentially store dozens of copies of each file in your system within the backup device.  By simply providing an alternate backup destination, you can create backups to more than one backup device mounted to your machine.  This is a great way to maintain a removable device for use as an off site backup.  Specify an alternate backup destination using:

`caat -b /mnt/offsite`

or

`caat --backup-location=/mnt/offsite`


## Help

Each of these options can be easily found using the built in help option or by accessing the manual pages via _man caat_.

`caat -h`

or

`caat --help`


## What else can I do?

Check out the [recipes](https://github.com/headmastersquall/caatinga/wiki/Recipes) page for cool and exciting ways to customize Caatinga and have it bend to your will and extend it's capabilities.
