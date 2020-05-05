```
DB::enableQueryLog();
```

Without bindings
```
dd(DB::getQueryLog());
```

With bindings
```
$query = str_replace(array('?'), array('\'%s\''), $address->toSql());
$query = vsprintf($query, $address->getBindings());

dd($query);
```