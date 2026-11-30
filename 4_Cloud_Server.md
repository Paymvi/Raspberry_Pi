# How to Setup your own Cloud Server

This is how you can make your own google drive! 
- Manual installation style
- Using Nextcloud (yes there is a gui)


**1. Install Apache** or Nginx (web server)
```
sudo apt update
sudo apt install apache2 -y
```

**2. Install PHP** (Nextcloud requires it)
```
sudo apt install php libapache2-mod-php php-cli php-mysql php-gd php-curl php-xml php-mbstring php-zip php-intl php-bcmath php-gmp php-imagick unzip -y
```
(`php-intl`, `php-bcmath`, `php-gmp` and `php-imagick` stop Nextcloud from showing warnings later. `unzip` is needed for step 4.)

**3. Install MariaDB** (database for Nextcloud)
```
sudo apt install mariadb-server -y
sudo mysql_secure_installation
```
**When prompted:**

- **Enter current password for root:** (Press Enter, it’s empty by default)
- **Switch to unix_socket authentication [Y/n]:** `n` (newer versions may say `Y` is fine; either works, since we log in with `sudo mysql` below)
- **Set a root password:** (choose one)
- **Remove anonymous users:** `Y`
- **Disallow root login remotely:** `Y`
- **Remove test database:** `Y`
- **Reload privilege tables:** `Y`


**4. Download and configure Nextcloud**
```
wget https://download.nextcloud.com/server/releases/latest.zip
sudo unzip latest.zip -d /var/www/
sudo chown -R www-data:www-data /var/www/nextcloud
sudo chmod -R 755 /var/www/nextcloud
```

**5. Enable the Nextcloud site in Apache**
```
sudo nano /etc/apache2/sites-available/nextcloud.conf
```
Then paste this:
```
Alias /nextcloud "/var/www/nextcloud/"

<Directory /var/www/nextcloud/>
  Require all granted
  AllowOverride All
  Options FollowSymLinks MultiViews
</Directory>

<IfModule mod_dav.c>
  Dav off
</IfModule>

```
Save (**Ctrl + O --> Ctrl + x**)

**6. Enable it and restart Apache**
```
sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
sudo systemctl reload apache2
```
**7. Find your Raspberry Pi's IP address**
```
hostname -I
```
(Look for an address like 192.168.x.x  or  10.0.x.x)

**8. Run**
```
http://<<Your_ip>>/nextcloud
```

<img src="./img/pi-nextcloud-1.jpg" alt="nextcloud opening screen" width="800"/>


**9. Make a database in the terminal.**

Don't be fooled by the GUI. When you do a **manual install via the web GUI**, the installer does **not create the database itself.**
- It only **connects to an existing database** and creates the necessary tables inside it.
- That's why you need to create the database first, along with a **database user** and password

(Basically the GUI installer only creates tables inside the database, not the database itself)

**Login into MySQL/MariaDB**
```
sudo mysql
```
- This logs you in as the root database user
- You should see a prompt like: MariaDB [(none)]
```
CREATE DATABASE your_database_name;
```
(Use lowercase and don't use spaces or special characters)

Then pick a username and password
```
CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';
```

Give the user permissions on the database
```
GRANT ALL PRIVILEGES ON your_database_name.* TO 'your_username'@'localhost';
FLUSH PRIVILEGES;
```
- `your_database_name.*` gives permission on all tables in the database
- `FLUSH PRIVILEGES` applies the changes immediately

Then leave MariaDB:
```
EXIT;
```

**10. Input the information into the screen**

Fill in the admin account you want, then under **Storage & database** pick **MySQL/MariaDB** and type the database user, password and database name you just made. Database host is `localhost`.

Tip: you can change the **Data folder** here to a folder on your SSD (e.g. `/mnt/ssd/nextcloud-data`) so your files don't fill up the SD card. Make that folder first and run `sudo chown -R www-data:www-data /mnt/ssd/nextcloud-data`.

<img src="./img/pi-nextcloud-2.jpg" alt="nextcloud opening screen" width="800"/>


... Now it should look like this:
<img src="./img/pi-nextcloud-3.jpg" alt="nextcloud opening screen" width="800"/>

Now just check off how many apps you want to install and now you are all set!!!