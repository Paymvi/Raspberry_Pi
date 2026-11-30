## How do I check where nextcloud currently stores its data?

### Check via the `config.php` file (recommended)
Nextcloud stores the data directory in its config file
1. SSH into your Raspberry Pi (or open terminal)
2. Navigate to Nextcloud config folder (usually `/var/www/nextcloud/config)`:
```
cd /var/www/nextcloud/config
```
3. Open `config.php`:
```
sudo nano config.php
```
4. Look for this line:
```
'datadirectory' => '/path/to/your/data',
```

### Quicker way (one command)
Nextcloud has a built-in command tool called `occ`. It has to run as the web server user (`www-data`):
```
sudo -u www-data php /var/www/nextcloud/occ config:system:get datadirectory
```

Other handy `occ` commands:
```
sudo -u www-data php /var/www/nextcloud/occ status          # version + is it installed
sudo -u www-data php /var/www/nextcloud/occ files:scan --all # pick up files you copied in manually
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on   # (or --off)
```