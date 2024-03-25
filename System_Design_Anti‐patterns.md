# Anti-patterns

The most frequently introduced bad solutions to problems are studied to avoid them in the future. Antipatterns are commonly encountered bad solutions.

# OOP Anti-patterns

**Base-Bin** - a parent class with a set of methods called by its subclasses and holds no value outside the context of these subclasses. Alternative: use Template Method or Delegate.

**Simple domain model** - Partition state and behavior of objects into domain and service layers. As a result, procedural code is obtained.

Note: Although considered an anti-pattern in the context of Object-Oriented Programming (as it separates the behavior and state of objects), it is nevertheless used in most real-world applications because such code is much easier to maintain.

**Call Super** - Exactly opposite of GoF Template Method. 

**Empty subclass failure** - is a violation of the Liskov Substitution Principle (LSP) of SOLID. It occurs when subclasses are created that cannot be used interchangeably with the base class in the context where the base class is expected.

**God-object** - is a software design anti-pattern where an object accumulates an excessive amount of code, responsibilities, functionality, and state.

**Object chess pull** - means placing objects into an object pool that do not meet the usage contract of objects in that pool. Each object pool should have a usage contract that all objects must adhere to.

**Yo-yo problem** - is an issue in software development characterized by excessive fragmentation of a class. Fragmentation should be conducted according to levels of abstraction, ensuring that the programmer reading the code has a clear understanding of the level of abstraction they are working at.

**X-ism (Singletonism)** - Refers to the excessive use of the X pattern. Patterns are beneficial only where they are truly advantageous. Before use, it's crucial to ensure that the context is appropriate and that the pattern solves the problem in the best possible way.

**Privatization** - refers to restricting client access to necessary methods (making them private). The interface belongs to those who will use it, not those who will implement it. Before designing the interface, analyze the requests of those who will use your system.