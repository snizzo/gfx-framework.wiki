#Target system 
This guide is inteded to use with Ubuntu and may use Ubuntu only commands. It can be adapted to other distros however. If you want to help adding support for other distributions please feel free to edit this page.
# Install distribution packages 
##Ubuntu
```bash
sudo apt-get install libapache2-mod-php5 mysql-server php5-mysql phpmyadmin php5-gd php5-curl
```
# Enable URL rewriting 
##Ubuntu
```php
sudo a2enmod rewrite
```

Now open your server configuration file with your preferred text editor:
```php
sudo nano /etc/apache2/apache2.conf
```
Now change those line of code when Directory is / or /var/www:
```php
AllowOverride None 
```
with:
```php
AllowOverride All 
```

And restart your web server:
```php
sudo service apache2 restart
```
# Get latest source 
Grab a copy of gfx-framework by cloning our public repository.

Navigate to your preferred folder:
```bash
cd /var/www/html
```

Clone gfx-framework git repository:
```bash
sudo git clone https://github.com/snizzo/gfx-framework.git
```

Copy everything to your server root:
```bash
sudo cp -r gfx-framework/. .
```

Remove your duplicate gfx folder:
```bash
sudo rm -rf /var/www/html/gfx-framework
```

And restart again your web server, just to be sure:
```php
sudo service apache2 restart
```
# Final result 
Gfx-framework should be installed and working. Check the homepage, usually [http://localhost/ http://localhost/] or your domain of choice. You should see the Dummy website example. Feel free to explore and experiment with it.