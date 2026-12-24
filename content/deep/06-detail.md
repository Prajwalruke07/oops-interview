## Class object and constructor
### Memory
The object lives on the heap; the variable holds a reference to it. Assigning the variable to another does not copy the object. When nothing reachable refers to it, the garbage collector may reclaim it.
### Static versus instance
A static member belongs to the class and is shared by every object; an instance member belongs to one object. A static method cannot use `this`.

## Overloading and overriding
### A puzzle interviewers like
If you pass a `Dog` held in an `Animal` variable to overloaded methods `feed(Animal)` and `feed(Dog)`, `feed(Animal)` runs, because overload resolution uses the declared type. Calling `animal.speak()` still runs the Dog's version, because overriding uses the real object.
### Return types
A covariant return lets a child return a more specific type than the parent declared.

## Abstract class and interface
### Choosing in practice
Start with an interface, because it leaves implementers free to extend something else. Add an abstract skeleton class when several implementations share real code, as the JDK does with `List` and `AbstractList`.
### Instantiation
Neither can be created directly, but both can be used through an anonymous class, and a one-method interface through a lambda.

## equals hashCode and immutability
### The contract
equals is reflexive, symmetric, transitive, consistent and false for null. Equal objects must return equal hash codes; unequal ones may collide. If you override one method, override both.
### The trap
Changing a field used in `hashCode` after putting an object in a `HashSet` leaves it in the wrong bucket, so it can no longer be found.

## Coupling cohesion and DRY
### Measuring it
Ask how many files change for one new requirement, and whether a class can be tested without building half the application. Depending on small interfaces and passing collaborators in are the usual cures.
### YAGNI
Build what is needed now. Simple code is easier to extend later than a guessed framework.
