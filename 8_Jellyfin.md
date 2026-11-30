# Jellyfin (your own Netflix)

## Part 1 - Prepare Your Raspberry Pi (5)
You need
- Raspberry Pi 5
- SSD (recommended, not SD card). See [Connect SSD](2_Connect_SSD.md). Set up the **automatic mount** at the bottom of that page, otherwise Jellyfin can lose track of your media after a reboot (see [Recovering Jellyfin](18_Recovering_Jellyfin.md))
- Ethernet (recommended)
- Raspberry Pi OS 64-bit (Lite or Desktop, doesn’t matter)

Update system first:
```
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```


## Part 2 - Install Jellyfin (official ARM64 repository)
1. Run Jellyfin's official install script  
This adds the Jellyfin repo + key and installs Jellyfin in one go:
```
curl -fsSL https://repo.jellyfin.org/install-debuntu.sh | sudo bash
```
(If you'd rather read a script before running it: `curl -fsSL https://repo.jellyfin.org/install-debuntu.sh -o jellyfin.sh`, open it with `nano jellyfin.sh`, then `sudo bash jellyfin.sh`.)

2. Make sure the server starts on boot
```
sudo systemctl enable --now jellyfin
```
3. Check that it's running
```
systemctl status jellyfin
```
Then open this in a browser:
```
http://<PI-IP>:8096
```
(Find `<PI-IP>` with `hostname -I`.) The first time, it walks you through making an admin account.

<img src="./img/pi-jellyfin-1.jpg" alt="pi screen" width="400"/>  

## Part 3 - Make a media library for YouTube Videos
If you haven't already, install yt-dlp by following [the yt-dlp page](13_ytdlp.md) (the `apt` version is usually out of date and breaks with YouTube).  
This is how you are going to get the videos from youtube into .mp4 or .webm

Now in Jellyfin go to **Dashboard → Libraries → Add Media Library**...

1. Library type
Choose "Home Videos & Photos"  
Why not “Movies” or “TV Shows”?  
- YouTube videos usually don’t match movie databases
- And they are not in S01E01 format
Home Videos = perfect category for random videos.

2. Display Name... put `YouTube`

3. Content Folder
Navigate to the folder you will put your videos in.  
Mine looks like:
```
/mnt/ssd/YouTube
```
(Because that is my mounted SSD... instructions on how to mount an SSD is also in this github repo)
Anyway, choose the folder and choose "Ok".  
This tells Jellyfin where to scan for files

<br>

<img src="./img/pi-jellyfin-2.jpg" alt="pi screen" width="400"/>  
<br>

4. Check & Uncheck  
This is the optimized setup for minimal CPU load, correct thumbnails, and not breaking it  

✔️ Enable the library  
❌ Display the photos  
❌ Prefer embedded titles over filenames  
✔️ Enable real-time monitoring  
❌ METADATA SAVERS [uncheck everything]  
✔️ Embedded Image Extractor  
✔️ Screen Grabber  
❌ Save artwork into media folders  
✔️ Enable trickplay image extraction  
❌ Extract trickplay images during the library scan  
❌ Save trickplay images next to media  
❌ Enable chapter image extraction  
❌ Extract chapter images during the library scan  

5. Putting the files into the main folder `/mnt/ssd/YouTube`
What is tricky about this whole process is the permissions.  
Jellyfin runs as its own user called `jellyfin`, and it needs to be able to **read** the folder. You need to be able to **write** to it.

The easy way: you own the folder, and everyone (including Jellyfin) can read it:
```
sudo chown -R $USER:$USER /mnt/ssd/YouTube
sudo chmod -R a+rX /mnt/ssd/YouTube
```
(`$USER` gets filled in with your username automatically. It's the same thing `whoami` prints.)  
`a+rX` = everyone can read files and open folders, but only you can change them. Now you can drop videos in without switching ownership back and forth.

⚠️ If your SSD is auto-mounted under `/media/YOUR-USERNAME/...` instead of `/mnt/ssd`, Jellyfin also needs permission to get *into* that folder:
```
sudo setfacl -m u:jellyfin:rx /media/$USER
```

6. Library Scan (important!)
```
Dashboard → Libraries → YouTube → Scan Library
```
If things still look stuck:
```
sudo systemctl restart jellyfin
```
Then refresh

## Part 4 - Enable Remote Streaming (Tailscale)
This is needed so you can watch your Jellyfin away from home
```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Then Jellyfin URL becomes:
```
http://<your-tailscale-ip>:8096
```
(Find it with `tailscale ip -4`.)  
This allows:
- secure remote access
- no port forwarding
- no DNS
- accessible anywhere
Highly recommended.

<br>
<img src="./img/pi-jellyfin-3.jpg" alt="pi screen" width="400"/>  

So you log in to prove you are who you are.  
Then you can connect your other devices (install the Tailscale app on your phone/laptop and log in with the same account).  

What is going on here?
You created a **private, encrypted network** that ONLY your devices can join.
This is called a **Tailnet**.  
It is like your own secret wifi. Your raspberry pi is now part of that private network.


## Part 5 - Hardware Acceleration (leave it OFF on the Pi 5)
I originally wanted to turn on hardware acceleration, but it turns out:
- The Pi 5 has **no hardware video encoder** at all (the Pi 4 had one, the Pi 5 dropped it)
- Jellyfin no longer supports the Pi's video hardware anyway

So in **Dashboard → Playback → Transcoding**, keep **Hardware acceleration = None**.

<img src="./img/pi-jellyfin-transcoding.png" alt="Jellyfin transcoding settings with hardware acceleration set to None" width="600"/>  

The real trick is to **avoid transcoding completely**. If your videos are already in a format the device can play, Jellyfin just sends the file as-is ("Direct Play") and the Pi barely does any work. The safest format is **MP4 with H.264 video + AAC audio**.

## Part 6 - Converting videos so they Direct Play
This is how you convert from `.webm` (what YouTube often gives you) to `.mp4`:
```
sudo apt install ffmpeg -y
ffmpeg -i yourfile.webm -c:v libx264 -crf 22 -preset veryfast -c:a aac yourfile.mp4
```
- `-c:v libx264` = re-encode the video to H.264 (plays on everything; takes a while on a Pi)
- `-c:a aac` = convert the audio to AAC

If the video is **already H.264** (check with `ffprobe yourfile.mkv`), you can skip re-encoding the video, which is almost instant:
```
ffmpeg -i yourfile.mkv -c:v copy -c:a aac yourfile.mp4
```
(`.webm` files are usually VP9 or AV1 video, which is why the first command re-encodes instead of copying.)

Even easier: make yt-dlp download an MP4-friendly version in the first place:
```
yt-dlp -S "vcodec:h264,res:1080,acodec:aac" --merge-output-format mp4 "YOUR-LINK-HERE"
```
