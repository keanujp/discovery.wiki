> Also found good summary - https://github.com/afonsograca/Functional-Programming-Principles-in-Scala

## Week 1

- CBV vs CBN (call by value, call by name)
- Scala CBV is default but CBN is supported by => notation
  - `def constOne(x: Int, y: => Int) = 1`

## Week 4

#### Functions as Objects

The function type A => B is abbreviation for the class `scala.Function1[A, B]` which is roughly:

```scala
package scala
trait Function1[A, B] {
  def apply(x: A): B
}
```

Example:

Anonymous function `(x: Int) => x * x` is expanded to
```scala
{ class AnonFun extends Function1[Int, Int] {
    def apply(x: Int) = x * x
  }
  new AnonFun
}
```
or shorter, with anonymous class syntax:
```scala
  new Function1[Int, Int] {
    def apply(x: Int) = x * x
  }
```

#### Functions & methods

A method e.g.

```scala
def f(x: Int): Boolean = ...
```

is NOT itself a function value. But if f is used in a place where a Function type is expected, it is **converted** automatically to the function value.

`(x: Int) => f(x)`

> Note: it is called eta-expansion

or expanded:

```scala
new Function1[Int, Boolean] {
  def apply(x: Int) = f(x)
}
```

#### Variance

> Re-watch 4.3 & 4.4

Some types should be covariant whereas others should not. E.g. List is covariant and Array is not.

Roughly, if a type that accepts mutations of its elements should not be covariant. But immutable types can be covariant, if some conditions on methods are met.

#### Definition of variance

Say C[T] is a parameterized type. And A, B are types such that A <: B. (means that A inherits from B, B is a super type)

In general, there are three possible relationships between C[A] and C[B]:

* C[A] <: C\[B\] (read, C of A is a subtype of C of B) -- C is covariant
* C[A] >: C\[B\] (C or B is a subtype of C of A) -- C is contravariant
* neither C[A] nor C[B] is a subtype of the other -- C is nonvariant

In Scala you can declare the variance of a type by annotating the type parameter:

* `class C[+A] { ... }` -- C is covariant
* `class C[-A] { ... }` -- C is contravariant
* `class C[A] { ... }` -- C is nonvariant

#### Typing rules for functions

Generally the rule for subtyping between functions types:

if A2 <: A1 and B1 <: B2 then

`A1 => B1 <: A2 => B2` (read, a function A1 => B2 is a subtype of a function A2 => B2)

So functions are *contravariant* in their argument type(s) and *covariant* in their result type.

Revised definition of the Function1 trait:

```scala
package scala
trait Function1[-T, +U] {
  def apply(x: T): U
}
```

#### Variance checks in functions

* *covariant* type parameters can only appear in method results
* *contravariant* type parameters can only appear in method parameters
* *invariant* type parameters can appear anywhere

Scala compiler performs these checks.