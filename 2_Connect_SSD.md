# How to connect SSD

Plug the SSD into one of the **blue USB 3.0** ports.

### Check if the Pi sees the SSD
```
lsblk
```
- This shows all drives connected to the pi
- You should see `sda` on there

### Mount the SSD

1. Create a mount point
```
sudo mkdir /mnt/ssd
```
2. Mount the SSD
```
sudo mount /dev/sda1 /mnt/ssd
```

Chances are ^^ that will not work. This is because in your tree you only have `sda` on there you don't have `sda1`

```
sda      931.5G
└─sda1   931.5G
```
`sda` → whole drive (don’t mount this)
`sda1` → first partition (this is what you mount)

If there's no `sda1`, your SSD **doesn’t have a partition table yet**. In other words, it’s “raw” and needs to be **formatted and partitioned** before the Pi can use it.

⚠️ Formatting **erases everything** on the drive. Double check it's the right drive (check the size in `lsblk`).

### Install a partition tool
```
sudo apt update
sudo apt install gparted -y
```
- GParted gives you a **graphical interface** if you’re on the Pi desktop.
- You can also use fdisk in the terminal.

### Create a partition table
**Using GParted (easy, GUI way):**
- Open GParted `(Menu → System Tools → GParted)`. It will ask for your password
- Select your SSD (`/dev/sda`) from the drop-down in the top right
- Go to **Device → Create Partition Table**
- Choose **GPT** (recommended) or **MS-DOS** for compatibility
- Apply

<img src="./img/pi-ssd-1.jpg" alt="gparted screen" width="450"/>

(You can open gparted via the terminal as well)
```
sudo gparted
```

### How to create a partition:
- In GParted, with `/dev/sda` selected, right-click on the unallocated space.
- Choose **New**.
- Set the following:
    - **File system**: `ext4` (for Linux / Nextcloud / Jellyfin) or `exfat` (if you also want to plug it into Windows/Mac)
    - **Label**: optional, e.g., `SSD`
    - Leave **size** as the default to use the whole drive.
- Click **Add**, then **Apply** (green checkmark).


Now you can mount the partition
```
sudo mount /dev/sda1 /mnt/ssd
```


### Check if it is working
Make sure the partition is mounted
```
df -h
```
- Look for `/dev/sda1` in the list
- The "Mounted on" column should show `/mnt/ssd` (or wherever you mounted it).


### Make it mount automatically (recommended!)
A manual `mount` is forgotten when the Pi reboots. And if you just let the desktop auto-mount it, it goes to `/media/YOUR-USERNAME/NAME-OF-SSD`, and that name can change (see [Recovering Jellyfin](18_Recovering_Jellyfin.md); that's exactly what bit me).

Fix it for good by mounting it by its **UUID** (a permanent ID for the partition):

1. Get the UUID
```
sudo blkid /dev/sda1
```
You'll see something like `UUID="1234abcd-..." TYPE="ext4"`

2. Open the mount config file
```
sudo nano /etc/fstab
```
3. Add this line at the bottom (use your UUID and file system type):
```
UUID=1234abcd-YOUR-UUID-HERE  /mnt/ssd  ext4  defaults,nofail  0  2
```
- `nofail` = the Pi still boots if the SSD is unplugged (without it, the Pi can get stuck at boot!)

4. Test it **before** rebooting
```
sudo systemctl daemon-reload
sudo mount -a
df -h
```
If `mount -a` shows no errors and `/mnt/ssd` is in the list, you're good. Now it's always at `/mnt/ssd`.
