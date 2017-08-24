# Installation
```
$ brew install homebrew/php/php71 --with-postgresql
$ brew install homebrew/php/php71-pdo-pgsql
$ brew install homebrew/php/php71-mcrypt
$ brew install homebrew/php/php71-xdebug
```

# Setup debugger

Check if Xdebug is installed
```
$ php --version
PHP 7.1.8 (cli) (built: Aug 18 2017 17:48:15) ( NTS )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
    with Xdebug v2.5.5, Copyright (c) 2002-2017, by Derick Rethans
```

Find ext-xdebug.ini
```
$ php --ini
Configuration File (php.ini) Path: /usr/local/etc/php/7.1
Loaded Configuration File:         /usr/local/etc/php/7.1/php.ini
Scan for additional .ini files in: /usr/local/etc/php/7.1/conf.d
Additional .ini files parsed:      /usr/local/etc/php/7.1/conf.d/ext-mcrypt.ini,
/usr/local/etc/php/7.1/conf.d/ext-pdo_pgsql.ini,
/usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
```

Edit ext-xdebug.ini
```
$ vim /usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
$ cat /usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
[xdebug]
zend_extension="/usr/local/opt/php71-xdebug/xdebug.so"
xdebug.remote_enable=on
xdebug.remote_connect_back=on
```

Start built-in web server
```
$ php --server 127.0.0.1:8000 --docroot /path/to/public
```
**Note:** address is `127.0.0.1` instead of `localhost`

# References
* [Step Into Debugging with PhpStorm](https://www.youtube.com/watch?v=GokeXqI93x8)
* [Zero-configuration Web Application Debugging with Xdebug and PhpStorm](https://confluence.jetbrains.com/display/PhpStorm/Zero-configuration+Web+Application+Debugging+with+Xdebug+and+PhpStorm)