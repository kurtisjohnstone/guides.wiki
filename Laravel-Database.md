Create the modal & migration
```
php artisan make:model Campaign --migration
```

Create the factory to generate test data
```
php artisan make:factory CampaignFactory
```

Create the seeder to run the factory
```
php artisan make:seeder CampaignSeeder
```

Add the factory code to the seeder `run` function
```
factory(App\Campaign::class, 50)->create();
```

Run the migration commands
```
composer dump-autoload
php artisan migrate:fresh --seed
```