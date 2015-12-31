# Welcome to the Dreamcoil wiki!

Dreamcoil — A simple PhP Framework for all the smooth people on the blue planet.

## Installing

Your web directory should point to __[public/index.php](https://github.com/dreamcoil/dreamcoil/blob/master/public/index.php)__ (__absolute__). However Dreamcoil can also be called __relative__, so you can install dreamcoil in a sub directory of your web directory. Something like: `http://sub-directory/dreamcoil/public/`. The *__absolute__* method is recommend for production and live enviroments.

Run `git submodule init` and `git submodule update` to install the latest Version of the Framework.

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

## Simple routing 
```php
$route = new \Dreamcoil\View();

if($route->is('/dashboard')) App\Dashbaord::load();

if($route->group('user'))
{

	if($route->is('show/{id}')) App\User::show($route->data['id']);

	if($route->is('edit')) App\User::edit();

}
```

## Example class
```php
namespace App;

use \Dreamcoil\Layout;
use \Dreamcoil\Phase;
use \Dreamcoil\View;

class Dashboard extends Phase
{

	public class load()
	{

		$view = new View();

		$layout = new('dashobard');

		$view->inc('dashboard.load');

	}

}
```

## Updating

Dreamcoil is based on git submodules. If you want to get more information about this method go [here](http://www.git-scm.com/book/en/v2/Git-Tools-Submodules).

So you can update the framework with pulling the newest commits. 
Use `git submodule foreach git pull origin master` for getting the newest version of Dreamcoil. If you want to have a look at the framework go [ahead](https://github.com/dreamcoil/framework).
