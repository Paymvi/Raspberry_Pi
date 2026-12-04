# Tailscale Exit Node (a free VPN using your Pi)

At a café, everyone shares the same Wi-Fi, and that Wi-Fi is run by strangers. Anything your laptop sends goes through their network first.

A **VPN** puts your traffic in a "locked box" and sends it to a place you trust, which then sends it on to the internet.
- **Paid VPNs (like NordVPN):** the box goes to the company's servers. You pay every month.
- **Your Pi:** the box goes to **your own house**. It's free! 😁

**Tailscale** is the app that makes this work. In Tailscale, this is called making your Pi an **exit node**, because your laptop's internet "exits" through the Pi at home.

<img src="./img/pi-tailscale-exit-node.svg" alt="Diagram: without the exit node, café Wi-Fi can see which sites you visit. With the exit node, your laptop sends encrypted traffic through the café Wi-Fi to your Raspberry Pi at home, which sends it on to the internet." width="700"/>

## 🤔 What it does (and what it doesn't)
✅ **Does**
- Hides which websites you visit from the café Wi-Fi
- Protects you from fake "free Wi-Fi" networks set up to spy on people
- Makes websites think you're browsing from home

❌ **Doesn't**
- Hide your browsing from your **home** internet company, because your traffic still leaves from your house
- Change your country (for example, to watch Netflix from another country). A paid VPN can do that.
- Make you anonymous

**Speed:** Your laptop's internet can only go as fast as your home's **upload** speed, which is usually slower than download. It's fine for browsing, email and homework, but big downloads might feel slower.

Most websites already use **HTTPS** (the padlock 🔒 in the address bar), so the café can't read your passwords anyway. The exit node adds an extra layer on top.

## 🧠 How it works
### 1. Normal Tailscale
Tailscale creates a **private, encrypted network** between your devices, called a **tunnel**. Each device gets its own Tailscale address that starts with `100.` (run `tailscale ip -4` on the Pi to see its address).

Normally, only traffic **between your own devices** goes through the tunnel, like SSHing into your Pi from your laptop. When you open YouTube, that traffic goes out the normal Wi-Fi like usual.

### 2. Turning the Pi into an exit node
The command `--advertise-exit-node` tells your other devices: *"You can send me **all** your internet traffic, not just traffic meant for me."*

Approving it on the Tailscale website gives permission for that. It's a safety check, so a device can't take over everyone's traffic without you knowing.

### 3. What your laptop does
When you pick the Pi as the exit node, your laptop changes its **routing**, which is its rules for where to send traffic. The new rule is: *"Send everything to the Pi through the tunnel."*

Every bit of traffic is **encrypted** before it leaves the laptop. The café Wi-Fi only sees scrambled data going to your home address. It can't tell which sites you're visiting.

### 4. What the Pi does
1. **Unlocks** (decrypts) the traffic from your laptop.
2. **Passes it on** to the internet. This is what **IP forwarding** (Step 2 below) is for. Normally a computer ignores traffic that isn't meant for it, and this setting tells the Pi to pass it along instead, like a router.
3. **Swaps in its own address** as the sender. This is called **NAT**. Websites reply to your home, the Pi sends the replies back through the tunnel to your laptop, and that's why whatismyip shows your **home** address.

### 5. DNS lookups are protected too
Before visiting a site, your laptop asks a **DNS server** "what's the address for youtube.com?" Those questions would show the café every site you visit. With the exit node on, they go through the tunnel too, so they stay hidden.

### 6. How it reaches your Pi without router setup
You don't have to change any settings on your home router. Tailscale finds a way through on its own. If a café's network blocks that, Tailscale sends your traffic through its **relay servers** instead. They pass the locked box along but **can't open it**.

### 👀 Who sees what
| Who | What they see |
|---|---|
| Café Wi-Fi | Encrypted data going to your house. That's it. |
| Tailscale (the company) | Which of your devices are online. Not your traffic. |
| Your home internet provider | Which sites you visit, the same as when you're at home |
| Websites | Your home address |

**In short:** an exit node moves the place where your traffic becomes visible **from the café to your own house**.

## 🧰 What you need
- A **Tailscale account** (free at https://tailscale.com)
- **Tailscale installed on your laptop** (or phone), logged into that account
- The Pi stays **turned on at home** and connected to the internet

## 🛠️ Step 1: Install Tailscale on the Pi
Having Tailscale only on your laptop isn't enough. The Pi needs it too.
```
curl -fsSL https://tailscale.com/install.sh | sh
```
This is Tailscale's official installer. It will ask for your Pi password.

## 🔀 Step 2: Turn on forwarding
This lets the Pi pass your laptop's traffic on to the internet:
```
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```
The last command should print both lines back with `= 1`.

## 🚪 Step 3: Connect the Pi and offer it as an exit node
```
sudo tailscale up --advertise-exit-node
```
This prints a **link**. Open it and log in with the **same Tailscale account** you use on your laptop.

## ✅ Step 4: Approve it on the Tailscale website
Tailscale won't let anyone use the exit node until you approve it. This is a safety check.
1. Go to https://login.tailscale.com and sign in.
2. Click **Machines** and find your Pi.
3. Click **⋯** → **Edit route settings** → check **Use as exit node** → **Save**.

**While you're there, turn off key expiry:** click **⋯** → **Disable key expiry**.
By default, Tailscale logs the Pi out after about 6 months. The Pi sits at home where you won't notice, so it could stop working one day while you're out.

## 🔍 Check it's working
On the Pi, run:
```
tailscale status
```
Your Pi's line should say **`offers exit node`**. You should also see your other devices (laptop, phone) listed.

## ☕ Using it at a café
**Turn it on (Windows laptop):**
1. Click the **Tailscale icon** in the taskbar, near the clock. It might be hidden under the **^** arrow.
2. Go to **Exit node** and pick your Pi.
3. Visit https://whatismyip.com. It should show your **home** internet address. That means it's working! 🎉

**Turn it off:** Click the Tailscale icon → **Exit node** → **None**.

You don't need it at home, so only turn it on when you're out on someone else's Wi-Fi.

## 💡 Troubleshooting
- **The café's Wi-Fi login page won't load:** Set the exit node to **None**, log into the café Wi-Fi, then turn the exit node back on. Turning on **Allow local network access** in the Tailscale exit node menu can help too.
- **No internet at all with the exit node on:** Your Pi might be off, or your home internet might be down. Set the exit node to **None** to go back to normal.
- **The Pi isn't in the exit node list:** Check that you approved it in Step 4, and run `tailscale status` on the Pi.
- **The Pi dropped off Tailscale after a few months:** The key expired. Log in again with `sudo tailscale up --advertise-exit-node` and disable key expiry (Step 4).

## 🔮 Later: Pi-hole everywhere
Once [Pi-hole](23_Pi-hole.md) is installed, Tailscale can send your laptop's and phone's DNS through it. That means ad blocking even away from home.
1. In Pi-hole: **Settings → DNS → Interface settings → Permit all origins**
2. On the Pi: `sudo tailscale set --accept-dns=false` (so the Pi doesn't loop back to itself for DNS)
3. On https://login.tailscale.com → **DNS**: add the Pi's `100.x.x.x` address (from `tailscale ip -4`) as a nameserver and turn on **Override DNS servers**
