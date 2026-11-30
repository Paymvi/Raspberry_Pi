# FYIs
I just wanted to make an FYI page


### Checking my monitor model
So I wanted to check the model of my monitor so I ran:
```
xrandr --verbose
```

And I was looking for something like:
```
EDID:
    ModelName: "Acer XF240H"
```

What is `xrandr --verbose`?  
`xrandr --verbose` is a Linux command for systems running **X11** that shows detailed information about your display, including:  
- What monitors are connected
- Their resolution(s)
- Refresh rates
- Connection ports (HDMI-1, HDMI-2, etc.)
- **EDID data** → which often includes the actual monitor model name

But the thing is...
xrandr is an X11 tool, and I am not running X11.  
Raspberry Pi OS runs **Wayland** now (the Labwc compositor). `xrandr` only talks to a compatibility layer (XWayland), which hides a lot of physical information.  

**What works on Wayland instead:**
```
wlr-randr
```
This lists your monitors with their make/model, resolutions and refresh rates.  
Or you can read the monitor's EDID directly:
```
sudo apt install edid-decode -y
cat /sys/class/drm/card*-HDMI-A-1/edid | edid-decode | grep -i "name\|manufacturer"
```
(Use `HDMI-A-2` if your monitor is in the second port.)

<br><br>



### Another FYI: copy & paste in the terminal
Ctrl + C / Ctrl + V don't copy and paste in the terminal (Ctrl + C actually **stops** the running command!). So either do:  
Ctrl + Shift + C  
Ctrl + Shift + V  

or  

Right-click → Copy  
Right-click → Paste



### Taking screenshots on the Pi
- Press the **Print Screen** key. It saves to your Pictures folder (`~/Pictures`)
- Or in the terminal: `grim ~/Pictures/shot.png` (whole screen)
- Or select an area: `grim -g "$(slurp)" ~/Pictures/area.png`



### cool linux commands
Install these first:
```
sudo apt install ncdu duf -y
```

1. Find out what is taking up all your space lol  
It is like `df` and `du` but better
```
ncdu
```
(Run `sudo ncdu /` to scan the whole system. Use arrow keys to move around, `q` to quit.)

2. `duf` shows you drive usage but better (than `df`)
```
duf
```
