Install Certbot
```
sudo apt install certbot python-certbot-apache
```

Setup Certbot with domain
```
sudo certbot --apache -d www.example.com
```

Test Certbot
```
sudo certbot renew --dry-run
```

Wildcard
```
sudo certbot --server https://acme-v02.api.letsencrypt.org/directory --preferred-challenges dns-01 -d *.trenlii.com
```