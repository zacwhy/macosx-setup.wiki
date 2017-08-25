# Installation
```bash
$ brew install homebrew/php/php71 --with-postgresql
$ brew install homebrew/php/php71-pdo-pgsql
$ brew install homebrew/php/php71-mcrypt
$ brew install homebrew/php/php71-xdebug
```


# Setup debugger

Check if Xdebug is installed
```bash
$ php --version
PHP 7.1.8 (cli) (built: Aug 18 2017 17:48:15) ( NTS )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.1.0, Copyright (c) 1998-2017 Zend Technologies
    with Xdebug v2.5.5, Copyright (c) 2002-2017, by Derick Rethans
```

Find ext-xdebug.ini
```bash
$ php --ini
Configuration File (php.ini) Path: /usr/local/etc/php/7.1
Loaded Configuration File:         /usr/local/etc/php/7.1/php.ini
Scan for additional .ini files in: /usr/local/etc/php/7.1/conf.d
Additional .ini files parsed:      /usr/local/etc/php/7.1/conf.d/ext-mcrypt.ini,
/usr/local/etc/php/7.1/conf.d/ext-pdo_pgsql.ini,
/usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
```

Edit ext-xdebug.ini
```ini
# /usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
[xdebug]
zend_extension="/usr/local/opt/php71-xdebug/xdebug.so"
xdebug.remote_enable=on
xdebug.remote_connect_back=on
```

Start built-in web server (**Note:** address has to be `0.0.0.0` or `127.0.0.1`)
```bash
$ php --server 0.0.0.0:8010 --docroot /path/to/public
```

Set breakpoints and run
```bash
$ curl -H 'Cookie: XDEBUG_SESSION=PHPSTORM' localhost:8010/hello/world
```


# Troubleshooting (if debugger does not work)

Check that port `9000` is not used by other process
```bash
$ lsof -i :9000
COMMAND  PID         USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
phpstorm 346 yourusername   31u  IPv4 0x10807745ae0fd2b7      0t0  TCP *:dynamid (LISTEN)
php-fpm  540 yourusername    6u  IPv4 0x10807745ae231ed7      0t0  TCP localhost:cslistener (LISTEN)
```
If it is used set `xdebug.remote_port` to another number
```ini
# /usr/local/etc/php/7.1/conf.d/ext-xdebug.ini
[xdebug]
zend_extension="/usr/local/opt/php71-xdebug/xdebug.so"
xdebug.remote_enable=on
xdebug.remote_connect_back=on
xdebug.remote_port=9010
```
https://www.theaveragedev.com/xdebug-and-php-fpm-configuration/


# References
* [Step Into Debugging with PhpStorm](https://www.youtube.com/watch?v=GokeXqI93x8)
* [Zero-configuration Web Application Debugging with Xdebug and PhpStorm](https://confluence.jetbrains.com/display/PhpStorm/Zero-configuration+Web+Application+Debugging+with+Xdebug+and+PhpStorm)