# Simple PHP Router 
> ⚠️⚠️⚠️ **You can find the entire course code under its specific branch**
## Catching the URL
Go back to our `index.php` and delete everything! <br />
Now, when we visit `http://localhost:8000` we should see a blank page.

> :warning: **Do not forget to run the PHP webserver using the command**
```shell
php -S localhost:8000
```
What will happen if we try to visit a non existing URL? <br />
Ok! let's do it! <br />
Visit the URL `http://localhost:8000/hello` and see for yourself. <br />
A blank page as well!
### Global variables
To see what is really happening, we can get the help of what we call _Global variables_ in PHP. One of the most useful global variable is the `$_SERVER` variable. <br />
Let's dump what is inside!

#### dumping variables
To dump a variable we use the function `var_dump()`
```php
var_dump($_SERVER);
```
![image](https://github.com/imycroft/wamel/assets/7629681/319d1514-6a50-42fb-9c87-e13a7b28b6d0) <br />
> Your index.php should resemble the image above <br />

Now, go to your browser and hit refresh, you should see a hard to read long text 😆 

Let's make it human readable 😉

```php
echo '<pre>';
var_dump($_SERVER);
echo '</pre>';
die();
```
Now your index.php should resemble this: 

![image](https://github.com/imycroft/wamel/assets/7629681/638d9731-b506-4cc3-a78b-32c39439b646)

Now, save and refresh! You should get a beautiful, well structured array with useful information!

If your URL is same as mine `http://localhost:8000/hello` you must have noticed something interresting!

`["REQUEST_URI"] => string(6) "/hello"` This line caught exactly what we typed in the URL.

Let's visit another URL just to be sure! `http://localhost:8000/algeria`

Hit enter, and check the value of the `REQUEST_URI` key. As expected! this variable catches exactly what we type in the URL! Interesting! 

Let's display a message depending on what is inside this variable, to do this let's put the value of `REQUEST_URI` in a variable 
```php
$uri = $_SERVER['REQUEST_URI']
// YES This is how we access the value of REQUEST_URI
```
Now let's display the message _You are visiting the home page_ if the user visits `/` and _This is about page_ if the user visits `/about`, and if the user visits any other url we display a _Page not found!_ message.
```php
$uri = $_SERVER['REQUEST_URI']
if ($uri == '/') {
    echo 'You are visiting the home page';
} elseif ($uri == '/about') {
    echo 'This is about page';
} else {
    echo 'Page not found!';
}
```
Save and visit `http://localhost:8000`, you should see a page with a _You are visiting the home page_ message! 

Visit the about page at the url `http://localhost:8000/about` You should get a _This is about page_!

Now try to visit any other url, you will get a Page not Found!

Congratulations! You have successfully created your first router! 

### Using pages
Instead of just echoing string to the user, let's create real pages and provide them to the user! 

Go to vscode and create three pages:
* home.php
* about.php
* 404.php
To keep a clean structure, let's put these three files inside a directory.

Create a new directory by the name `views` and put the 3 files inside. 

By now, your vscode should look like this: 

![image](https://github.com/imycroft/wamel/assets/7629681/d44d1264-b0f4-40d1-b999-77d44f939006)

Ok, let's put some html inside our views!

Open the `home.php` file, type ! and vscode will pop an emmet abbreviation for `DOCTYPE html`, hit enter and vscode will insert all the necessary code for a simple html page.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Home Page</title>
</head>
<body>
    <h1> This is home page </h1>
</body>
</html>
```
Edit your home page to look like the code above, or just copy past it, it is simple html.

Do the same for the two other files, just change the `title` and the `h1` value to the correspondent values.

Of course you can put whatever you want inside this files!

Now let's show these pages to the user! we will provide these pages as follow:
* / => home.php
* /about => about.php
* any => 404.php

Open `index.php`, delete the echo statements, we will replace them by the actual pages!
```php
$uri = $_SERVER['REQUEST_URI'];

if ($uri == '/') {
    require 'views/home.php';
} elseif ($uri == '/about') {
    require 'views/about.php';
} else {    
    require 'views/404.php';
}
```
> The _require_ keywork just includes the page next to it

Now try to visit any url, you should see the expected page!

## Make a cleaner code
Let's make our code cleaner. 

Do you remember the code that we used to dump the value of the $_SERVER global variable? Yes this one:
```php
echo '<pre>';
var_dump($_SERVER);
echo '</pre>';
die();
```
We are going to use it a lot! So why not put it in a separate function? Let's call it `dd()` (for dump and die, in the end this is what it does 😝).

So let's create a new file and give it a name `functions.php`, we will put useful functions in it later, but for now we will just put the `dd()` function inside:
> functions.php
```php
function dd()
{
    echo '<pre>';
    var_dump($_SERVER);
    echo '</pre>';
    die();
}
```
Let's include this file in our` index.php` so we can use the dd() function.
> index.php
```php
require 'functions.php';

$uri = $_SERVER['REQUEST_URI'];

if ($uri == '/') {
    require 'views/home.php';
} elseif ($uri == '/about') {
    require 'views/about.php';
} else {
    require 'views/404.php';
}
```
Your `index.php` should now look like the code above.

Now instead of hardcoding the URIs and the pages in `if else` statements, let's use what we have learn before: Arrays!

Let's put the URIs and pages in an [associative array](https://github.com/imycroft/wamel/wiki/PHP-beginners#associative-arrays) like so:
```php
$routes = [
    '/' => 'views/home.php',
    '/about' => 'views/about.php',
];
```
Now all we need to do is check if the requested URI corresponds to any of our keys then require the key's value! if not, require the 404.php page!

To check if a key exists in an array, we use the built-in PHP function `array_key_exists()`

So our index.php will look like so:
> index.php
```php
require 'functions.php';

$uri = $_SERVER['REQUEST_URI'];

$routes = [
    '/' => 'views/home.php',
    '/about' => 'views/about.php',
];

if (array_key_exists($uri, $routes)) {
    require $routes[$uri];
} else {
    require 'views/404.php';
}
```
Save and test! 

This is a much cleaner router! 

Just for the sake of the tutorial, we are routing the URI directly to the views, of course in an MVC architecture this is forbidden! 

In the next chapter we will create the **controllers** and see how to use them!

## Let's add Controllers!
Now that our router is working fine, it is time introduce the concept of controllers. Think of Controllers as a way to link between the views and the database, with an additional layer of security.
As I said before, in an MVC architecture, it is prohibited to directly access the views, so let's add a controller to our project. In order to do that, we are going to create a folder named _controllers_ and put our controllers inside.

![image](https://github.com/imycroft/wamel/assets/7629681/1c82b20e-4654-4bc4-832b-e58ce4a4c4d8)

Don't give attention to _.gitignore_ and _README.md_ files, you do not need them for the moment, beside of that your project structure should look exactly like the picture above.

Open the _HomeController.php_, and add a line of code that requires a specific view file, in our case let's require _home.php_
```php
<?php
require 'views/home.php';
```
Now, let's go to our _index.php_ and have our router call this Controller when the user visit the `/` URL:
```php
$routes = [
    '/' => 'controllers/HomeController.php',
    '/about' => 'controllers/AboutController.php',
];
```
Do the same thing for AboutController.php
```php
<?php
require 'views/about.php';
```
Try to visit the two links to make sure everything works fine.

### Adding a simple navbar
To make easy for us to visit the links, let's create a simple navbar for our views. For that, create a new folder inside _views_ and name it _components_ 
inside _components_ create a file and name it _navbar.php_ and put this code inside: 
```html
<div style="display: flex; padding: 10px;">
        <a href="/">Home</a>
        <span style="width: 10px;"></span>
        <a href="/about">About</a>
</div>
```
It is a simple html code that creates two links, so we can easily browse our website. Save the file, and go to the views folder, open _home.php_ and make sure your body tag looks like this:
```html
<body>
    <?php require 'components/navbar.php'; ?>
    <h1> This is home page </h1>
</body>
```
Do the same thing for _about.php_

If you did everything right, you should have ended up with something like this:

![image](https://github.com/imycroft/wamel/assets/7629681/3b0e5d09-92c0-4306-a66b-d8b88288ad81)

## Passing data to the view
Until now we were just showing static content to the user, it is time to pass some data from our controller to the views! <br />
So let's open our HomeController.php and add a variable named $user:
```php
$user = 'walid';
require 'views/home.php';
```
You can put whatever you want inside. To access this variable from the view, we just have to _echo_ it:
```php
Hello <?php echo $user; ?>
```
In PHP, if we just want to echo a variable, we can use a shorter syntax like that:
```php
<?= $user ?>
```
Your _home.php_ now should be similar to this:
```php
<body>
    <?php require 'components/navbar.php'; ?>
    <h1> This is home page </h1>
    <h2> Hello <?= $user ?></h2>
</body>
```

Now, upon visiting localhost:8000 you should have something similar to this:

![image](https://github.com/imycroft/wamel/assets/7629681/61c5c03a-331a-4fee-b853-0fe9ab032f4f)

The simple Router course is finished, you can download the entire code from the gitHub repo under the [simple_php_router](https://github.com/imycroft/wamel/tree/simple_php_router) branch.
