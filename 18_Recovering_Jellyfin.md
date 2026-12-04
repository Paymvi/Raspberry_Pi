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

### If the SSD dies: move your media and trick Jellyfin
My SSD got damaged, so I put my music back on the SD card instead. The problem is that Jellyfin still looks for the music at the old SSD path.

Don't change the library path in Jellyfin! It would treat every song as brand new, and your playlists would break again.  
Instead, make a **symlink** (a shortcut) at the old path that points to the new folder. Jellyfin opens the old path and ends up in the new folder without knowing anything changed.

1. Find the old path. It's in **Dashboard → Libraries** (on mine it was `/media/YOUR-USER-NAME/<long-UUID>/Music`). You can also find it in the log:
```
grep -i "directory" /var/log/jellyfin/*.log | tail
```
2. Make a new home for your files and copy them back in (I used `/srv/extssd`, which is on the SD card):
```
sudo mkdir -p /srv/extssd
sudo chown $USER:$USER /srv/extssd
```
Then put your `Music` (and `YouTube`, etc.) folders inside it.

3. Let Jellyfin read them:
```
sudo chmod -R a+rX /srv/extssd
```
4. Make the symlink at the old SSD path (it points to the folder *above* `Music`, so all the libraries work):
```
sudo systemctl stop jellyfin
sudo ln -s /srv/extssd /media/YOUR-USER-NAME/<long-UUID>
sudo systemctl start jellyfin
```
(If that old path still exists as an empty folder, remove it first with `sudo rmdir /media/YOUR-USER-NAME/<long-UUID>`.)

5. Check that it worked:
```
ls /media/YOUR-USER-NAME/<long-UUID>/Music
```
6. In Jellyfin: **Dashboard → Libraries → Music → Scan Library**. Your songs should show up again.

⚠️ Now your media only lives on the SD card. SD cards die more easily than SSDs, so keep a copy somewhere else (laptop, USB stick, cloud).  
When you get a new SSD, copy the files onto it and change where the symlink points. Same trick, no playlists lost.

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
