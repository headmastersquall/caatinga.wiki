#Create custom commands for backup/restore of users home directories

## Problem

You want to offer users on your machine the ability to perform quick regular backups of just their home directory without the overhead of a full system backup.

## Solution

### Create the configuration file

Create a [configuration](https://github.com/headmastersquall/caatinga/wiki/Configuration) file to be used by the home backups

    cd /etc/caatinga
    touch users.conf

Set the files permissions, and make sure your users are a part of the backup group

    chmod 644 users.conf
    chown root:backup users.conf


Edit the users.conf file and set the following options

    backup_location = /location/of/backup
    backup_group = backup
    ignore = /home/*/.mozilla/firefox/*/Cache
    max_images = 35
    reduce_backups = yes
    
_Note: If any pre or post hooks are needed for your user backups, be sure to add those to the users.conf file as well._

In this file, we set the _ignore_ option to prevent firefox cache from being backed up, since this folder can be large and isn't important.  Feel free to add more ignore lines as needed.  The _max_images_ option is set high enough to allow home backups to be performed on an hourly basis and keep enough backups for about a month.

### Configure Aliases

To create our custom _caatinga_ commands for our home backups, we will set up some aliases to do the job. Store the aliases in _/etc/profile_, or create an executable file called _/etc/profile.d/caatinga-homes.sh_ to make the aliases available to all users.

    alias hcaat="caat --hostname=$USER-home --root=$HOME --config=/etc/caatinga/users.conf"
    alias hlscaat="lscaat --hostname=$USER-home --root=$HOME --config=/etc/caatinga/users.conf"

### Register User Backups

Since caatinga sets permissions to the backup directories when registering a backup, this must be done as the root user to avoid errors from the OS.  This command will have to be repeated for each user you want to allow to use the new alias commands we created. Substitute "myuser" with the actual user name.

    sudo caat --register --hostname=myuser-home

Now that your users have a registered caatinga backup they can use, all they need to do is run _hcaat_ to [backup](https://github.com/headmastersquall/caatinga/wiki/CreatingBackups) all the data in their home directory and _hlscaat_ to [restore](https://github.com/headmastersquall/caatinga/wiki/Restore) files from their backup.

## Discussion

Even though caatinga backups are quick, giving the user their own ability to run frequent backups as often as they choose can further help prevent loss of data.  You also give them the ability to have a more detailed history of their files if they are working on important projects, such as a novel or a school essay.