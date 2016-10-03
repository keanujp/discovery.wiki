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