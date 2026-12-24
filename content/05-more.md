# More OOP in Java

## Class object and constructor
~ A cookie cutter and the cookies it makes.
* A class is the blueprint; an object is one built from it.
* A constructor sets up a new object.
* Each object has its own fields.
@boxes Class | Cookie one | Cookie two
> The blueprint. :: *Class: Kid
> Build one. :: *Cookie one: Asha 7
> Build another. :: *Cookie two: Ravi 8
```java
class Kid {
    private final String name;
    Kid(String name) { this.name = name; }
}
```
Q: Can a constructor be private?
A: Yes, for singletons, factories and utility classes.
! One blueprint, many objects.

## Overloading and overriding
~ Same name, different ingredients; or the child doing it their own way.
* Overloading changes parameters in the same class.
* Overriding replaces a parent method with the same signature.
* Overload is chosen at compile time, override at run time.
@boxes Call | Compiler | Object
> Two methods named add. :: *Call: add(1, 2)
> The compiler picks by types. :: *Compiler: add ints
> A child overrides speak. :: *Object: Dog speaks
```java
class Animal { String speak() { return "..."; } }
class Dog extends Animal { @Override String speak() { return "Woof"; } }
```
Q: Can you override a static method?
A: No, a static method with the same signature hides it.
! Overload looks at arguments, override at the object.

## Abstract class and interface
~ A half built toy, or a promise list.
* An abstract class can hold state and partial code.
* An interface describes a capability.
* A class extends one class but implements many interfaces.
@boxes Interface | Abstract class | Concrete
> A promise. :: *Interface: Flyable
> Shared state and code. :: *Abstract class: Bird has age
> The real thing. :: *Concrete: Sparrow
```java
interface Flyable { void fly(); default void land() {} }
abstract class Bird { protected int age; abstract String song(); }
class Sparrow extends Bird implements Flyable { ... }
```
Q: Interfaces can have code now, so why abstract classes?
A: Only classes hold instance state and constructors.
! Interface for can-do, abstract class for is-a with state.

## equals hashCode and immutability
~ Two tickets are the same if the numbers match, and the number cannot be rubbed out.
* equals and hashCode must agree.
* Immutable objects never change after construction.
* Records give both for free.
@boxes Set | Ticket A | Ticket B
> Two equal tickets. :: *Ticket A: 42 ; *Ticket B: 42
> Same hash, same bucket. :: *Set: bucket 2
> The set keeps one. :: *Set: 42
```java
record Ticket(int number) {}
final class Money {
    private final long paise;
    Money(long paise) { this.paise = paise; }
    Money plus(Money o) { return new Money(paise + o.paise); }
}
```
Q: Why is String immutable?
A: Safe sharing, stable hash codes and safe use as keys and class names.
! Equal objects, equal hashes.

## Coupling cohesion and DRY
~ Toys that snap together loosely are easy to swap.
* Cohesion: a class's parts belong together.
* Coupling: how much one class depends on another.
* DRY, KISS and YAGNI keep design simple.
@boxes Order | Interface | Email
> Order talks to an interface. :: *Order: notify
> The email class implements it. :: *Email: send
> Swap it without touching Order. :: *Email: SMS
Q: Is all duplication bad?
A: No. Code that only looks alike may change for different reasons.
! High cohesion, low coupling.

