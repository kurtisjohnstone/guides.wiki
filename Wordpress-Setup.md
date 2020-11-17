Set console to use UTF-8 encoding.


Add Swapspace
```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

```
sudo vim /etc/fstab
/swapfile swap swap defaults 0 0
```

```
sudo swapon --show
```

Install core software
```
sudo apt update
sudo apt install curl git zip unzip
sudo apt install apache2
sudo apt install imagemagick
sudo apt install php libapache2-mod-php php-mysql php-cli php-zip php-xml php-xmlrpc php-mbstring php-curl php-gd php-soap php-intl php-imagick
sudo apt install npm
```

Update npm and node to latest version
```
sudo npm install npm@latest -g
sudo npm install -g n
sudo n lts
```


```
sudo a2enmod rewrite
sudo vim /etc/apache2/sites-available/design.sparro.co.conf
```

Setup domain
```
<Directory /var/www/design.sparro.co/>
    AllowOverride All
</Directory>

<VirtualHost *:80>
        ServerAdmin hello@sparro.co
        ServerName design.sparro.co
        ServerAlias design.sparro.co
        DocumentRoot /var/www/design.sparro.co
</VirtualHost>
```

Download wordpress
```
cd /tmp
curl -O https://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
```

Add .htaccess
```
touch /tmp/wordpress/.htaccess
```

Add config file
```
cp /tmp/wordpress/wp-config-sample.php /tmp/wordpress/wp-config.php
```

Add upgrade directory
```
mkdir /tmp/wordpress/wp-content/upgrade
mkdir /tmp/wordpress/wp-content/uploads
mkdir /tmp/wordpress/wp-content/plugins
```

Copy wordpress to apache directory
```
sudo cp -a /tmp/wordpress/. /var/www/design.sparro.co
```

Enable the website
```
sudo a2ensite design.sparro.co
```

Change permissions of content directory
```
sudo chmod -R 775 /var/www/design.sparro.co/wp-content/
```

Set `wp-config.php` variables
```
define('DB_NAME', 'wordpress');

/** MySQL database username */
define('DB_USER', 'wordpressuser');

/** MySQL database password */
define('DB_PASSWORD', 'password');

. . .

define('FS_METHOD', 'direct');
```