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

# General programming anti-patterns

**Complexity** - introducing unnecessary complexity into the solution

**Action in distance** - for example: calling a database from the UI layer. Violates information expert.

**Accumulate and Fire** - classes are created and set, but are practically unused.

**Blind faith** - the programmer's blind faith that they are doing everything correctly. The developer does not check their code for operability or checks incompletely. 

**Boat anchor** - saving unused parts of the system. There is not a single reason to keep unnecessary code. Often, programmers just comment out code instead of deleting it. Later, commented-out code cannot be used because the context has changed. In worst case you can always recover old code from GIT.

**Active waiting** - busy spin. Left from old days: instead of waiting (Sleep()) we make the processor perfome some complex actions

**Cached failure** - when creating a flag, you should create moth methods - to set the flag and reset the flag

**The Diaper Pattern Stinks** - when we ignore errors (empty catch block). w/o logging, it's impossible to understand how the code really works, what is being executed and what is not. Log the error at every stage

**Type checking instead of polymorphism** - replace typeof(X) usages with polymorphism

**Code inertia** - when we do a change in our code, and some other part of a system is crushing. Example: unit testing sequence of actions instead of input/output values

**Coding by exceptional** - overuse of if-else statements. You need to analyze the subject area and break down the business rules so that they can be easily changed if necessary

**Mysterious code** - using abbreviations instead of normal names. Only acceptable widely used abbreviations

**Hardcode** - if some data in the code may change depanding on the configuration - use configuration files, environment variables, ...

**Softcode** - everything in the system becomes configurable. Configuration takes too much time, it's difficult to fix or change

**Lava flow** - saving unwanted, unnecessary, or low-quality code because it's deletion is too expensive or will have unpredictable consequences

**Magic number** - using numbers instead of constants

**Procedural code** - code consists of procedures

**Spaghetti code** - code with excessively tangled execution order

**Lasagna code** - using an unjustifiably large number of abstraction levels

**Ravioli code / dumplings** - objects are so interconnected that they do not allow refactoring

**Soap bubble** - junk object, that pretends to be needed, but is ultimately unused by anyone

**Mutex hell** - using multithreading where it is not required

**Template cancer (Generics)** - using generics where they are not needed