Welcome to the ElectricSheepPi wiki!


# Add external harddrive as sheep storage

To add more storage to my electricsheep Pi4 i added an old 500GB USB drive to my pi and changed the following settings / configuration.

1. First you need to connect to your Pi via ssh using terminal application (putty on windows for example)

2. create mount point
`sudo mkdir -p /mnt/esheep`

3. figure out where your (thumb)drive is located
`lsblk`

(my drive was formatted as ext4 beforehand and is /dev/sda1)

4. mount your harddisk manually 
`mount /dev/sda1 /mnt/esheep`

5. modifiy /etc/fstab so the drive gets mounted at boottime.
`sudo nano /etc/fstab`

Put in a new line something like this:
/dev/sda1       /mnt/esheep     ext4    defaults,auto   0       1

(your drive / format / mountpoint might vary)

6. edit electricsheep configuration file
`nano /home/pi/.electricsheep/ElectricSheep.cfg`

change ["sheepdir"]="here goes your path" to your newly created directory.

7. you might want to copy everything from your old content directory over to the newly created one.
`cp -apv /home/pi/.electricsheep/content/* /mnt/esheep/electricsheep/content`

8. reboot your Pi to test changes.
`sudo reboot`