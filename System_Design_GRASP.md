# Information Expert
![Information_Expert_Diagram drawio](https://github.com/weaver-0f-fate/proficiency_playground/assets/45522355/ba8b5bdf-3da5-4008-982f-da521caf9f0d)

**Problem:** The system should accumulate, calculate, and process the necessary information. Where should this happen?

**Solution:** Assign the right to manage and process this information to the object that contains the information.

**Example:** 
* Order includes a list of OrderItems, which includes reference to an item and item's quantity. 
* OrderItem should ask item for a price value, then calculate it's own sum.
* Order should ask OrderItem for it's sum and then calculate total sum of order.

**Notes:**
* Ensure that data is kept close to the objects that use it, and that the data is updated and managed in a consistent and controlled way

# Creator
![Creator drawio](https://github.com/weaver-0f-fate/proficiency_playground/assets/45522355/0978e925-5329-48e3-b3e0-c1548f00f80b)

**Problem:** Who should create objects in the system?

**Solution:** Each class should be created by the class that uses it. This way, the cohesion of the system doesn't increase.
An object should be created where it is needed, rather than being passed through a chain of calls via parameters.

**Notes:** The process of creating objects is one of the most painful issues in programming, often overlooked.

# Controller
![Controller drawio](https://github.com/weaver-0f-fate/proficiency_playground/assets/45522355/4e81d57b-63e6-4742-ac42-561e5bb48f33)

**Problem:** How to handle multi-threaded user input in web applications?

**Solution:** Localize the multi-threaded code within the controller so that the rest of the code can operate in single-threaded mode. 
Separate instance of the Controller class is created for each request.

# Low Coupling

**Problem:** The quality of code depends on the amount of coupling present. 

**Solution:** We strive to minimize the necessary connections within the system. If an object can be accessed through a chain of other objects, then we shouldn't create additional direct links.

**Notes:**
* Pushing low coupling to the extreme may result in a God Object.
* Reducing connections between objects simplifies testing.

# High Cohesion

**Problem:** Minimize dependencies between different parts of the system.

**Solution:** All objects in the system should be tightly cohesive and internally connected in meaning. All closely related logic should be grouped together within a single component. Objects containing diverse parts should be divided into smaller objects.

**Notes:**
* Very similar to SRP.
* If several properties of an object can have the same prefix/suffix, it is likely worth extracting them into a separate object.
* Maximize the functionality provided by a single class or object, making the system more understandable and maintainable

# Polymorphism

**Problem:** Conditional statements make the system less flexible to changes.

**Solution:** Use polymorphic behavior of objects to replace conditional statements.

**Notes:**
* Any conditional statement can be replaced with polymorphism, but often it is unnecessary.
* Polymorphism forces the use of inheritance; an alternative can be delegation.
* Certain modules can be disabled if needed.

# Pure Fabrication

**Problem:** What class should handle responsibilities which don't naturally belong to any existing domain entity?

**Solution:** Creating "artificial", non-existing real-world objects.

# Indirection
![image](https://github.com/weaver-0f-fate/proficiency_playground/assets/45522355/fdb3aa96-7a0d-4314-b5d1-b7aaa9c8cca5)


**Problem:** We cannot use classes A and C without class B.

**Solution:** Access to any class should go through an interface. At compile time, class A depends only on interface B (associating class A with interface B). At runtime, we can inject any implementation of interface B and use it in class A.

**Notes:**
- _An interface belongs to the classes that invoke it, not to those that implement it_.
- One of the most important GRASP patterns.
- The foundation of many modern frameworks/solutions.
- Alternative names: Inversion of Control, Dependency Injection.

# Protected Variations

**Problem:** We must ensure the ability to change the system in a way that keeps it stable and operational.

**Solution:** Adherence to the fundamental GRASP pattern - Protected Variations.

**Notes:**
* The primary goal of patterns is to enable rapid and consequence-free system changes.