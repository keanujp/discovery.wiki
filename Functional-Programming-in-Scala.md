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
