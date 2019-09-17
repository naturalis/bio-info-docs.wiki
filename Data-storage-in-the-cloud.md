# Option 1: Google Drive

If you are only interested in sharing and moving data around by pointing and clicking then this is the obvious choice right now. Note that the high-mem cluster has [gdrive](https://github.com/gdrive-org/gdrive) installed.

# Option 2: Cloud volumes

(Note that there is also a [concise how to](https://github.com/naturalis/openstack-docs/wiki/Howto:-Creating-and-using-Volumes-on-a-Linux-instance) provided by the ICT dept. describing the same steps)

If you want programmatic access (e.g. from scripts or command line programs) then it makes sense to make a 'data volume' in the open stack cloud. This functions more or less as a virtual USB drive that you can connect to different instances. Here now follows a quick step by step for how to do this:

1. Within your OpenStack project, click the 'Volumes' menu item on the left (under 'Compute')
2. Click the button '+ Create Volume'
3. Give the volume i) a name, ii) a description, and iii) assign the size (don't max out the project quota, this gives errors). Leave the rest as is and click 'Create Volume'
4. Under the 'Actions' drop-down menu for the volume, select 'Manage Attachments' 
5. Select the instance you want to connect to. Under 'ATTACHED TO' it will now give the path in the instance, e.g. /dev/vdb
6. On the command line in your instance, check if the volume has become available, i.e. `sudo fdisk -l`, which might give:
```
Disk /dev/vda: 60 GiB, 64424509440 bytes, 125829120 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xa115eea8

Device     Boot Start       End   Sectors Size Id Type
/dev/vda1  *     2048 125829086 125827039  60G 83 Linux


Disk /dev/vdb: 64 MiB, 67108864 bytes, 131072 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000


Disk /dev/vdc: 900 GiB, 966367641600 bytes, 1887436800 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```
Notice how there is /dev/vdb, which is only 64MiB, but also /dev/vdc, having 900GiB (the amount I assigned in this example). _So that's the one we actually want_.

7. Now format the device: `sudo fdisk /dev/vdc`
    - Press n to create a new disk partition.
    - Press p to create a primary disk partition.
    - Press 1 to denote it as 1st disk partition.
    - Press ENTER twice to accept the default of 1st and last cylinder.
    - Press w to write and quit.
8. Create the filesystem in the /dev/vdc partition by `sudo mkfs.ext4 /dev/vdc` (hit 'y' to confirm)
9. Create a location ('mount point') to which the drive will be attached, e.g. `mkdir /home/ubuntu/data`
10. Mount the drive: `sudo mount /dev/vdc /home/ubuntu/data`
11. Give the drive to the ubuntu user: `sudo chown ubuntu /home/ubuntu/data`

# Option 3: Dino

First things first, how to connect to dino on OSX?

1. Go to Finder, select "Go" ("Ga") from the top menu and select "Connect to server" ("Verbind met server")
2. As the address, enter `smb://nnm.local` and click connect
3. Select "Registered user" ("Geregistreerde gebruiker") and enter your normal user + password credentials
4. Select the "DINO" volume from the list of available volumes

How to connect to dino on the high mem cluster?

`mount_dino -u <user> -p <pass> -m <mountpoint>`

- -u is your normal user name, e.g. rutger.vos
- -p is your log on password
- -m is a mount point, i.e. a folder that will become the shortcut to the DINO