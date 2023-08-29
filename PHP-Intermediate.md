# PHP Intermediate level
- [Functions](#functions)
   - [Defining a function](#defining-a-function)
   - [Calling a function](#calling-a-function)
   - [Function with Default Parameters](#function-with-default-parameters)
- [Lambda functions](#lambda_functions)
   - [Defining Lambda Functions](#defining-lambda-functions)
   - [Using Lambda Functions](#using-lambda-functions)
   - [Multi-line Lambda Functions](#multi-line-lambda-functions)
***
<a name="functions"></a>
## Functions
A function is a reusable block of code that performs a specific task. Functions help you organize your code, make it more modular, and avoid repetition.
``
### Defining a Function:
To define a function in PHP, we use the `function` keyword followed by the function name and parentheses. Here's the basic syntax:
```php
function functionName(parameters) {
    // Function code
}
```
* functionName: This is the name you give to your function.
* parameters: These are the input values that the function can accept (optional).

#### Example:
Let's create a simple function that adds two numbers and returns the result:
```php
function addNumbers($num1, $num2) {
    $sum = $num1 + $num2;
    return $sum;
}
```

### Calling a Function:
Once we've defined a function, we can call it by using its name followed by parentheses. If the function has parameters, we need to provide the values for those parameters within the parentheses.

#### Example:
```php
$result = addNumbers(5, 7);
echo "The sum is: " . $result;
```
> This will output: The sum is: 12

### Function with Default Parameters:
We can assign default values to function parameters. If the caller doesn't provide a value, the default value will be used.

#### Example:
```php
function greet($name = "Guest") {
    echo "Hello, $name!";
}

greet();       // Outputs: Hello, Guest!
greet("Alice"); // Outputs: Hello, Alice!
```

<a name="lambda_functions"></a>
## Lambda functions
Also known as anonymous functions or closures, are a concise way to create small, nameless functions that can be used as arguments for other functions or assigned to variables. They are especially useful for writing inline functions that don't require a formal function declaration.

### Defining Lambda Functions:
Lambda functions are defined using the `fn` keyword, followed by a list of parameters in parentheses, an arrow (=>), and the function body. Here's the basic syntax:
```php
$lambdaFunction = fn(parameters) => expression;
```

#### Example:
```php
$add = fn($num1, $num2) => $num1 + $num2;
$result = $add(5, 7); // $result will be 12
```

### Using Lambda Functions:
Lambda functions are often used when a simple, short function is needed as an argument for another function. For example, the `array_map` function can be used with a lambda function to apply an operation to each element of an array:
```php
$numbers = [1, 2, 3, 4, 5];
$squared = array_map(fn($n) => $n * $n, $numbers);
// $squared will be [1, 4, 9, 16, 25]
```
### Multi-line Lambda Functions:
For more complex operations, we can use multi-line lambda functions enclosed in curly braces {}.

#### Example:
```php
$operation = fn($x, $y) => {
    $sum = $x + $y;
    $product = $x * $y;
    return "Sum: $sum, Product: $product";
};

echo $operation(3, 4);
// Outputs: Sum: 7, Product: 12
```