# Switch to Brave

The default browser on Raspberry Pi OS is **Chromium** (you can also pick Firefox during setup).  
Chromium isn't bad, it's a simple, solid browser.  

But Brave is better:
- Built in tracking blocking
- Built in ad blocking
- Option for private windows with Tor
- It's built on Chromium too, so it runs just as smoothly on a Pi 5, minus the ads/trackers slowing pages down
- Better extension support
- Better UI

## 🛠️ How to Install Brave on Raspberry Pi OS
You only need 3 steps. 
1. Add Brave’s key
```
sudo apt install curl -y
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg \
  https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
```

2. Add Brave repo
```
echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg] \
https://brave-browser-apt-release.s3.brave.com/ stable main" | \
sudo tee /etc/apt/sources.list.d/brave-browser-release.list
```

3. Install Brave
```
sudo apt update
sudo apt install brave-browser -y
```

(Brave also has a one-line installer that does all 3 steps: `curl -fsS https://dl.brave.com/install.sh | sh`. Steps are from https://brave.com/linux/, so check there if anything above stops working.)

Brave updates itself along with the rest of the system when you run `sudo apt update && sudo apt full-upgrade`.


## Now to set it up as your default browser (using the terminal):
Run:
```
xdg-settings set default-web-browser brave-browser.desktop
```

If you want to verify:
```
xdg-settings get default-web-browser
```
(You can also do it from **Menu → Preferences → Control Centre / Default Applications** on newer versions.)

To customize your brave browser go to:
```
brave://settings/appearance
```
UNDERRATED: You can customize your toolbar!
I adjusted it so I can:
- Open in split view
- New private window
- Disabled wallet and leo AI
- Added "Reading list"
