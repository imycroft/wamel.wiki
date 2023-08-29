# Simple PHP Router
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

Do the same for the two other files, just change the title and the h1 value to the correspondent values.


