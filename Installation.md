__Let's get started with the installation of Dreamcoil!__

Your web directory should point to __[public/index.php](https://github.com/dreamcoil/dreamcoil/blob/master/public/index.php)__ (__absolute__). However Dreamcoil can also be called __relative__, so you can install dreamcoil in a sub directory of your web directory. Something like: `http://sub-directory/dreamcoil/public/`. The *__absolute__* method is recommend for production and live enviroments.

Run `git submodule init` and `git submodule update` to install the latest Version of the Framework.

The next step is to load all composer packages with `composer init` and then `composer update`

Dreamcoil requires an Apache2 webserver and a `.htaccess` file, which looks like this:
```conf
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews
    </IfModule>

    RewriteEngine On

    # Redirect Trailing Slashes...
    RewriteRule ^(.*)/$ /$1 [L,R=301]

    # Handle Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>
```

You can test your setup by visiting `http://PATH-TO-INSTALLATION/hello`. The welcome site should welcome you to Dreamcoil.

![Welcome Page](https://raw.githubusercontent.com/dreamcoil/dreamcoil/master/hello.JPG)
