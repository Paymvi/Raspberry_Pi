# ZapZap (WhatsApp on the Pi)

WhatsApp doesn't have an official app for Linux. You could use WhatsApp Web in the browser, but **ZapZap** makes it feel like a real app:
- It has its own window and its own spot in the menu, so it isn't another browser tab
- You get desktop notifications for new messages
- It can sit in the taskbar tray and keep running when you close the window
- It has a dark mode, and you can open more than one account

Good to know: ZapZap is **unofficial**. It's open source ([github.com/rafatosta/zapzap](https://github.com/rafatosta/zapzap)) and basically wraps WhatsApp Web, so your phone still needs to be linked to it (see below).

## 🛠️ How to Install ZapZap on Raspberry Pi OS
ZapZap is installed through **Flatpak**, an app store that works on any Linux system.

1. Install Flatpak (skip this if you already have it. Check by running `flatpak --version`)
```
sudo apt update
sudo apt install flatpak -y
```

2. Add Flathub (the main Flatpak app store)
```
sudo flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

3. Install ZapZap
```
sudo flatpak install flathub com.rtosta.zapzap -y
```
The first install takes a while because Flatpak also downloads the libraries ZapZap needs.

If this is the first time you've used Flatpak, **reboot** so ZapZap shows up in the menu:
```
sudo reboot
```

## 📱 Link your phone
1. Open ZapZap from **Menu → Internet → ZapZap** (or run `flatpak run com.rtosta.zapzap`).
2. A QR code appears.
3. On your phone, open WhatsApp and go to **Settings → Linked devices → Link a device**.
4. Scan the QR code. Your chats will load in a few seconds.

You only do this once. ZapZap stays logged in after that.

## 🔄 Updating
Flatpak apps **don't** update with `sudo apt full-upgrade`. Run this instead:
```
sudo flatpak update -y
```

## 🗑️ Uninstalling
```
sudo flatpak uninstall com.rtosta.zapzap -y
sudo flatpak uninstall --unused -y
```
(The second line removes libraries that nothing else uses anymore.)

To log out properly, also remove the Pi from **Linked devices** in WhatsApp on your phone.
