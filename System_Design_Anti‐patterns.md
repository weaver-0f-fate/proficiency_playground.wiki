# Anti-patterns

The most frequently introduced bad solutions to problems are studied to avoid them in the future. Antipatterns are commonly encountered bad solutions.

# OOP Anti-patterns

**Base bean** - inheriting functionality from utility class rather than delegating to it.

**Simple (Anaemic) domain model** - use of domain model without business knowledge (separation of state & behavior into domain & service layers).

Note: Although considered an anti-pattern in the context of Object-Oriented Programming (as it separates the behavior and state of objects), it is nevertheless used in most real-world applications because such code is much easier to maintain.

**Call Super** - requiring subclasses to call a superclass’s overridden method.

**Circle ellipse problem** - sub typing variable-types on the bases of value-subtypes (square-rectangle problem). Violates LSP, since subclasses cannot be used in the context of super-class.

**Circular dependency** - introducing unnecessary direct or indirect mutual dependencies between objects.

**Constant interface** - using interface to define constants.

**God-object** - concentrating too many functionalities in a single part of design.

**Object cesspool** - reusing objects whose state does not confirm to the contract of reuse.

**Object orgy** - failing to properly encapsulate objects permitting unrestricted access to their internals.

**Poltergeists** - objects whose sole purpose is to pass information to another object.

**Sequential coupling** - a class that requires its method to be called in a particular order.

**Yo-yo problem** - a structure that is hard to understand due to excessive fragmentation. Fragmentation should be conducted according to levels of abstraction, ensuring that the programmer reading the code has a clear understanding of the level of abstraction they are working at.

**Dependency hell** - problem with versions of required product.

**DLL hell** - inadequate management of dynamic linked libraries.

**Privatization** - refers to restricting client access to necessary methods (making them private). The interface belongs to those who will use it, not those who will implement it. Before designing the interface, analyze the requests of those who will use your system.

# General programming anti-patterns

**Accidental complexity** - introducing unnecessary complexity into the solution

**Action at distance** - unexpected interaction between widely separated parts of system (calling a database from the UI layer). Violates information expert.

**Accumulate and Fire** - classes are created and set, but are practically unused.

**Blind faith** - lack of checking of correctness of a bug fix or result of a subroutine. The programmer's blind faith that they are doing everything correctly. The developer doesn't check their code for operability or checks incompletely. 

**Boat anchor** - retaining a part of a system that is no longer has any use. There isn't a single reason to keep unnecessary code. Often, programmers just comment out code instead of deleting it. Later, commented-out code cannot be used because the context has changed. In worst case you can always recover old code from GIT.

**Busy spin** - consuming CPU while waiting for something to happen, usually by repeated checking rather than message passing.

**Caching failure** - Forgetting to reset an error flag when an error has been corrected.

**Cargo cult programming** - Using patterns and methods without understanding why. Patterns are beneficial only where they are truly advantageous. Before use, it's crucial to ensure that the context is appropriate and that the pattern solves the problem in the best possible way.

**The Diaper Pattern Stinks** - when we ignore errors (empty catch block). w/o logging, it's impossible to understand how the code really works, what is being executed and what is not. Log the error at every stage

**Type checking instead of polymorphism** - replace typeof(X) usages with polymorphism (when we check variable type to decide what action to take).

**Code inertia** - when we do a change in our code, and some other part of a system is crushing. Example: unit testing sequence of actions instead of input/output values

**Coding by exception** - adding a new code to handle each special case as it is recognised. Overuse of if-else statements. You need to analyze the subject area and break down the business rules so that they can be easily changed if necessary

**Error hiding** - Catching an error message before it can be shown to the user, either showing nothing or showing a meaningless message.

**Mysterious code** - using abbreviations instead of normal names. Only acceptable widely used abbreviations

**Hardcode** - embedding assumption about environment of a system in its implementation. If some data in the code may change depanding on the configuration - use configuration files, environment variables, ...

**Softcode** - everything in the system becomes configurable. Configuration takes too much time, it's difficult to fix or change. Storing business logic in configuration files rather than source code.

**Lava flow** - retaining undesirable code because removing it is too expensive or has unpredictable consequences.

**Loop switch sequence** - Encoding a set of sequential steps using a switch within a loop.

**Magic number/strings** - using numbers instead of self-explaining constants.

**Spaghetti code** - programs whose structure is barely comprehensible. Code with excessively tangled execution order.

**Lasagna code** - using an unjustifiably large number of abstraction levels

**Ravioli code / dumplings** - objects are so interconnected that they do not allow refactoring

**Soap bubble** - junk object, that pretends to be needed, but is ultimately unused by anyone

**Mutex hell** - using multithreading where it is not required

**Template cancer (Generics)** - using generics where they are not needed

# Methodological anti-patterns

**Copy-paste programming** - copying (modifying) and pasting existing code rather than implementing generic solution. Error fixed in one part remains in another copied part. Inflates the system exponentially.

**Defactoring** - replacing functionality with documentation: "we couldn't make X, so we'll write instructions on how to do X manually".

**Golden hammer** - assuming that a favourite solution is universally applicable. "if you have a hammer in your hand, everything you see looks like a nail".

**Improbability factor** - assuming that it is improbably that a known error will occur.

**NHI syndrome** - the tendency towards reinventing the wheel, assuming it does not exist here before.

**Premature optimisation** - coding early on for a perceived efficiency, sacrificing good design, maintainability, and sometimes even real world efficiency. If the business is satisfied with the runtime, optimization is not needed. If optimization is needed, then profiling should be done and bottleneck areas optimized.

**Programming by permutation** - trying to approach a solution by successively modifying the code to see if it works.

**Reinventing the wheel** - failing to adopt an existing, adequate solution.

**Reinventing the square wheel** - failing to adopt an existing solution and instead adopting a custom solution which performs much worse than an existing one.

**Silver bullet** - assuming that a favourite technical solution can solve a larger process or problem.

**Tester driven development** - projects in which new requirements are specified in bug reports.

# Organisational anti-patterns

**Analysis paralysis** - Devoting disproportionate effort to the analysis phase of the project.

**Cash cow** - A profitable legacy product that often leads to complacency about new product.

**Design by committee** - The result of having many contributors to a design - but no unifying vision.

**Moral hazard** - Insulating a decision-maker from the consequences of his or her decision.

**Stovepipe or Silos** - A structure that supports mostly up-down flow of data but inhibits cross organisational communication.

**Vendor lock-in** - Making a system extensively dependent on an external supplied component.

**Management by numbers** - If you try to manage team based on indicators, the indicators stop reflecting the real state of affairs (Goodhart's law).

**Scope creep** - expansion of project requirements, features, or deliverables beyond the original scope defined at the beginning of the project.

**Single head of knowledge** - the entire project depends on one person. Bus factor - the number of people who would need to be hit by a bus for the project to fail.

**Knight in shining armor** - a person who tries to fix everything without informing anyone about what they are doing and why. Often ends up breaking the system.

**Mushroom management** - management style characterized by keeping employees in the dark and feeding them "manure" (information or directives) in the form of orders without providing context or explanation.

**Perfectionism** - Attempting to improve code when it's not necessary. Code improvement occurs in three cases: 
1. When there is a need to fix a bug.
1. When new functionality cannot be added without refactoring.
1. To understand the code better.

# Design anti-patterns

**Abstraction inversion** - Not exposing implemented functionality required by user, so that they reimplement it using higher level functions.

**Ambiguous viewpoint** - Presenting a model (OOAD) without specifying its viewpoint. A model should be comparable with some other well-known concept (metaphor) from real world.

**Big ball of mud** - A system with no recognisable structure.

**Database as IPC** - Using DB as message queue for inter-process communication where a more lightweight mechanism would be suitable.

**Gold plating** - Continuing to work on a project well past the point at which extra effort is not adding value.

**Inner - platform effect** - A software so customisable as to become poor replica of software development platform.

**Input kludge** - not validating user inputs.

**Interface bloat** - making an interface so powerful that it is extremely difficult to implement.

**Magic push button** - Coding implementation logic directly within interface code, without using abstraction.

**Race hazard** - Failing to see consequences of different orders of events.

**Stovepipe system** - A barely maintainable assemblage of ill-related components.

**Gas factory** - Unnecessary design complexity

**Recoupling** - injection of unnecessary dependencies. What does a dependency provide to the project, and what are the risks of adding this dependency?

**Raise-condition** - the state of the system depends on which thread executes first. It is impossible to predict the behavior and state of the system.

**Save or die** - The application doesn't periodically save its state during execution.

