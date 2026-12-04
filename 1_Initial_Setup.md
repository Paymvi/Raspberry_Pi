# Initial Setup


### Connect Hardware

<img src="./img/pi-setup-1.jpg" alt="pi screen" width="400"/>

To setup the raspberry pi, you need to make sure these are connected:
- The power cable (USB-C). Use the official **27W USB-C power supply** (5V/5A). With a weaker charger the Pi limits how much power the USB ports get, which can make an SSD disconnect randomly.
- The monitor (**micro HDMI**: the Pi 5 has two micro HDMI ports, not mini HDMI)
- The mouse & keyboard (USB)

Personally, I bought a 'micro HDMI male to regular HDMI female' adapter to connect my regular HDMI monitor to my pi.

I also used a USB hub to connect my old USB plugs to the pi (keyboard and mouse). The Pi 5 has 4 USB-A ports (2 blue USB 3.0 + 2 black USB 2.0) so you may not need a hub. Plug fast stuff like an SSD into the **blue** ones.

**Tip:** If you flash the SD card with Raspberry Pi Imager, fill in the customisation steps before writing. You can set your username, password, Wi-Fi and turn on SSH ahead of time. See [Raspberry Pi Imager](22_Raspberry_Pi_Imager.md).


### Setup settings

<img src="./img/pi-setup-2.jpg" alt="pi screen" width="300"/>

It will ask you to:
- Set country, timezone etc. 
- Then username and password
- Then choose a browser (Chromium or Firefox)
- Then it will offer to update software. Say yes (or run `sudo apt update && sudo apt full-upgrade -y` later)

Older versions of Raspberry Pi OS also asked whether you want to switch from Wayfire to **Labwc**. Newer versions (late 2024 onward, including the current "Trixie" release) use Labwc by default, so you won't see that question.
- Labwc is an improved Wayland compositor (it draws your windows)
- If you ever need to change it, use `sudo raspi-config` → Advanced Options

After you choose your settings... you have now finished setting up your raspberry pi!

<img src="./img/pi-setup-3.jpg" alt="pi screen" width="400"/>

It now looks like a linux desktop computer! 😁

Check which OS version you're on with:
```
cat /etc/os-release
```
