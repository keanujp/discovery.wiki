### List

Construction with cons. E.g. x :: xs
`val nums: List[Int] = 1 :: (2 :: (3 :: Nil))`

> Note: convention, Operations ending in ":" associate to the right

Above is equivalent to `val nums = 1 :: 2 :: 3 :: Nil`.
Operators ending in ":" are also different in the way they are seen as method calls of the right-hand operand.
Therefore above is also equivalent to `Nil.::(3).::(2).::(1)`

#### Operations on list

* head, tail, isEmpty

#### List patterns

* Nil
* p :: ps
* List(p1, ..., pn) (a shorthand version)

Example:
* `1 :: 2 :: xs` lists of that start with 1 and then 2
* `x :: Nil` lists of length 1
* `List(x)` same as x :: Nil
* `List()` empty list, same as Nil
* `List(2 :: xs)` a list that contains as only element another list that starts with 2

Insertion sort:

```scala
def isort(xs: List[Int]): List[Int] = xs match {
  case List() => List()
  case y :: ys => insert(y, isort(ys))
}

def insert(x: Int, xs: List[Int]): List[Int] = xs match {
  case List() => x :: Nil
  case y :: ys => 
    if (x <= y) x :: xs
    else y :: insert(x, ys)
}
```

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