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