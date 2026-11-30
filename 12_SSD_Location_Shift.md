# SSD Location Shift

Okay so update: I thought I knew where the SSD was mounted but I was incorrect lol

When you plug a drive in on the desktop, Raspberry Pi OS mounts it automatically at `/media/YOUR-USERNAME/NAME-OF-SSD`, not at `/mnt/ssd`.

Run:
```
lsblk
```

This is a sample of what it should kinda look like:
```
NAME        MAJ:MIN  RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 465.8G  0 disk
└─sda1        8:1    0 465.8G  0 part /media/YOUR-USERNAME/NAME-OF-SSD
mmcblk0     179:0    0  59.5G  0 disk
├─mmcblk0p1 179:1    0   512M  0 part /boot/firmware
└─mmcblk0p2 179:2    0  59.0G  0 part /

```

And then look at the "MOUNTPOINTS" column where `sda1` (your ssd) is.  
That is where you want to put the files you want in your SSD.

<br>

Unfortunately I thought my ssd was in `/mnt/ssd` so in my past tutorials I was referring to this.  
Just take that into account when reading!  

**Better fix:** set up the automatic mount at the bottom of [Connect SSD](2_Connect_SSD.md). Then the SSD is *always* at `/mnt/ssd` and the old tutorials work as written. (The `/media/...` name can also change after the Pi gets unplugged. See [Recovering Jellyfin](18_Recovering_Jellyfin.md).)

To move files, use:
```
sudo mv [original path] [updated path]
```

I am currently doing this with my files from `/mnt/ssd` and now I am putting it in the new path


Now how can I see used, available, and total for EVERY drive:
```
df -h
```
df = disk free
-h = human readable (Show sizes in KB/MB/GB instead of bytes)
