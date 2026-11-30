# Recovering Jellyfin

So... my Raspberry Pi got unplugged.

I opened my Jellyfin and it opened up to "Fatal Playback Error".

I figured out the problem... when the Pi loses power, the desktop sometimes re-mounts the SSD under a slightly different name (like `SSD1` instead of `SSD`), so Jellyfin can't find the files anymore.  
All you need to do is unmount and remount the ssd at the old name.

```
sudo systemctl stop jellyfin
sudo umount /media/YOUR-USER-NAME/YOUR-NEW-SSD-NAME
sudo mkdir -p /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
sudo mount /dev/sda1 /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
sudo systemctl start jellyfin
```
(It's `umount`, not `unmount`. Easy typo!)

Verify: 
```
ls /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
```

... It should have your folders and media in there.  

### Stop it from happening again
Set up the **automatic mount by UUID** at the bottom of [Connect SSD](2_Connect_SSD.md). Then the SSD always shows up at the same path, no matter what.  
(If you do that, point your Jellyfin libraries at the new path, e.g. `/mnt/ssd/YouTube`, and run a library scan.)

### Heads up:
The problem is that your playlists aren't saved anymore (your songs are still there though). You have to manually put them back.

In order to backup your playlists... back up your xml files.  
These are located here:  
```
/var/lib/jellyfin/data/playlists
```
Copy them to your SSD every once in a while:
```
sudo cp -r /var/lib/jellyfin/data/playlists /mnt/ssd/jellyfin-playlists-backup
```
Even better: Jellyfin has a built-in backup tool in newer versions (**Dashboard → Backups**) that saves your whole Jellyfin setup (users, libraries, playlists) to one file.
