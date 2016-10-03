### Same difference!

I had this 
```scala
  def nth[T](n: Int, list: List[T]): T = {
    def loop(i: Int, list: List[T]): T = {
      if (list.isEmpty) throw new IndexOutOfBoundsException
      else if (i == n) list.head
      else loop(i + 1, list.tail)
    }
    loop(0, list)
  } 
```
But he has this:
```scala
  def nth[T](n: Int, list: List[T]): T = {
    if (list.isEmpty) throw new IndexOutOfBoundsException
    else if (n == 0) list.head
    else nth(n - 1, list.tail)
  }
```
which is the same but simpler...

> don't have to always increment!!!

### Nothing type

No value of type Nothing. Useful to signal abnormal termination.

```scala
def error(message: String): Nothing = 
  throw new RuntimeException(message)
```

then,

```scala
def divide(x: Int, y: Int): Int =
  if (y != 0) x / y
  else error("can't divide by zero")
```

### Immutable set

Number of elements determines its underlying implementations use

- 0 elements -> `scala.collection.immutable.EmptySet`
- 1 element -> `scala.collection.immutable.Set1`
- 2 elems -> `scala.collection.immutable.Set2`
- 3 elems -> `scala.collection.immutable.Set3`
- 4 elems -> `scala.collection.immutable.Set4`
- 5 or more -> `scala.collection.immutable.HashSet`

### Infix vs Prefix

Prefix use `Unary_- :`

### imports

```scala
import week3.Rational
import week3.{Rational, Hello}
import week3._
```

Singleton object `scala.Predef`

### Diff between 'val' and 'def'

The `Cons` values `head` and `tail` defines the defs in the trait, `def head: T` and `def tail: ...`.

```scala
trait List[T] {
  def isEmpty: Boolean
  def head: T
  def tail: List[T]
}

class Cons[T](val head: T, val tail: List[T]) extends List[T] {
  def isEmpty = false
}
```

`val`s can override methods and implements abstract methods. Difference is only in when and how they are initialized. `val` is evaluated when the object is first initialized and `def` is evaluated each time it is referenced.

### Type parameters

Not only for class but functions can have type parameters.

`def singleton[T](elem: T) = new Cons[T](elem, new Nil[T])`

then

```scala
singleton[Int](1)
singleton[Boolean](true)
```