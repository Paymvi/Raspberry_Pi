So... my Raspberry Pi got unplugged.

I opened my Jellyfin and it opened up to "Fatal Playback Error".

I figured out the problem... it renames your ssd to soemthing slightly different.  
All you need to do is unmount and remount the ssd.

```
sudo systemctl stop jellyfin
sudo unmount /media/YOUR-USER-NAME/YOUR-NEW-SSD-NAME
sudo mkdir -p /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
sudo mount /dev/sda1 /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
```
Verify: 
```
ls /media/YOUR-USER-NAME/YOUR-OLD-SSD-NAME
```

... It should have your folders and media in there.  

### Heads up:
The problem is that your playlists aren't saved anymore (your songs are still there though). You have to manually put them back.

In order to backup your playlists... back up your xml files.  
These are located here:  
```
var/lib/jellyfin/data/playlists
```