```
php artisan make:factory CampaignFactory
```

```
php artisan make:seeder CampaignSeeder
```


```
    factory(App\User::class, 50)->create()->each(function ($user) {
        $user->posts()->save(factory(App\Post::class)->make());
    });
```