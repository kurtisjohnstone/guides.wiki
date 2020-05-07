```
php artisan make:model Campaign --migration
```

```
php artisan make:factory CampaignFactory
```

```
php artisan make:seeder CampaignSeeder
```


```
factory(App\Campaign::class, 50)->create();
```

Run the migration commands
```
composer dump-autoload
php artisan migrate:fresh --seed
```