* Configuration in /Config/Routes.php
* Use import : Harps/Core/Route

## Basic routing :

In Harps, to define a new usable route you just need to give the uri and the callable/controller. Exemples:

##### For controllers:
```php
Route::get('/', "Default@index");
```
Here this will redirect to the index function in the DefaultController if we go to the base of the website. The controller is called like that : ControllerName@StaticFunction.


##### For callables (functions):

```php
Route::get('/hello', function() {
    return "Hello world!";
});
```
In this case if we go to the uri /hello, the function will be called and "Hello world!" will be displayed.


## HTTP Method Request :

We have seen above how to use the Route::get() function, the fact is this fonction is usable only for the "GET" HTTP Method, the functions have all the same name as the desired HTTP Method :

```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
Route::patch($uri, $callback);
```

They are also others useful functions :

```php
Route::any($uri, $callback); // Autorize all HTTP methods to access this route
Route::match(["post", "get"], $uri, $callback); // Autorize only given HTTP method(s)
```
Another function is the Route::group() function, you can use it to redirect multiple uris to the same callback :

```php
Route::group(["/document" => "GET", "/doc" => "POST"], $callback);
```


## Unknown Variables :

The perfect routing system can't be done without unknown variables, they can be useful in a lot of situations, exemples :

```php
Route::get('/user/{username}', function($username) {
    return $username;
});
```

```php
Route::get('/posts/{idpost}/comments/{idcomment}', function($idpost, $idcomment) {
	return "Comment " . $idcomment . " from the post " . $idpost;
});
```

So to use them, you need to put the unknown variable in braces and name it. If you use a callable callback the variables will be stored in order in the callable's arguments (Like above exemple).


For Controllers, the first function's argument is the one who will receive the unknows variables in array as key for variable name and value for variable value. Exemple :

```php
// The Route to access the Controller
Route::get('/user/{username}', "Default@ViewUserProfil");
```

```php
// The Controller in /App/Controllers/DefaultController.php
namespace App\Controllers;
use Harps\Controllers\Controller;

class DefaultController extends Controller
{
	public static function ViewUserProfil($request) {
		return $request["username"];
	}
}
```

Imagine a request like http://mywebsite.com/user/john, in the above's case the output will be "john", simple as that.


### Constraints :

You can define contraints for your unknown variables using the where() function, in this function you can define a Regex like :

```php
Route::get('/posts/{id}', $callback)->where(["id" => '[0-9]+']);
```

In the where() function you set an array with the unknown variable as key and the Regex as value, in this case the Regex will be modified to "/^[0-9]+$/" to take all the input.

A constraint will block the route if the unknown variable doesn't match.