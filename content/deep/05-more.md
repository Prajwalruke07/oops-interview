## Class object and constructor
### Constructor facts
No return type; a default one exists only if you write none; `this(...)` calls another constructor; `super(...)` calls the parent.
### Order
Static setup once, then instance field initialisers, then the constructor body, parent before child.

## Overloading and overriding
### Override rules
Same signature, a return type that is the same or narrower, no weaker access, no broader checked exceptions. Use `@Override` so mistakes fail to compile.

## Abstract class and interface
### Interfaces
Fields are constants; methods may be abstract, default, static or private. If two defaults clash, the class must override and may call `A.super.method()`.
### Sealed types
`sealed` limits who may implement, which lets switch check all cases.

## equals hashCode and immutability
### Making a class immutable
Final class, private final fields, no setters, defensive copies of mutable inputs and outputs. It is then thread safe by nature.

## Coupling cohesion and DRY
### Signals
Law of Demeter: avoid long chains such as `a.getB().getC().doIt()`. Feature envy, god classes and shotgun surgery are smells that show cohesion problems.

