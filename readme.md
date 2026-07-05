# Java Classes and OOP Interview Preparation

This README is a quick revision guide for Java class and object-oriented programming topics. Each section includes a simple definition, key interview points, and a small example.

## Table of Contents

- [1. Java OOP](#1-java-oop)
- [2. Java Classes and Objects](#2-java-classes-and-objects)
- [3. Java Class Attributes](#3-java-class-attributes)
- [4. Java Class Methods](#4-java-class-methods)
- [5. Java Class Challenge](#5-java-class-challenge)
- [6. Java Constructors](#6-java-constructors)
- [7. Java this Keyword](#7-java-this-keyword)
- [8. Java Modifiers](#8-java-modifiers)
- [9. Java Encapsulation](#9-java-encapsulation)
- [10. Java Packages and API](#10-java-packages-and-api)
- [11. Java Inheritance](#11-java-inheritance)
- [12. Java Polymorphism](#12-java-polymorphism)
- [13. Java super Keyword](#13-java-super-keyword)
- [14. Java Inner Classes](#14-java-inner-classes)
- [15. Java Abstraction](#15-java-abstraction)
- [16. Java Interface](#16-java-interface)
- [17. Java Anonymous Classes](#17-java-anonymous-classes)
- [18. Java Enum](#18-java-enum)
- [19. Java User Input](#19-java-user-input)
- [20. Java Date](#20-java-date)

## 1. Java OOP

**Definition:** OOP stands for Object-Oriented Programming. It is a programming style where code is organized around objects. An object contains data and behavior.

**Main OOP principles:**

- **Class:** A blueprint for creating objects.
- **Object:** A real instance of a class.
- **Encapsulation:** Hiding data and controlling access using methods.
- **Inheritance:** Reusing properties and methods from another class.
- **Polymorphism:** One method or object behaving in different ways.
- **Abstraction:** Showing only important details and hiding internal logic.

**Example:**

```java
class Car {
    String brand = "Toyota";

    void drive() {
        System.out.println("Car is driving");
    }
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Car();
        System.out.println(myCar.brand);
        myCar.drive();
    }
}
```

## 2. Java Classes and Objects

**Definition:** A class is a template or blueprint. An object is created from a class and has its own copy of class attributes.

**Syntax:**

```java
class Student {
    String name = "Ali";
    int age = 20;
}
```

**Example:**

```java
class Student {
    String name = "Ali";
    int age = 20;
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();

        System.out.println(s1.name);
        System.out.println(s1.age);
    }
}
```

**Interview point:** A class does not use memory for object data until an object is created.

## 3. Java Class Attributes

**Definition:** Attributes are variables inside a class. They are also called fields or properties.

**Example:**

```java
class Employee {
    int id = 101;
    String name = "Sara";
    double salary = 50000.0;
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        System.out.println(emp.id);
        System.out.println(emp.name);
        System.out.println(emp.salary);
    }
}
```

**Changing attribute values:**

```java
class Employee {
    String name = "Sara";
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();
        emp.name = "Ahmed";

        System.out.println(emp.name);
    }
}
```

## 4. Java Class Methods

**Definition:** Methods are functions inside a class. They define the behavior of objects.

**Example:**

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        int result = calc.add(10, 20);

        System.out.println(result);
    }
}
```

**Static method vs non-static method:**

```java
class Demo {
    static void staticMethod() {
        System.out.println("Called without object");
    }

    void instanceMethod() {
        System.out.println("Called with object");
    }
}

public class Main {
    public static void main(String[] args) {
        Demo.staticMethod();

        Demo obj = new Demo();
        obj.instanceMethod();
    }
}
```

## 5. Java Class Challenge

**Practice task:** Create a `BankAccount` class with account holder name, balance, deposit method, and withdraw method.

**Example solution:**

```java
class BankAccount {
    String holderName;
    double balance;

    void deposit(double amount) {
        balance += amount;
    }

    void withdraw(double amount) {
        if (amount <= balance) {
            balance -= amount;
        } else {
            System.out.println("Insufficient balance");
        }
    }

    void showBalance() {
        System.out.println(holderName + " balance: " + balance);
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();
        account.holderName = "Awais";
        account.balance = 1000;

        account.deposit(500);
        account.withdraw(300);
        account.showBalance();
    }
}
```

## 6. Java Constructors

**Definition:** A constructor is a special method that runs automatically when an object is created. It is used to initialize objects.

**Rules:**

- Constructor name must be the same as class name.
- Constructor has no return type.
- If no constructor is created, Java provides a default constructor.

**Example:**

```java
class Student {
    String name;
    int age;

    Student(String studentName, int studentAge) {
        name = studentName;
        age = studentAge;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Ali", 20);

        System.out.println(s1.name);
        System.out.println(s1.age);
    }
}
```

## 7. Java this Keyword

**Definition:** The `this` keyword refers to the current object.

**Common uses:**

- To access current class attributes.
- To solve name conflicts between local variables and instance variables.
- To call another constructor in the same class.

**Example:**

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void showInfo() {
        System.out.println(this.name + " is " + this.age + " years old");
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Sara", 21);
        s1.showInfo();
    }
}
```

## 8. Java Modifiers

**Definition:** Modifiers are keywords that change the access level or behavior of classes, attributes, methods, and constructors.

### Access Modifiers

| Modifier | Access Level |
| --- | --- |
| `public` | Accessible from anywhere |
| `private` | Accessible only inside the same class |
| `protected` | Accessible in same package and child classes |
| default | Accessible only inside the same package |

### Non-Access Modifiers

| Modifier | Meaning |
| --- | --- |
| `static` | Belongs to the class, not object |
| `final` | Cannot be changed, overridden, or inherited depending on usage |
| `abstract` | Incomplete class or method |

**Example:**

```java
class Example {
    public String name = "Ali";
    private int age = 20;
    static String country = "Pakistan";
    final int maxMarks = 100;

    public int getAge() {
        return age;
    }
}
```

## 9. Java Encapsulation

**Definition:** Encapsulation means hiding class data by making attributes private and providing public getter and setter methods.

**Benefits:**

- Protects data from direct access.
- Adds validation before changing values.
- Makes code easier to maintain.

**Example:**

```java
class Person {
    private String name;
    private int age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person();
        p.setName("Awais");
        p.setAge(22);

        System.out.println(p.getName());
        System.out.println(p.getAge());
    }
}
```

## 10. Java Packages and API

**Definition:** A package is a group of related classes. Packages help organize code and avoid class name conflicts.

**Types of packages:**

- **Built-in packages:** Provided by Java, for example `java.util`, `java.time`, `java.io`.
- **User-defined packages:** Created by programmers.

**Using built-in package example:**

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        names.add("Ali");
        names.add("Sara");

        System.out.println(names);
    }
}
```

**User-defined package example:**

```java
package mypackage;

public class Message {
    public void sayHello() {
        System.out.println("Hello from package");
    }
}
```

## 11. Java Inheritance

**Definition:** Inheritance allows one class to use fields and methods of another class.

**Important terms:**

- **Parent class / superclass:** The class being inherited from.
- **Child class / subclass:** The class that inherits.
- Java uses the `extends` keyword for inheritance.

**Example:**

```java
class Animal {
    void eat() {
        System.out.println("Animal is eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog is barking");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.eat();
        dog.bark();
    }
}
```

**Interview point:** Java does not support multiple inheritance with classes, but it supports multiple inheritance through interfaces.

## 12. Java Polymorphism

**Definition:** Polymorphism means "many forms". It allows the same method name or object reference to behave differently.

### Compile-Time Polymorphism: Method Overloading

**Definition:** Same method name with different parameters in the same class.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

### Runtime Polymorphism: Method Overriding

**Definition:** A child class provides its own implementation of a parent class method.

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat says meow");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Cat();
        animal.sound();
    }
}
```

## 13. Java super Keyword

**Definition:** The `super` keyword refers to the parent class.

**Common uses:**

- To call a parent class constructor.
- To call a parent class method.
- To access a parent class variable.

**Example:**

```java
class Animal {
    String type = "Animal";

    Animal() {
        System.out.println("Animal constructor");
    }

    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    String type = "Dog";

    Dog() {
        super();
        System.out.println("Dog constructor");
    }

    void printType() {
        System.out.println(super.type);
        System.out.println(this.type);
    }

    void sound() {
        super.sound();
        System.out.println("Dog barks");
    }
}
```

## 14. Java Inner Classes

**Definition:** An inner class is a class declared inside another class.

**Why use inner classes?**

- To group related classes together.
- To access outer class members.
- To improve code organization.

**Example:**

```java
class Outer {
    int x = 10;

    class Inner {
        void show() {
            System.out.println("Value of x: " + x);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();

        inner.show();
    }
}
```

## 15. Java Abstraction

**Definition:** Abstraction means hiding implementation details and showing only essential features.

**Abstract class rules:**

- Declared using the `abstract` keyword.
- Can have abstract and non-abstract methods.
- Cannot be directly instantiated.
- Child classes must implement abstract methods.

**Example:**

```java
abstract class Vehicle {
    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Bike extends Vehicle {
    @Override
    void start() {
        System.out.println("Bike started");
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle vehicle = new Bike();
        vehicle.start();
        vehicle.stop();
    }
}
```

## 16. Java Interface

**Definition:** An interface is a fully abstract type used to define a contract for classes.

**Interface points:**

- Declared using the `interface` keyword.
- Implemented using the `implements` keyword.
- Interface methods are public and abstract by default.
- Interface variables are public, static, and final by default.
- A class can implement multiple interfaces.

**Example:**

```java
interface Drawable {
    void draw();
}

interface Colorable {
    void color();
}

class Circle implements Drawable, Colorable {
    public void draw() {
        System.out.println("Drawing circle");
    }

    public void color() {
        System.out.println("Coloring circle");
    }
}

public class Main {
    public static void main(String[] args) {
        Circle circle = new Circle();
        circle.draw();
        circle.color();
    }
}
```

**Abstract class vs interface:**

| Abstract Class | Interface |
| --- | --- |
| Can have constructors | Cannot have constructors |
| Supports abstract and normal methods | Mainly defines a contract |
| A class can extend only one abstract class | A class can implement multiple interfaces |
| Used for shared base behavior | Used for capabilities |

## 17. Java Anonymous Classes

**Definition:** An anonymous class is a class without a name. It is used when you need to create a one-time implementation of a class or interface.

**Example with interface:**

```java
interface Greeting {
    void sayHello();
}

public class Main {
    public static void main(String[] args) {
        Greeting greeting = new Greeting() {
            public void sayHello() {
                System.out.println("Hello from anonymous class");
            }
        };

        greeting.sayHello();
    }
}
```

**Interview point:** Anonymous classes are often replaced by lambda expressions when the interface has only one abstract method.

## 18. Java Enum

**Definition:** An enum is a special class that represents a fixed set of constants.

**Example:**

```java
enum Day {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY
}

public class Main {
    public static void main(String[] args) {
        Day today = Day.MONDAY;

        switch (today) {
            case MONDAY:
                System.out.println("Start of week");
                break;
            case FRIDAY:
                System.out.println("Almost weekend");
                break;
            default:
                System.out.println("Regular day");
        }
    }
}
```

**Enum with constructor:**

```java
enum Level {
    LOW(1),
    MEDIUM(2),
    HIGH(3);

    private final int value;

    Level(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

## 19. Java User Input

**Definition:** Java can take input from users using the `Scanner` class from the `java.util` package.

**Example:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = input.nextLine();

        System.out.print("Enter your age: ");
        int age = input.nextInt();

        System.out.println("Name: " + name);
        System.out.println("Age: " + age);

        input.close();
    }
}
```

**Common Scanner methods:**

| Method | Use |
| --- | --- |
| `nextLine()` | Reads a full line |
| `next()` | Reads one word |
| `nextInt()` | Reads an integer |
| `nextDouble()` | Reads a decimal number |
| `nextBoolean()` | Reads true or false |

## 20. Java Date

**Definition:** Java provides date and time classes in the `java.time` package.

**Common classes:**

| Class | Use |
| --- | --- |
| `LocalDate` | Date without time |
| `LocalTime` | Time without date |
| `LocalDateTime` | Date and time |
| `DateTimeFormatter` | Formats date and time |

**Example:**

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class Main {
    public static void main(String[] args) {
        LocalDate today = LocalDate.now();
        LocalDateTime now = LocalDateTime.now();

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");
        String formattedDate = now.format(formatter);

        System.out.println("Date: " + today);
        System.out.println("Formatted date and time: " + formattedDate);
    }
}
```

## Quick Interview Questions

### What is the difference between class and object?

A class is a blueprint. An object is an instance created from that blueprint.

### What is encapsulation?

Encapsulation is the process of hiding data using private fields and providing controlled access through getters and setters.

### What is inheritance?

Inheritance allows a child class to reuse fields and methods of a parent class.

### What is polymorphism?

Polymorphism means one method or object can behave in different forms. Overloading is compile-time polymorphism, and overriding is runtime polymorphism.

### What is abstraction?

Abstraction hides internal implementation and shows only required features.

### What is the difference between abstract class and interface?

An abstract class is used when classes share common base behavior. An interface is used to define capabilities that multiple unrelated classes can implement.

### What is the use of `this`?

`this` refers to the current object.

### What is the use of `super`?

`super` refers to the parent class.

## Source Topics

These notes are based on the following Java learning topics:

- [Java OOP](https://www.w3schools.com/java/java_oop.asp)
- [Java Classes/Objects](https://www.w3schools.com/java/java_classes.asp)
- [Java Class Attributes](https://www.w3schools.com/java/java_class_attributes.asp)
- [Java Class Methods](https://www.w3schools.com/java/java_class_methods.asp)
- [Java Class Challenge](https://www.w3schools.com/java/java_challenges_class.asp)
- [Java Constructors](https://www.w3schools.com/java/java_constructors.asp)
- [Java this Keyword](https://www.w3schools.com/java/java_this.asp)
- [Java Modifiers](https://www.w3schools.com/java/java_modifiers.asp)
- [Java Encapsulation](https://www.w3schools.com/java/java_encapsulation.asp)
- [Java Packages / API](https://www.w3schools.com/java/java_packages.asp)
- [Java Inheritance](https://www.w3schools.com/java/java_inheritance.asp)
- [Java Polymorphism](https://www.w3schools.com/java/java_polymorphism.asp)
- [Java super Keyword](https://www.w3schools.com/java/java_super.asp)
- [Java Inner Classes](https://www.w3schools.com/java/java_inner_classes.asp)
- [Java Abstraction](https://www.w3schools.com/java/java_abstract.asp)
- [Java Interface](https://www.w3schools.com/java/java_interface.asp)
- [Java Anonymous](https://www.w3schools.com/java/java_anonymous.asp)
- [Java Enum](https://www.w3schools.com/java/java_enums.asp)
- [Java User Input](https://www.w3schools.com/java/java_user_input.asp)
- [Java Date](https://www.w3schools.com/java/java_date.asp)
