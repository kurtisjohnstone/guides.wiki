Install Certbot
```
sudo apt install certbot python3-certbot-apache
```

Setup Certbot with domain
```
sudo certbot --apache -d www.example.com
```

Test Certbot
```
sudo certbot renew --dry-run
```