# Object Oriented Programming 
- [Introduction](#introduction)

<a name="introduction"></a>
## Introduction
Object-Oriented Programming is a programming paradigm that revolves around the concept of objects.
In this simple course I will talk about the four pillars of the OOP:
* Inheritance
* Polymorphism
* Encapsulation
* Abstraction

But before that, let's introduce you to classes and object in PHP.

## Classes and Objects
In PHP, a class is a blueprint for creating objects. To define a class, we use the `class` keyword. Here's an example of a simple `Person` class:
```php
class Person {
    // Properties (Attributes)
    public $name;
    public $age;

    // Constructor
    public function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    // Methods (Behaviors)
    public function greet() {
        echo "Hello, my name is {$this->name} and I am {$this->age} years old.";
    }
}
```
### Creating Objects
To create an object from a class, we use the new keyword `new`. Here's how we can create a `Person` object:
```php
$person1 = new Person("Samir", 30);
$person2 = new Person("Fatma", 25);
```
### Accessing Properties and Methods
We can access an object's properties and methods using the arrow (->) operator. For example:
```php
echo $person1->name; // Output: Samir
echo $person2->age;  // Output: 25

$person1->greet();   // Output: Hello, my name is Samir and I am 30 years old.
```

## Encapsulation
In OOP, encapsulation means restricting access to certain properties or methods. We can control access by using access modifiers:
* public: No restrictions; accessible from anywhere.
* private: Only accessible within the class.
* protected: Accessible within the class and its subclasses (child classes).
For example, we can make the `age` property private:
```php
class Person {
    public $name;
    private $age;

    public function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    public function greet() {
        echo "Hello, my name is {$this->name} and I am {$this->age} years old.";
    }
}
```

## Inheritance
Inheritance allows us to create a new class (subclass) based on an existing class (superclass). The subclass inherits properties and methods from the superclass.
```php
class Student extends Person {
    public $studentId;

    public function __construct($name, $age, $studentId) {
        parent::__construct($name, $age);
        $this->studentId = $studentId;
    }

    public function study() {
        echo "{$this->name} is studying.";
    }
}
```

In this example, the Student class extends the Person class and adds a `studentId` property and a `study` method.