# Raspberry Pi Imager

**Raspberry Pi Imager** is the official tool for putting an operating system onto the card or drive your Pi starts from.  
You use it when you:
- set up a brand new Pi
- want to start fresh (wipe and reinstall)
- want to make a spare SD card, or put the OS onto an SSD

The best part is that Imager can set your username, password, Wi-Fi and SSH **before** the Pi turns on for the first time. 😁

These steps are for **Imager 2.x** (check with `apt-cache policy rpi-imager` on the Pi). The older 1.x version looks different and uses an "Edit settings" button instead of the step-by-step screens below.

## 🧰 What you need
- A **microSD card** (16GB or bigger is a good size for the desktop version) or a **USB SSD**
- A computer to run Imager on. This can be a laptop (Windows, Mac or Linux) or another Raspberry Pi.
- A card reader if your computer doesn't have an SD slot

⚠️ **Everything on the card or drive you pick will be erased.** Copy off anything you want to keep first.

## 🛠️ Getting Imager
**On a Raspberry Pi:** It usually comes with Raspberry Pi OS. Look in **Menu → Accessories → Raspberry Pi Imager**. If it isn't there:
```
sudo apt update
sudo apt install rpi-imager
```

**On Windows, Mac or Ubuntu:** Download it from https://www.raspberrypi.com/software/ and install it like any other app.

## 💾 Flashing the OS
Plug in your SD card (or SSD), open Imager and go through the steps. Select **Next** after each one.

1. **Device:** Pick your Pi model (for example, Raspberry Pi 5).
2. **OS:** Pick the operating system. The recommended one for your Pi is at the top. For most people that's **Raspberry Pi OS (64-bit)**.
3. **Storage:** Pick your SD card or SSD. Leave **"Exclude system drives"** ticked so you can't wipe your computer's own drive by accident.
   - Double-check the name and size. If two drives look similar, unplug the one you're not using.

## ⚙️ Customisation (don't skip this!)
Next, Imager walks you through settings for the new system. Filling these in saves a lot of setup later.

- **Hostname:** The Pi's name on your network (for example `raspberrypi`). You can reach it as `hostname.local`.
- **Localisation:** Your country, timezone and keyboard layout.
- **User:** Your username and password. Pick a strong password, especially if you turn on SSH.
- **Wi-Fi:** Your network name and password, so the Pi connects by itself. You can skip this if you use an Ethernet cable.
- **Remote access:** Turn on **SSH** if you want to control the Pi from another computer. If you already have an SSH key, you can paste the **public** key here (the `.pub` file, see [SSH Keys Explained](20_SSH_Keys.md)).
- **Raspberry Pi Connect:** Optional. It lets you reach your Pi's screen from a browser. Skip it if you don't need it.

You can also select **"Skip customisation"**, but then the Pi will ask for these settings on first boot instead (see [Initial Setup](1_Initial_Setup.md)).

## ✍️ Writing
1. Look over the summary, then select **Write**.
2. Imager warns that everything on the drive will be erased. If you're sure it's the right drive, select **"I understand, erase and write"**.
3. Wait. Imager writes the OS, then **verifies** it (checks that it was copied correctly). This can take 5 to 20 minutes. Let the check finish, because it catches bad cards.
4. Select **Finish**, then take out the card or drive.

## 🚀 First boot
- **SD card:** Put it in the Pi and plug in the power.
- **USB SSD:** Plug it into a **blue** USB port. A Pi 5 checks for an SD card first, so take the SD card out if you want it to start from the SSD. (For using an SSD as extra storage instead, see [Connect an SSD](2_Connect_SSD.md).)

The first boot takes a bit longer than usual because the Pi is setting itself up. If you turned on SSH, you can log in from another computer with:
```
ssh yourusername@yourhostname.local
```

## 💡 Tips
- Got a "verification failed" error? Try again, and if it fails again, the card is probably faulty. Use a different one.
- You can use the same steps to make a **backup card** with a fresh system on it, in case something breaks.
- **Use custom** (in the OS step) lets you flash an image file you downloaded yourself.
- **Erase** (in the OS step) wipes a card and formats it so you can use it in a camera or another device again.
