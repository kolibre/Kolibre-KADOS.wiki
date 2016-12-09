This document describes how to setup a DAISY Online web service with the DemoAdapter. The adapter is a layer and API between the SOAP service and any type of data backend i.e. SQL databases or HTTPS REST request.

There are several ways to setup a service depending on the platform and preferred web engine. In this document we have chosen a Linux distribution (Debian Wheezy) and three different web servers, PHP's inbuilt web server, Lighttpd and Apache2. This guide will not cover how to install Debian nor how to setup Lighttpd or Apache2 with support for PHP.

## Requirements

* PHP 5.2.10 (or later) but PHP 5.4 (or later) is recommended
* log4php 2.3.0
* SQLite3 (required only with use of DemoAdapter)

To install the dependencies on Debian Wheezy, execute

`# apt-get install php5-cli php5-sqlite sqlite3`

To install log4php see http://logging.apache.org/log4php/install.html or install with composer

`# php composer.phar install`

On some other platforms one might have to install an additional soap module for PHP

`# apt-get install php5-soap`

## Create database and setup permissions

Whatever approach you choose, before you start your service you must first create the database and set appropriate permissions for both the database and the log file.

Enter the root folder for this project and execute the following commands.

```shell
# sqlite3 data/db/demo.db < data/db/demo.sqlite.dump
# touch data/service.log
# chmod -R 777 data/db data/service.log
```

This will create the database and the log file with write permissions for everybody.

Remember that this might be a security risk and if you intend to setup a service with either lighttpd or apache2 you should only give group www-data write permissions.

```
# chgrp -R www-data data/db data/service.log
# chmod 770 data/db
# chmod 660 data/db/demo.db data/service.log
```

## PHP development server

As of PHP 5.4, PHP has an built-in development server. The server does not support all features of a real web engine but is sufficient for testing and demos.

```shell
# cd public
# php -S localhost:8000
```

If you would like to make the service available for other computers in the network, change localhost with the value of your IP and the port number to whatever you prefer. Lets say the IP of you machine is 192.168.0.100 and you would like to use port number 8080, then you execute

`# php -S 192.168.0.100:8080`

## Lighttpd

The information within this section in only relevant if you setup a service with Lighttpd. We will not cover how to setup lighttpd with PHP as there are many ways to archive it.

### Soft link

Assume you already have lighttpd with php running, you can simply create a link to the public folder in your server document root. Lets say you your domain is `example.com`, your document root is `/var/www` and your code exists in `/home/user/kados` then all you need to do is execute

`# ln -s /home/user/kados/public /var/www/daisyonline`

You can now access the service by going to `http://example.com/daisyonline`

### Virtual host

If you prefer to setup a service with a virtual host and the above assumptions are given, then

Open `/etc/lighttpd/lighttpd.conf` and add a line to the end of the file.

`include "kados.conf"`

Create a new file `/etc/lighttpd/kados.conf` with the following content.

```text
$HTTP["host"] =~ "(^|\.)daisyonline\.example\.com$" {
        server.document-root    = "/home/user/kados/public"
}
```

Restart lighttpd

`service lighttpd restart`

You can now access the service by going to `http://daisyonline.example.com`

## Apache2

The information within this section in only relevant if you setup a service with Apache2. We will not cover how to setup apache2 with PHP as there are many ways to archive it.

### Soft link

Assume you already have apache2 with php running, you can simply create a link to the public folder in your server document root. Lets say you your domain is `example.com`, your document root is `/var/www` and your code exists in `/home/user/kados` then all you need to do is execute

`# ln -s /home/user/kados/public /var/www/daisyonline`

You can now access the service by going to `http://example.com/daisyonline`

### Virtual host

If you prefer to setup a service with a virtual host and the above assumptions are given, then

Create a copy of the default site

`# cp /etc/apache2/sites-available/default /etc/apache2/sites-available/kados.com`

Open the file and add a line after ServerAdmin

`ServerName daisyonline.kados.com`

Change Document Root to 

`DocumentRoot /home/user/kados/public`

Save and close.

Now activate the host

`# a2ensite example.com`

Restart apache2

`sudo service apache2 restart`

You can now access the service by going to `http://daisyonline.example.com`