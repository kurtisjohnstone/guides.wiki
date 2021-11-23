### This guide is designed for Ubuntu 20.X

Set console to use UTF-8 encoding on windows.


Add Swapspace
```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

```
sudo vim /etc/fstab
/swapfile swap swap defaults 0 0
```

```
sudo swapon --show
```


Install core software
```
sudo apt update
sudo apt install curl git zip unzip
sudo apt install apache2
sudo apt install php libapache2-mod-php php-mysql php-cli php-zip php-xml php-mbstring php-curl php-gd
sudo apt install npm
```

Update node.js
```
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs
```

```
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

```
composer
sudo rm composer-setup.php
```

```
vim ~/.bashrc
export PATH="$PATH:$HOME/.config/composer/vendor/bin"
source ~/.bashrc
```


```
composer global require laravel/installer
sudo chmod -R 777 /var/www
cd /var/www
sudo rm -rf html
```

```
laravel new
sudo usermod -a -G www-data $USER
sudo chgrp -R www-data /var/www
sudo chmod -R 775 /var/www/storage
```




Edit site config:
```
sudo vim /etc/apache2/sites-available/sparro.co.conf
```

Set values to:
```
<VirtualHost *:80>
        ServerAdmin hello@sparro.co
        ServerName sparro.co
        ServerAlias sparro.co
        DocumentRoot /var/www/sparro.co/public
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<Directory /var/www/sparro.co/public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
</Directory>
```

```
sudo a2dissite 000-default.conf
sudo a2ensite sparro.co.conf


sudo a2enmod rewrite
sudo service apache2 restart
```

```
cd /var/www
composer install
composer require laravel/ui --dev

composer require artesaos/seotools
composer require htmlmin/htmlmin
```

```
php artisan preset none
```
```
php artisan ui react --auth
```
_OR_
```
php artisan ui bootstrap --auth
```




Old Laravel 5.X

```
php artisan make:auth
```

```
php artisan preset react
npm install

sudo chmod -R 777 node_modules

npm uninstall bootstrap --save-dev
npm uninstall popper.js --save-dev
npm uninstall jquery --save-dev

npm install react-router-dom --save-dev
npm install babel-preset-react --save-dev
npm install babel-plugin-transform-class-properties --save-dev

npm install semantic-ui-react --save-dev
npm install semantic-ui-css --save-dev
```

Create `.babelrc` file in project root directory
```
{
    "plugins": [
      "babel-plugin-transform-class-properties"
    ]
}
```

Change `/routes/web.php` to:
```
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/{path?}', function () {
	return view('index');
});
```

Add: `/resources/views/index.blade.php` 
```
<!doctype html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Index</title>
    <link href="{{ asset('css/app.css') }}" rel="stylesheet" type="text/css">
</head>

<body>
    <noscript>
        You need to enable JavaScript to run this app.
    </noscript>
    <div id="app" style="height:100%"></div>
    <script src="{{ asset('js/app.js') }}" ></script>
</body>
</html>
```

Change `/resources/sass/app.scss` to:
```
// Semantic UI
@import '~semantic-ui-css/semantic.min.css';
```

Change `/resources/js/app.js` to:
```

/**
 * First we will load all of this project's JavaScript dependencies which
 * includes React and other helpers. It's a great starting point while
 * building robust, powerful web applications using React + Laravel.
 */


window._ = require('lodash');


/**
 * We'll load the axios HTTP library which allows us to easily issue requests
 * to our Laravel back-end. This library automatically handles sending the
 * CSRF token as a header based on the value of the "XSRF" token cookie.
 */

window.axios = require('axios');

window.axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest';

/**
 * Next we will register the CSRF Token as a common header with Axios so that
 * all outgoing HTTP requests automatically have it attached. This is just
 * a simple convenience so we don't have to attach every token manually.
 */

let token = document.head.querySelector('meta[name="csrf-token"]');

if (token) {
    window.axios.defaults.headers.common['X-CSRF-TOKEN'] = token.content;
} else {
    console.error('CSRF token not found: https://laravel.com/docs/csrf#csrf-x-csrf-token');
}

/**
 * Echo exposes an expressive API for subscribing to channels and listening
 * for events that are broadcast by Laravel. Echo and event broadcasting
 * allows your team to easily build robust real-time web applications.
 */

// import Echo from 'laravel-echo'

// window.Pusher = require('pusher-js');

// window.Echo = new Echo({
//     broadcaster: 'pusher',
//     key: process.env.MIX_PUSHER_APP_KEY,
//     cluster: process.env.MIX_PUSHER_APP_CLUSTER,
//     encrypted: true
// });


/**
 * Next, we will create a fresh React component instance and attach it to
 * the page. Then, you may begin adding components to this application
 * or customize the JavaScript scaffolding to fit your unique needs.
 */

require('./components/Example');
```

Change `/resources/js/components/Example.js` to:
```
import React, { Component } from 'react';
import ReactDOM from 'react-dom';

import { Menu } from 'semantic-ui-react'

export default class Example extends Component {
    state = {}
    handleItemClick = (e, { name }) => this.setState({ activeItem: name })

    render() {
        const { activeItem } = this.state;

        return (
            <Menu>
                <Menu.Item
                    name='editorials'
                    active={activeItem === 'editorials'}
                    onClick={this.handleItemClick}
                >
                    Editorials
                </Menu.Item>

                <Menu.Item name='reviews' active={activeItem === 'reviews'} onClick={this.handleItemClick}>
                    Reviews
                </Menu.Item>

                <Menu.Item
                    name='upcomingEvents'
                    active={activeItem === 'upcomingEvents'}
                    onClick={this.handleItemClick}
                >
                    Upcoming Events
                </Menu.Item>
            </Menu>
        );
    }
}

if (document.getElementById('app')) {
    ReactDOM.render(<Example />, document.getElementById('app'));
}
```

```
npm run watch
```

If node is causing permission problems
```
sudo chmod -R 777 node_modules
```

Add Includes directory

Add `"app/Includes/Libraries"` to `classmap` in `composer.json` to automatically load custom php libraries
```
    "autoload": {
        "psr-4": {
            "App\\": "app/"
        },
        "classmap": [
            "database/seeds",
            "database/factories",
            "app/Includes/Libraries"
        ]
    },
```