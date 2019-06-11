Change PROJECT_DIR and PROJECT_DOMAIN.

### Install Dependencies

```bash
sudo apt install -y apache2
sudo apt install -y python3.6-dev
sudo apt install -y apache2-dev
```

### Create Directories and Set Permissions

```bash
source venv/bin/activate
pip install mod-wsgi
sudo mkdir -p /var/www/PROJECT_DOMAIN
sudo chown `whoami` /var/www/PROJECT_DOMAIN
sudo chown www-data db.sqlite3
sudo chmod g+w db.sqlite3
sudo chown www-data .
```

### Apache Settings

These settings assume that your project is in this structure.

```
app/
|–– settings.py
|–– wsgi.py
venv/
|–– lib
    |–– python3.6
```

```apache
<VirtualHost *:80>
	ServerName PROJECT_DOMAIN
	ServerAlias www.PROJECT_DOMAIN
	ServerAdmin support@PROJECT_DOMAIN

	# Serving static files
	Alias /robots.txt /var/www/PROJECT_DOMAIN/static/robots.txt
	Alias /favicon.ico /var/www/PROJECT_DOMAIN/static/favicon.ico

	Alias /static/ /var/www/PROJECT_DOMAIN/static/

	<Directory /var/www/PROJECT_DOMAIN/static>
	Require all granted
	</Directory>

	<Directory PROJECT_DIR/app>
	<Files wsgi.py>
	Require all granted
	</Files>
	</Directory>

	LoadModule wsgi_module "PROJECT_DIR/venv/lib/python3.6/site-packages/mod_wsgi/server/mod_wsgi-py36.cpython-36m-x86_64-linux-gnu.so"

	WSGIDaemonProcess aijam-us.com processes=2 threads=15 display-name=%{GROUP} python-path=PROJECT_DIR python-home=PROJECT_DIR/venv
	WSGIProcessGroup PROJECT_DOMAIN

	WSGIScriptAlias / PROJECT_DIR/app/wsgi.py
</VirtualHost>
```

### Django Commands
```
source venv/bin/activate
python manage.py makemigrations  # this shouldn't happen in real deployment
python manage.py migrate
python manage.py collectstatic
python manage.py test
```