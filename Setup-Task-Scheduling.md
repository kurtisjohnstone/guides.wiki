```
crontab -e
```

Paste this in the editor
```
* * * * * cd /var/www && php artisan schedule:run >> /dev/null 2>&1
```