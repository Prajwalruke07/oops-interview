## Encapsulation
### What it means
Keep data and the rules about that data together, and let others use the object only through methods that respect those rules. The rules that must always hold are the object's **invariants**.

### How to do it
Private fields; meaningful operations (`withdraw`) instead of bare setters; validation in one place; return copies or read-only views of collections.

### Benefits
A change to the internal representation stays local. Bugs are easier to find because only a few methods can change the state.

### Mistakes
Getters and setters for everything, or returning the internal list so callers can clear it.

### Interview answer
"Encapsulation protects invariants. An Account should make a negative balance impossible, not trust every caller to check."

## Abstraction
### What it means
Expose the essential idea and hide the detail. A `List` promises add and get; whether it uses an array or nodes is not your concern.

### Levels
Every layer is an abstraction over the one below: your method over library calls, the library over the operating system.

### Tools
Interfaces for capabilities, abstract classes for partial implementations, plain well-named methods.

### Good and bad
A good abstraction is small and stable. A **leaky** one forces you to know the insides, such as an ORM whose lazy loading surprises you. A premature one (an interface with a single implementation that will never have another) adds noise.

### Interview answer
"Abstraction is about what the caller needs to know; encapsulation is how I stop them depending on the rest."

## Inheritance
### What it means
A new class is built from an existing one, taking its behaviour and specialising it. Use it to say "a Savings account **is an** Account".

### Forms
Single, multilevel, hierarchical. Java allows multiple inheritance only of interfaces.

### Mechanics
The parent constructor runs first; `super` calls the parent's version; `final` prevents overriding or extending.

### Risks
The child depends on the parent's internals, so a parent change can break it. Deep trees are hard to follow. Reusing code is not by itself a reason to inherit.

### Interview answer
"I inherit only when the child can replace the parent anywhere; otherwise I compose."

## Polymorphism
### What it means
The same call does different things depending on the object. Callers write code against a general type.

### Kinds
- **Compile time:** overloading, chosen from declared argument types.
- **Run time:** overriding, chosen from the actual object (dynamic dispatch).
- **Parametric:** generics, one code for many types.

### Why it matters
It removes `if (type == ...)` chains. Adding a new shape means adding a class, not editing every method that handles shapes.

```java
double total(List<Shape> shapes) { return shapes.stream().mapToDouble(Shape::area).sum(); }
```

### Traps
Static, private and final methods, and fields, are not dispatched at run time.

## Association, aggregation and composition
### Three strengths of "knows about"
- **Association:** a Teacher and a Student reference each other; neither owns the other.
- **Aggregation:** a Department has Teachers, who continue to exist if it closes.
- **Composition:** an Order owns its OrderLines; delete the order and the lines go.

### Also
**Dependency:** one class merely uses another as a parameter or local variable, the weakest link.

### In a database
Composition often maps to cascade delete; aggregation to a nullable foreign key; many-to-many to a junction table.

### Why interviewers ask
It shows whether you can model lifetimes and ownership, which decides who creates objects, who may share them and who cleans them up.

## Single responsibility
### The principle
A class should have one reason to change, meaning it serves one actor or concern.

### Signs of breaking it
Names like `Manager` or `Utils`, very long files, tests needing many unrelated mocks, merge conflicts between teams working on different features.

### Applying it
Separate calculation, persistence, presentation and communication. An invoice calculates totals; a repository saves it; a printer formats it.

### Balance
Splitting too far scatters one idea across many tiny classes. Group what changes together.

### Interview example
"Our service sent emails inside order placement. I moved it to a listener on an order event, so email changes no longer touched order code."

## Open closed
### The principle
You should add behaviour by adding code, not by editing code that already works and is tested.

### How
Depend on an interface and supply new implementations: strategy, decorator, factory, plugins, or an event listener.

### Before and after
A `switch` on payment type grows with each method. A `Payment` interface with one class per method lets the checkout stay unchanged.

```java
interface Payment { void pay(long paise); }
class Checkout { void finish(Payment p, long total) { p.pay(total); } }
```

### Balance
Do not build extension points for changes you only imagine. Add the abstraction when the second variation appears.

## Liskov substitution
### The principle
Code that works with a base type must keep working with any subtype, without knowing which it has.

### What a subtype must not do
Demand more (stricter inputs), promise less (weaker results), throw new kinds of errors, or break invariants of the parent.

### Classic violations
Square extends Rectangle: setting width silently changes height, so code computing area gets surprises. A read-only list subclass that throws on `add`.

### Fix
Model capabilities separately, or use composition.

### Spotting it
`instanceof` checks in calling code, and methods overridden only to throw or do nothing.

## Interface segregation
### The principle
No client should be forced to depend on methods it does not use.

### Why
A fat interface means implementers write empty or throwing methods, and a change to one method forces everyone to recompile and retest.

### How
Split by the roles clients play: `Readable`, `Closeable`, `Flushable` are JDK examples. A class can implement several small interfaces.

### In APIs
The same idea applies to services: offer focused endpoints or views rather than one object with fifty fields.

### Balance
One method per interface everywhere is not the goal; group methods that are always used together.

## Dependency inversion
### The principle
High-level policy should not depend on low-level detail. Both depend on an abstraction, and the abstraction belongs to the high-level side.

### Picture
`OrderService` declares what it needs (`OrderRepository`). The MySQL class implements it. The arrow of source dependency now points from the database code towards the business code.

### Benefits
Swap technology, test with fakes, develop parts independently.

### Related terms
**Dependency injection** passes the implementation in. **Inversion of control** means a framework calls your code. Frameworks such as Spring do both.

### Architecture
Hexagonal and clean architecture are this principle applied to a whole application.
