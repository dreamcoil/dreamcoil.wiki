# Welcome to the Dreamcoil wiki!

Dreamcoil is a lightweight PhP framework build for web applications.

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
