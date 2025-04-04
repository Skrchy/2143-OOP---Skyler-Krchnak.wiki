Welcome to the 2143-OOP---Skyler-Krchnak wiki!

# OOP Wiki

## Core OOP Concepts

### Classes and Objects
- **Classes** are blueprints for creating objects. They define the properties (variables) and behaviors (methods) that their objects will have. 
- **Objects** are instances of classes and represent real-world entities.

### Instance Variables
- **Instance Variables** are variables defined inside a class but outside of methods. They hold data that is unique to each instance of the class.

### Member Variables
- **Member Variables** are variables that belong to a class or instance of a class. They store data and can be accessed by methods within the class.

### Class Variables
- **Class Variables** are shared across all instances of a class. They are not specific to any instance and can be accessed using the class name.

### Methods
- **Methods** are functions defined within a class that describe the behaviors or actions that an object can perform.

### Static Methods and Variables
- **Static Methods** are methods that belong to the class itself rather than instances of the class. They are accessed via the class name.
- **Static Variables** are variables that are shared by all instances of the class.

### Constructors and Destructors
- **Constructors** are special methods used to initialize an object when it is created.
- **Destructors** are methods that are called when an object is destroyed to clean up resources.

### Encapsulation
- **Encapsulation** is the bundling of data (variables) and methods that operate on that data within a single unit (class). It restricts access to certain details of the object and hides implementation details.

### Inheritance
- **Inheritance** allows one class to inherit the properties and behaviors of another class, enabling code reuse.

### Polymorphism
- **Polymorphism** allows objects of different classes to be treated as objects of a common superclass. It is often used with inheritance to allow for method overriding.

### Method Overloading
- **Method Overloading** is the ability to define multiple methods with the same name but with different parameters.

### Operator Overloading
- **Operator Overloading** allows you to redefine the behavior of operators (like `+`, `-`) for objects of a class.

### Multiple Inheritance
- **Multiple Inheritance** is when a class inherits from more than one class, gaining properties and methods from multiple sources.

### Abstract Classes and Methods
- **Abstract Classes** are classes that cannot be instantiated and are meant to be inherited by other classes.
- **Abstract Methods** are methods that are declared but not defined in an abstract class. Subclasses must implement them.

### Interfaces
- **Interfaces** define a contract that classes can implement, specifying the methods a class must provide without implementing them.

### Virtual Functions (V-Table and Dynamic Dispatch)
- **Virtual Functions** allow for dynamic method resolution, enabling subclasses to provide their own implementation while maintaining a consistent interface.

---

## Object Relationships and Design Principles

### Object Relationships (Association, Aggregation, Composition)
- **Association** is a general relationship between two classes.
- **Aggregation** is a special form of association where one object contains another but both can exist independently.
- **Composition** is a stronger form of aggregation where the lifetime of the contained object depends on the containing object.

### Composition vs Aggregation
- **Composition** implies ownership, while **Aggregation** implies a looser relationship where the contained object can exist independently.

### Delegation
- **Delegation** involves an object handing over responsibility for some task to another object.

### Cohesion and Coupling
- **Cohesion** refers to how closely related the methods and properties of a class are.
- **Coupling** refers to the degree of dependency between classes. Lower coupling is preferred for flexibility.

### Encapsulation vs Information Hiding
- **Encapsulation** is the bundling of data and methods in a class.
- **Information Hiding** is the practice of hiding the internal details of a class to protect its integrity and reduce complexity.

### Separation of Concerns (SoC)
- **Separation of Concerns** is the design principle of organizing code into distinct sections, each responsible for a specific functionality.

### Dependency Injection
- **Dependency Injection** is a technique where an object's dependencies (other objects) are provided to it rather than created internally.

### Message Passing
- **Message Passing** is the process where objects communicate by sending messages (method calls) to one another.

### Mixin Classes
- **Mixin Classes** are classes that provide methods to be inherited by other classes, typically for reusable functionality.

---

## OOP Design Principles and Patterns

### Object-Oriented Design Principles
- These principles guide how to structure code and classes effectively to ensure maintainability and scalability.

### SOLID Principles
- **Single Responsibility Principle (SRP)**: A class should have one and only one responsibility.
- **Open-Closed Principle (OCP)**: A class should be open for extension but closed for modification.
- **Liskov Substitution Principle (LSP)**: Objects should be replaceable with instances of their subtypes without altering correctness.
- **Interface Segregation Principle (ISP)**: Clients should not be forced to depend on interfaces they do not use.
- **Dependency Inversion Principle (DIP)**: High-level modules should not depend on low-level modules. Both should depend on abstractions.

### Design Patterns (Creational, Structural, Behavioral)
- **Creational Patterns** deal with object creation mechanisms (e.g., Singleton, Factory).
- **Structural Patterns** focus on how objects and classes are organized (e.g., Adapter, Composite).
- **Behavioral Patterns** focus on communication between objects (e.g., Strategy, Observer).

---

## Exception Handling and Memory Management

### Exception Handling
- **Exception Handling** is the mechanism used to handle runtime errors, preventing the program from crashing.

### Memory Management
- **Memory Management** deals with the allocation and deallocation of memory resources, ensuring that memory is used efficiently.
- **Garbage Collection** automatically manages memory allocation and deallocation in languages like Java.
- **Smart Pointers (C++ Specific)** help manage memory more safely by automatically deallocating memory when no longer needed.

---

## UML and Software Modeling

### UML Diagrams and Modeling
- **UML Diagrams** help visualize the design of a system. Common diagrams include:
  - **Use Case Diagrams**: Show interactions between users and the system.
  - **Class Diagrams**: Show the static structure of classes and their relationships.
  - **Sequence Diagrams**: Show how objects interact over time.

---

## Other OOP Concepts

### Duck Typing
- **Duck Typing** refers to the concept where an object's suitability is determined by the presence of certain methods or properties rather than its actual type.

### Singleton vs Static Class
- A **Singleton** ensures a class has only one instance and provides a global access point.
- A **Static Class** only allows static members and cannot be instantiated.

### Factory Method Pattern
- The **Factory Method Pattern** provides an interface for creating objects in a superclass but allows subclasses to alter the type of created objects.
