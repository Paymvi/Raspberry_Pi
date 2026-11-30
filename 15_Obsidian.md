# Obsidian
Obsidian is a local-first, markdown-based knowledge system.
Think of it as a personal “second brain” where every note is just a .md file stored on your computer.

It’s basically:
- A folder full of markdown files
- an insanely powerful editor
- graph view
- plugins that let you turn it into whatever you want (wiki, todo manager, Zettelkasten, code vault, academic research hub, planner, etc.)

It's lightweight, fast, and extremely customizable.


## Install with Pi-Apps (GUI installer for ARM)

Since you’re on a Pi, there’s a “Pi-Apps” GUI that installs Obsidian for ARM64 for you (handles paths/menu entries/updates etc). 

Install Pi-Apps:
```
wget -qO- https://raw.githubusercontent.com/Botspot/pi-apps/master/install | bash
```

Then:

1. Open Pi-Apps from your menu
2. Go to Office → Obsidian → Install

(Alternative: Obsidian has an official **ARM64 AppImage** on https://obsidian.md/download if you don't want Pi-Apps.)


---


# How to have remote access to your Obsidian Files?
(If you want to have your laptop edit for example even if the files are on the pi)

Here are your options:
- **Option 1: Syncthing over Tailscale** ← the one I use
    - Free
    - Completely encrypted (Tailscale uses WireGuard under the hood)
    - Zero firewall or port-forward headaches
    - Works over mobile data
    - Works anywhere in the world
    - No vendor lock in
- **Option 2: Obsidian Git Plugin**
    - Good for version history (but not real time sync)
- **Option 3: Official Obsidian Sync (paid)**
    - I don't recommend because it costs money and is not self hosted (which ruins the point)

## I will be going over Syncthing + Tailscale

Prerequisite: Put tailscale on all your devices
(Directions on how to do this are in [Part 4 of Jellyfin](8_Jellyfin.md#part-4---enable-remote-streaming-tailscale))

### FIRST: Install Syncthing on the Pi
```
sudo apt install syncthing -y
systemctl --user enable --now syncthing
```
- The second line makes Syncthing run in the background and **start automatically** every time you log in (better than `syncthing &`, which stops when you close the terminal).
- Now open `http://127.0.0.1:8384` in your browser on the Pi.

This is what the Syncthing page looks like. Notice the red "Danger!" warning. That's because there's no password yet. We fix that below.

<img src="./img/pi-syncthing-home.png" alt="Syncthing web UI home page" width="600"/>

Syncthing's web UI **by default only listens to localhost** for safety.
Your tailscale IP will not work because of this... it is not configured to allow remote access.

To fix this you need to allow Syncthing to listen on Tailscale
1. Go to:  
Actions -> Settings -> GUI  
2. Then change the "GUI Listen Address" field to this:  
```
0.0.0.0:8384  
```
This means "Accept connections on any network interface this machine (the pi) has." This includes:
- your Pi's local network IP
- your Pi's localhost
- your Pi's Tailscale IP

It is still protected... by tailscale, by the username and password, and by encryption

3. Then (IMPORTANT) Set a GUI Authentication User + Password, then **Save**

<img src="./img/pi-syncthing-gui-settings.png" alt="Syncthing Settings, GUI tab, listen address 0.0.0.0:8384" width="600"/>

### NEXT: Install Syncthing on your other devices
(I will be going over windows)
1. Go here:
```
https://syncthing.net/downloads/
```
2. Download for Windows (64 bit, Intel/AMD)... you will be given a zip file
3. Extract and then click on syncthing.exe
4. Then get Device ID from Windows
```
http://localhost:8384
```
Then:  
Actions --> Show ID  
Copy the long ID text (looks like `ABCDEFG-HIJKLMN-...`)  
Leave this window open  

<img src="./img/pi-syncthing-show-id.png" alt="Syncthing Show ID dialog with device ID and QR code" width="600"/>

5. Add device to your Pi's syncthing  
On your `Pi`, open Syncthing:
```
127.0.0.1:8384
```
Now:  
- Click "Add Remote Device"
- Paste the Device ID
- Leave everything default, then **save**

6. Now check your new device (windows) again.  
It will be like:
```
"Device 'Pi' wants to connect. Add device?"
```
Click, `Add Device`.

Now your Pi will see your Windows laptop in the sharing tab (when you make a shared folder).  
Now, when you make a shared folder (**Add Folder**), select the device you want to share obsidian with.
Also, make a folder you want the files to go and then paste the folder location/path into the box.

Then save... then you are done!!!

*(Screenshots on this page were taken from Syncthing's web page running on my laptop. It looks the same on the Pi.)*
