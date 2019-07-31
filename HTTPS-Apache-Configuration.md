## Install Certbot
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot python-certbot-apache
```

## Run Certbot for Apache
```
sudo certbot --apache
```

## Test Automatic Renewal
```
sudo certbot renew --dry-run
``` 
