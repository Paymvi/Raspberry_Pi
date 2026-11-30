# Toggle Dark Mode

## The easy way (built in)
Newer Raspberry Pi OS has dark mode built in:  
**Menu → Preferences → Appearance Settings** (called **Control Centre** on the newest version) → find the **Theme** option → pick **Dark**.

If that's all you want, you're done! The script below is if you want a one-click button on your desktop.


## Bash scripting is your friend  

Make a file called `ToggleDark.sh` in your home folder:
```
nano ~/ToggleDark.sh
```
Paste in this code:
```
#!/bin/bash
# ToggleDark.sh
# Toggle GTK theme + color-scheme (tabs/headerbars included)

# Detect current color scheme
CURRENT=$(gsettings get org.gnome.desktop.interface color-scheme | tr -d "'")

if [[ "$CURRENT" == "prefer-dark" ]]; then
    # Switch to light mode
    gsettings set org.gnome.desktop.interface gtk-theme "Adwaita"
    gsettings set org.gnome.desktop.interface color-scheme "prefer-light"
else
    # Switch to dark mode
    gsettings set org.gnome.desktop.interface gtk-theme "Adwaita-dark"
    gsettings set org.gnome.desktop.interface color-scheme "prefer-dark"
fi
```
Apps that are already open may need to be closed and reopened to switch.  
(Browsers like Chromium/Brave follow the `color-scheme` setting, and so do websites that support dark mode.)  
Note: this swaps in the standard GNOME "Adwaita" theme. To go back to the normal Pi look, use the built-in Appearance settings above.

Make it executable
```
chmod +x ~/ToggleDark.sh
```

## Make the Icon for your desktop
Create a .desktop file on your desktop
```
nano ~/Desktop/ToggleDark.desktop
```
Paste this in:
```
[Desktop Entry]
Name=ToggleDark
Comment=Switch Raspberry Pi between light and dark GTK theme
Exec=/home/YOUR-USERNAME-HERE/ToggleDark.sh
Icon=/home/YOUR-USERNAME-HERE/icons/FIND-YOUR-IMAGE.png
Terminal=false
Type=Application
Categories=Utility;
```

Use `whoami` if you don't know what your username is.  
(`.desktop` files don't understand `~`, so you have to type the full `/home/...` path.)  
Also, I recommend searching "favicon" / free icon sites to find a good icon image for your shortcut (a `.png` works best).


Make it executable:
```
chmod +x ~/Desktop/ToggleDark.desktop
```
The first time you double-click it, it may ask whether to **Execute**. Click Execute.
