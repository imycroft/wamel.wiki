# Wamel PHP framework <br />(Skip this page if you are familiar with PHP)

- [Introduction](#introduction)
- [Tools for the journey](#tools)
    - [A good editor (VSCode)](#vscode)
    - [A nice terminal(Git bash)](#gitbash)
    - [Install PHP](#install_php)
- [Embarking on the wamel Tutorial Journey](#start_journey)
    - [Hello, World!](#hello_world)
    - [Variables](#variables)
    - [Conditional Statements and Boolean Logic](#condition_boolean)
    - [Arrays](#arrays)
    - [Associative arrays](#associative_arrays)
    - [Loops](#loops)

<a name="introduction"></a>
## Introduction
Welcome to wamel, a minimalist PHP framework designed with education in mind. The framework is tailored for those who are eager to learn about the fundamentals of web development and gain hands-on experience in building web applications.
<a name="tools"></a>
## Tools for the journey
<a name="vscode"></a>
### A good editor (VSCode)
In this tutorial I am going to use [VSCode](https://code.visualstudio.com/download), of course you can use any text editor that suits you the best.
Some alternatives are [PhpStorm](https://www.jetbrains.com/phpstorm/download/#section=windows) & [Sublime Text](https://www.sublimetext.com/3)
<a name="gitbash"></a>
### A nice terminal (Git bash)
Regardless of what OS you are using, you will always need a terminal!
In this tutorial I will use the [Git](https://git-scm.com/downloads) terminal. If you are using Linux, it comes with an integrated terminal, so you dont need to install anything.
<a name="install_php"></a>
### Install PHP
The easiest way to install php is by downloading [laragon](https://laragon.org/download/index.html). [wamp](https://www.wampserver.com/en/download-wampserver-64bits/), [mamp](https://www.mamp.info/en/downloads/) & [xampp](https://www.apachefriends.org/download.html) are good alternatives.
You can always download PHP from its official [website](https://www.php.net/downloads.php).
After installing PHP, run this code in your terminal, just to make sure everything is working:

```shell
php -v
```
If all is working as expected, you should receive a response displaying the current PHP version installed on your system. As of the moment this tutorial is being composed, the PHP version is 8.2.0.
<a name="start_journey"></a>
### Embarking on the wamel Tutorial Journey
Let's start our adventure by executing our first command!
If you are on windows, and have installed git bash, right click on the directory where you want to put the codes, and chose _git bash here_, this will open the git terminal, then type
```shell
mkdir wamel
```
This will create a directory by the name of wamel! Yes, you got it right! All of our code will reside within this designated directory. Naturally, feel free to assign any name you prefer.
Type `cd wamel` to enter the directory.
```shell
cd wamel
```
Now, type `code` to open **vscode** and start coding!
```shell
code
```
<a name="hello_world"></a>
### Hello, World!
Inside vscode, click the New File icon in the right panel, this will ask for a name, type index.php then hit enter. This will create a file by the name _index.php_ in the root of wamel directory.
Great! let's write our first PHP code. Click on the index.php (the file already created) and type:
```php
<?php
echo 'Hello, World!';
?>
```
Dont forget to save. <br />
Now, to run this code we need a web server, fortunately, PHP comes with its built-in server! <br />
To run the PHP web server, all we need to do is type:
```shell
php -S localhost:8000
```
This will run a web server on the port 8000. Visit this link using your favorite web browser. <br />
And voila! this is your first _Hello, World_ using PHP. 
Let's understand what we wrote: <br />

> **echo**: is a statement that allows you to display text or variables on the browser. <br />
> **'hello, world'**: This is a text string enclosed in single quotes. It's the content that you want to display on the webpage. 

We can also use `print` instead of `echo`, but `echo` is more popular.
<a name="variables"></a>
### Variables
To define a variable in PHP we use the dollar symbol `$`, for example this is a valid variable name: `$name`, now instead of just printing Hello, World in the browser, let's print `Hello wamel` using our new `$name` variable!
```php
<?php
$name = 'wamel';
echo 'Hello' . $name;
?>
```
As you have already noticed, we have to put any PHP code between the two tags `<?php & ?>` and must end every command with a semicolumn `;` <br />

> Let's understand what we wrote: <br />
```php
$name = 'wamel';
```
This PHP code put the string _wamel_ inside the variable `$name`, a string in PHP is a set of characters between single or double quotes. for example: "Hello" is a string, as well as 'World'.
```php
echo 'Hello' . $name;
```
We have already seen this code, the difference here is that we use the variable `$name` to print wamel, instead of having it hardcoded as a string. To combine the string 'Hello' with the variable `$name` we use what call a _concatenation symbole_, in PHP its a period `.`, In other languages its generally a `+` symbole. <br />
Now, the one million dollars question! Why using a variable when I can directly print wamel! <br />
Good question! <br />

In the example provided earlier, where the variable `$name` was utilized to display the "wamel" string, it may have seemed unnecessary—your observation was entirely accurate. However, in this context, it's essential to acknowledge that the exercise was carried out for educational purposes. In practical scenarios, the utilization of a variable to directly insert a static string is indeed not common practice. <br />

Variables come into play when situations involve uncertainty over their contents—such as user inputs or data retrieved from a database. Similarly, variables are employed when we intend to manipulate the content before presenting it to the user. For instance, transforming the "wamel" string to an all-uppercase "WAMEL" prior to display.

#### Another way of printing variables
Instead of using the concatenation symbole, we can use the double quotes to encapsulate the string like this `echo "Hello $name";`, however, this functionality is applicable solely within double-quoted strings and not within single-quoted strings.

<a name="condition_boolean"></a>
### Conditional Statements and Boolean Logic

#### Conditional Statements
Conditional statements enable you to execute specific blocks of code based on whether a certain condition is true or false. The most common conditional statements in PHP are `if`, `else if`, and `else`.

Example: Using `if` and `else`

```php
$age = 18;

if ($age >= 18) {
    echo "You are eligible to vote!";
} else {
    echo "You are not eligible to vote yet.";
}
```
#### Boolean logic
Boolean logic involves evaluating conditions that result in either true or false values. In PHP, you can use comparison operators such as ==, !=, <, >, <=, and >= to perform boolean evaluations.
```php
$x = 5;
$y = 10;

$greater = $x > $y;   // Evaluates to false
$equal = $x == $y;    // Evaluates to false

if ($greater) {
    echo "x is greater than y.";
} elseif ($equal) {
    echo "x is equal to y.";
} else {
    echo "x is less than y.";
}
```
##### Logical operators
logical operators such as && (AND), || (OR), and ! (NOT) allow you to combine multiple conditions and create more complex boolean expressions.
```php
$age = 25;
$isStudent = true;

if ($age > 18 && !$isStudent) {
    echo "You are an adult.";
} elseif ($age <= 18 || $isStudent) {
    echo "You are either a student or under 18.";
}
```
<a name="arrays"></a>
### Arrays
In this section, we'll delve into the concept of arrays in PHP. Arrays are versatile data structures that allow you to store multiple values under a single variable name. They are immensely useful for organizing and manipulating data in your code.

#### Creating an array
Here's how we can create an array:
```php
$fruits = ["apple", "banana", "orange", "grape"];
```

#### Accessing the array
Array elements are accessed using their indexes, which start from 0. For example:
```php
echo $fruits[0];   // Outputs: apple
echo $fruits[2];   // Outputs: orange
```

#### Adding and Modifying Array Elements
We can add elements to an array by assigning a value to the name of the array followed by []:
```php
$fruits[] = "kiwi";
```
To modify an existing element, assign a new value to its index:
```php
$fruits[1] = "pear";
```

<a name="associative_arrays"></a>
### Associative arrays
In this section, we'll explore associative arrays in PHP. Associative arrays are a powerful data structure that allows you to associate values with specific keys, providing a way to organize and access data in a more meaningful manner.<br />

While indexed arrays use numerical indices to access elements, associative arrays employ string keys to associate values with unique identifiers. This provides the flexibility to create collections where each element has a name or label.
#### Creating an Associative Array
Creating an associative array involves pairing keys with corresponding values. Here's an example:
```php
$student = [
    "name" => "Salim",
    "age" => 21,
    "major" => "Computer Science"
];
```
#### Accessing Elements in Associative Arrays
To access values in an associative array, we use the keys instead of numerical indexes:
```php
echo $student["name"];   // Outputs: Salim
echo $student["age"];    // Outputs: 21
```

#### Adding and Modifying Elements
We can add new elements to an associative array by assigning a value to a new key:
```php
$student["university"] = "USTHB University";
```
Modifying existing elements is similarly straightforward:
```php
$student["age"] = 23;
```
#### Array Functions for Associative Arrays
PHP offers various array functions tailored for associative arrays. For instance:
```php
$keys = array_keys($student);        // Retrieves all keys in the array
$values = array_values($student);    // Retrieves all values in the array
```
<a name="loops"></a>
### Loops
In this section, we'll delve into the world of loops in PHP. Loops are essential tools for executing a set of instructions repeatedly, allowing you to automate tasks and work with arrays or lists of data.
#### The `for` Loop
The `for` loop is used when you know how many times you want to execute a block of code. It consists of three parts: initialization, condition, and increment.
```php
for ($i = 1; $i <= 5; $i++) {
    echo "Iteration: $i <br>";
}
```
#### The while Loop
The `while` loop continues to execute a block of code as long as a specified condition remains true.
```php
$num = 1;
while ($num <= 3) {
    echo "Number: $num <br>";
    $num++;
}
```
#### Looping Through Arrays
Loops are often used to iterate through arrays, accessing each element one by one.
Example: Looping Through an Array
```php
$colors = ["red", "green", "blue"];

foreach ($colors as $color) {
    echo "Color: $color <br>";
}
```