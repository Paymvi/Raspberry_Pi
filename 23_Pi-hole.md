# Pi-hole (network ad blocker)

**Pi-hole** blocks ads and trackers by turning your Pi into the "phone book" (DNS server) that your devices use to look up websites.  
When a device asks for an ad website like `ads.doubleclick.net`, Pi-hole gives a fake answer and the ad never loads. 😁

📝 **Status:** Planned, not installed yet. I wrote this down first so I'm ready when I do it.

## 🤔 What it blocks (and what it doesn't)
Pi-hole blocks by **website name** only. It can't see inside the traffic.

✅ **Blocks well**
- Banner and popup ads on lots of websites (like the free version of Quizlet)
- Ads inside many free phone apps and games
- Tracking from smart TVs, Roku, Alexa and similar devices
- Known scam and malware websites

❌ **Can't block**
- **YouTube and Twitch ads**: they come from the same servers as the videos. Use **uBlock Origin** in Firefox for those.
- Sponsored posts on Instagram, TikTok, Reddit and similar apps, because they're part of the feed
- Ads that YouTubers or podcasters read out themselves
- "Upgrade to Plus" popups. Those come from the website itself, and blocking them would break the site.
- Paywalls. Pi-hole doesn't unlock premium features.

It only works on **your home Wi-Fi**. At school or on mobile data, the ads come back.

## ⚠️ Read this first: it can affect everyone on the Wi-Fi
Installing Pi-hole doesn't change anything for anyone. It only matters once devices start **using** it:

| What you do | Who it affects |
|---|---|
| Install Pi-hole | Nobody. It just sits on the Pi. |
| Set DNS on **your own** phone or laptop | **Only you** |
| Set DNS on the **router** | **Everyone** in the house |

If the whole house uses it:
- **If the Pi is off or broken, nobody's websites load.** Wi-Fi still says "connected", but nothing works. That's bad if someone is in a work meeting.
- Sometimes a blocklist catches something important, like a login page or a link in a work email.
- The dashboard shows which websites every device visits.

👉 **My plan:** use it only on my own devices for a week or two first. Before ever changing the router, **ask everyone in the house**, do it when nobody is working, and write down the old router settings so I can undo it.

## 🧰 Before you start
1. **Find your Pi's IP address:**
   ```
   hostname -I
   ```
   The first number (for example `10.0.0.21`) is the one you need. Below, `YOUR_PI_IP` means this number.
2. **Make sure that IP never changes.** Log into your router (usually the "Default gateway" address, for example `http://10.0.0.1`) and find **DHCP reservation** (it may be called "reserved IP"). Reserve the Pi's current IP for it.  
   If the IP changes later, every device using Pi-hole loses internet.
3. **Check what's using port 80.** If you set up [WordPress](16_WordPress.md) or [Nextcloud](4_Cloud_Server.md), **Apache** already uses port 80 (the normal web page port). Pi-hole's admin page wants it too, so we'll move Pi-hole's page to port **8080**.
   ```
   systemctl is-active apache2
   ```
   If it says `active`, you'll need the port 8080 step below.

## 🛠️ Installing
Open a terminal and run:
```
curl -sSL https://install.pi-hole.net | sudo bash
```
It opens a menu. Use the arrow keys, Space to tick, and Enter to continue.

| Question | Pick |
|---|---|
| Static IP warning | Continue (you reserved it already) |
| Interface | `wlan0` for Wi-Fi, `eth0` for a cable |
| Upstream DNS | **Cloudflare** or **Quad9** |
| Default blocklist | Yes |
| Query logging | Yes |
| Privacy mode | 0 (show everything; it's your own network) |

At the end it shows a password. You'll set your own in the next step.

## ⚙️ Port 8080 + password
Move the admin page off port 80 so it doesn't fight with Apache, then set your password:
```
sudo pihole-FTL --config webserver.port '8080o,8443os'
sudo systemctl restart pihole-FTL
sudo pihole setpassword
```
Now open the dashboard in a browser:
```
http://YOUR_PI_IP:8080/admin
```

## 📱 Test on just your own device
Don't touch the router yet. Point **only your own device** at the Pi:
- **iPhone:** Settings → Wi-Fi → tap ⓘ next to your network → Configure DNS → **Manual** → delete the old servers and add `YOUR_PI_IP`
- **Android:** Settings → Wi-Fi → your network → edit → IP settings **Static** → DNS 1 = `YOUR_PI_IP` (this depends on the phone)
- **Windows:** Settings → Network → Wi-Fi → your network → DNS server assignment → **Edit** → Manual → `YOUR_PI_IP`

Open Quizlet or any website with ads, then look at the dashboard. The **Queries Blocked** number should go up.

**To undo:** set DNS back to **Automatic** on that device.

## 🏠 Whole house (only after asking everyone!)
In your router's settings, change the DNS server it gives out to `YOUR_PI_IP`.  
⚠️ Some internet company routers (like Xfinity) **don't let you change DNS**. If yours doesn't, you can turn on Pi-hole's own DHCP (Settings → DHCP in the dashboard) and turn off the router's, but that's a bigger change. Only do it when you're comfortable.

## 🧾 Useful commands
```
pihole status              # is it running?
pihole disable 5m          # pause blocking for 5 minutes (when a site breaks)
pihole enable              # turn blocking back on
pihole allow example.com   # always allow a site that got wrongly blocked
pihole deny example.com    # always block a site
pihole -g                  # update the blocklists
pihole -up                 # update Pi-hole itself
pihole uninstall           # remove it completely
```

## 💡 Tips
- A website broken? Check **Query Log** in the dashboard. Find the red (blocked) line around the time it broke and click **Allow**.
- Want it to work away from home too? **Tailscale** can send your phone's lookups through the Pi from anywhere.
- Reboots and updates make the Pi unavailable for a minute. If the whole house uses Pi-hole, do them at quiet times.
