## Install Certbot
```
sudo apt-get update
sudo apt-get install -y software-properties-common
sudo add-apt-repository -y universe
sudo add-apt-repository -y ppa:certbot/certbot
sudo apt-get update
sudo apt-get install -y certbot python-certbot-apache
```

## Run Certbot for Apache
```
sudo certbot --apache
```

## Test Automatic Renewal
```
sudo certbot renew --dry-run
``` 
