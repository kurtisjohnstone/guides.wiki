```
DB::enableQueryLog();
```


```
$query = str_replace(array('?'), array('\'%s\''), $address->toSql());
$query = vsprintf($query, $address->getBindings());

dd($query);
```