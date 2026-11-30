# Installing VS Code

## Install VS Code directly & run
VS Code is in the Raspberry Pi OS software repo, so it's one command:
```
sudo apt update
sudo apt install code -y
code
```
(You can also install it from **Menu → Preferences → Recommended Software → Programming**.)

It updates along with everything else when you run `sudo apt update && sudo apt full-upgrade`.

Note: It will not automatically show on your desktop  
The commands above install
- the program binary `/usr/bin/code`
- its `.desktop` launcher file (`/usr/share/applications/code.desktop`)

## How to add the VS Code icon to your desktop
**1. Go to the applications Menu**
- Click the Raspberry icon (top-left)
- Scroll to **Programming -> Visual Studio Code**

**2. Right-click -> Add to Desktop**

<img src="./img/pi-vscode-1.jpg" alt="pi screen" width="300"/>

**3. Make the `code.desktop` file executable**
- Right-click the  `code.desktop` file on the desktop
- Click **Properties -> Permissions**
- Check **"Allow executing file as a program"**
- Close -> Double-click it again

(On newer versions of Raspberry Pi OS, double-clicking a launcher may instead pop up a box asking to **Execute**. Just click Execute.)

<img src="./img/pi-vscode-2.jpg" alt="pi screen" width="300"/>