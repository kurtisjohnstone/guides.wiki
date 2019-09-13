```
sudo apt update
sudo apt install mysql-server
```

```
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```

```
bind-address = 0.0.0.0 
```

```
sudo service mysql restart
```

```
sudo mysql
```

Add user for remote access
```
CREATE USER 'user'@'%' IDENTIFIED BY 'password';
GRANT ALL ON *.* TO 'user'@'%';
```

Altering the root user
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
exit
```

```
sudo mysql -p
```


Change Password
```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```