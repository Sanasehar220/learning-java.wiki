##  Q1:What are modifiers in Java?
Modifiers are keywords that are added to change meaning of a definition. In Java, modifiers are catagorized into two types,

Access control modifier
Non Access Modifier
##  1) Access control modifier:

Java language has four access modifier to control access levels for classes, variable methods and constructor.

#  Default : Default has scope only inside the same package
#  Public : Public scope is visible everywhere
#  Protected : Protected has scope within the package and all sub classes
#  Private : Private has scope only within the classes
##  2) Non-access Modifier:

Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties.Types of Non-access modifiers are,

# Final:Modifier is used to declare a field as final i.e. it prevents its content from being modified. Final field must be initialized when it is declared.
# Static:Modifiers are used to create class variable and class methods which can be accessed without instance of a class.
# Synchronized:When a method is synchronized it can be accessed by only one thread at a time.
# Volatile:Volatile modifier tells the compiler that the volatile variable can be changed unexpectedly by other parts of your program.
Q1: What is construtor? 
Constructor in java is a special type of method that is used to initialize the object.

Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.
## Rules for creating java constructor

There are basically two rules defined for the constructor.

Constructor name must be same as its class name
Constructor must have no explicit return type
Types of java constructors

There are two types of constructors:

1. Default constructor (no-arg constructor)
2. Parameterized constructor
# Java Default Constructor:

A constructor that have no parameter is known as default constructor.
Syntax of default constructor:

<class_name>(){}
   If there is no constructor in a class, compiler automatically creates a default constructor.
# Java parameterized constructor:

A constructor that have parameters is known as parameterized constructor.
## Why use parameterized constructor?

Parameterized constructor is used to provide different values to the distinct objects.
