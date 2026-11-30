# yt-dlp (download YouTube videos/audio)

Install the official yt-dlp binary (the version in `apt` is usually too old and breaks with YouTube)
```
sudo apt update
sudo apt install curl ffmpeg -y
sudo curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_linux_aarch64 -o /usr/local/bin/yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp
```
- `ffmpeg` is needed to merge video + audio and to convert to mp3
- `yt-dlp_linux_aarch64` is the standalone build for 64-bit ARM (the Pi 5). It doesn't need Python.

Breakdown of curl command:
- `curl` is a tool for downloading content from the internet
- `-L` means to follow redirects if the URL redirects somewhere else
- `https:...` is the link to the binary file
- `-o /usr/local/bin/yt-dlp` means 'save the downloaded file as this file name in this location'
    - Note: since `/usr/local/bin` is in your system's $PATH, you can run `yt-dlp` from anywhere (and the downloaded videos will show up in whatever folder you're in)


check with:
```
yt-dlp --version
```

### Keep it updated!
YouTube changes things all the time, so if downloads suddenly break, update first:
```
sudo yt-dlp -U
```

### YouTube needs a JavaScript runtime now
Newer versions of yt-dlp need a JavaScript runtime (Deno is the recommended one) to fully work with YouTube. If you see warnings about a missing JS runtime or formats being missing, install Deno:
```
curl -fsSL https://deno.land/install.sh | sh
```
Then close and reopen the terminal.


### Examples
To make an mp3... go to the folder you want the file to show up in and: 
```
yt-dlp -x --audio-format mp3 "YOUR-LINK-HERE"
```

To download a video as an mp4 that plays everywhere (great for [Jellyfin](8_Jellyfin.md)):
```
yt-dlp -S "vcodec:h264,res:1080,acodec:aac" --merge-output-format mp4 "YOUR-LINK-HERE"
```
