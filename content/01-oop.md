# The four pillars

## Encapsulation
~ A medicine capsule: the powder stays inside.
* Bundle data with the methods that guard it.
* Keeps invariants true and lets the inside change freely.
@flow Caller | Method | Hidden data
> Someone wants to change the data. :: *Caller: set age -1
> The method checks the rule. :: Caller: ; *Method: rejected
> A good value is accepted. :: *Method: age 7 ok ; *Hidden data: age 7
```java run
public class Main {
    static class Kid {
        private int age;
        void setAge(int a) { if (a < 0) throw new IllegalArgumentException(); age = a; }
        int age() { return age; }
    }
    public static void main(String[] args) { Kid k = new Kid(); k.setAge(7); System.out.println(k.age()); }
}
```
Q: Encapsulation or data hiding?
A: Data hiding is restricting access; encapsulation is bundling data and behaviour, usually using hiding.
! Protect the inside.

## Abstraction
~ You drive with a wheel and pedals, not with engine parts.
* Show what something does, hide how.
* Done with interfaces and abstract classes.
@boxes You see | Hidden inside
> You see a start button. :: *You see: start()
> Behind it much happens. :: *Hidden inside: fuel, spark, pistons
> You never need to know the inside to drive. :: *You see: start()
```java run
public class Main {
    interface Car { String start(); }
    public static void main(String[] args) { Car c = () -> "vroom"; System.out.println(c.start()); }
}
```
Q: Abstraction versus encapsulation?
A: Abstraction is about the design seen from outside; encapsulation is about protecting the implementation.
! What, not how.

## Inheritance
~ Children get family features and add their own.
* An "is a" relationship that reuses and specialises.
* Types: single, multilevel, hierarchical; multiple only through interfaces in Java.
@boxes Vehicle | Car | Bike
> Vehicle can move. :: *Vehicle: move
> Car inherits move and adds a boot. :: *Car: move, boot
> Bike inherits move and adds a stand. :: *Bike: move, stand
```java run
public class Main {
    static class Vehicle { String move() { return "moving"; } }
    static class Car extends Vehicle {}
    public static void main(String[] args) { System.out.println(new Car().move()); }
}
```
Q: What is the fragile base class problem?
A: A change in the parent silently breaks children that depended on its details.
! Inherit only for true "is a".

## Polymorphism
~ One button labelled "sound"; each animal makes its own.
* Compile time: overloading. Run time: overriding.
* Lets code work with new types without changes.
@boxes Call | Dog | Cat
> The same call is made. :: *Call: sound()
> A dog barks. :: *Dog: woof
> A cat meows. :: *Cat: meow
```java run
public class Main {
    interface Animal { String sound(); }
    public static void main(String[] args) {
        Animal[] zoo = { () -> "woof", () -> "meow" };
        for (Animal a : zoo) System.out.println(a.sound());
    }
}
```
Q: What is dynamic dispatch?
A: Choosing the overridden method at run time from the object's real class.
! One name, many behaviours.

# Relationships and SOLID

## Association, aggregation and composition
~ Friends, a team and a house with rooms.
* Association: objects know each other.
* Aggregation: has, but parts live on their own.
* Composition: owns, parts die with the whole.
@boxes Team | Players | House | Rooms
> A team has players. :: *Team: team ; *Players: Asha
> Close the team and Asha still exists. :: Team: ; *Players: Asha
> A house has rooms. :: *House: house ; *Rooms: kitchen
> Knock the house down and the rooms go too. :: House: ; *Rooms:
```java
class Team  { List<Player> players; }              // given from outside
class House { private final Room kitchen = new Room(); } // made and owned
```
Q: How do you tell them apart in code?
A: Look at who creates the part and whether it can outlive the whole.
! Borrowed or owned?

## Single responsibility
~ One helper, one job.
* A class should have one reason to change.
@boxes Big Invoice | Calculator | Printer | Saver
> One class does everything. :: *Big Invoice: add, print, save
> Split the jobs. :: Big Invoice: ; *Calculator: add ; *Printer: print ; *Saver: save
> A change to printing now touches only the printer. :: *Printer: new layout
```java
class InvoiceTotal {}
class InvoicePrinter {}
class InvoiceRepository {}
```
Q: Does it mean one method per class?
A: No. It means one reason to change.
! One job each.

## Open closed
~ Add a new toy to the shelf without breaking the shelf.
* Open for extension, closed for modification.
@boxes Checkout | Payment types
> Checkout knows only the Payment promise. :: *Checkout: pay ; *Payment types: card
> Add UPI as a new class. :: *Payment types: card, UPI
> Checkout did not change. :: *Checkout: pay
```java run
public class Main {
    interface Payment { String pay(); }
    public static void main(String[] args) {
        Payment upi = () -> "paid by UPI";   // new behaviour, old code untouched
        System.out.println(upi.pay());
    }
}
```
Q: Which patterns help?
A: Strategy, decorator and factory.
! Add, do not edit.

## Liskov substitution
~ If it looks like a bird but cannot fly, do not promise flying for all birds.
* A subtype must work wherever the parent is expected.
@boxes Code expects Bird | Sparrow | Penguin
> The code asks every bird to fly. :: *Code expects Bird: fly()
> Sparrow flies. :: *Sparrow: flying
> Penguin fails, so the design is wrong. :: *Penguin: exception
> Move fly into a FlyingBird type. :: Code expects Bird: eat() ; Sparrow: FlyingBird ; *Penguin: Bird
```java
interface Bird { void eat(); }
interface FlyingBird extends Bird { void fly(); }
```
Q: Classic violation?
A: Square extending a mutable Rectangle.
! A child must keep the parent's promises.

## Interface segregation
~ Do not make a fish sign a promise to walk.
* Many small interfaces beat one large one.
@boxes Fat Worker | Workable | Eatable | Robot
> One interface demands work and eat. :: *Fat Worker: work, eat
> Split it. :: Fat Worker: ; *Workable: work ; *Eatable: eat
> The robot signs only Workable. :: *Robot: work
```java
interface Workable { void work(); }
interface Eatable  { void eat(); }
```
Q: Sign that an interface is too fat?
A: Implementations throwing UnsupportedOperationException.
! Small promises.

## Dependency inversion
~ Plug into a socket, not into bare wires.
* High level and low level code both depend on abstractions.
@flow Service | Repository interface | MySQL
> The service talks to an interface. :: *Service: save ; *Repository interface: save()
> MySQL plugs into it. :: *MySQL: implements
> A fake plugs in for tests; the service is unchanged. :: *MySQL: FakeRepo
```java
class OrderService { OrderService(OrderRepository repo) {} }
```
Q: Is it the same as dependency injection?
A: No. DI is a technique that helps achieve it.
! Depend on sockets.
