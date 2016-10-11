#### ordering class

`scala.math.Ordering[T]`

Given `ord: Ordering[T]` use it as `ord.lt(x, y)` etc. `Ordering.Int`

### Higher-order list functions

#### Exercise with foldRight

Write map and length using foldRight.

```scala
def mapFun[T, U](xs: List[T], f: T => U): List[U] =
		(xs foldRight List[U]())((x, y) => f(x) :: y) // or (xs foldRight List[U]())(f(_) :: _)
```

```
	def lengthFun[T](xs: List[T]): Int =
		(xs foldRight 0)((_, x) => x + 1)
```

#### Filter

Various operations:

Organized into:

* filter
* filterNot
* partition (returns tuple)

Then to:

* takeWhile
* dropWhile
* span (returns tuple)

#### Reduction of lists

ReduceLeft inserts a given binary operator between adjacent elements of a list.

`List(x1, ..., xn) reduceLeft op = (...(x1 op x2) op ...) op xn`

Using `reduceLeft`, can write:

```scala
def sum(xs: List[Int]) = (0 :: xs) reduceLeft ((x, y) => x + y)
def product(xs: List[Int]) = (1 :: xs) reduceLeft ((x, y) => x * y)
```

Instead of `((x, y) => x * y)` shorten it by `(_ * _)`.

```scala
def sum(xs: List[Int]) = (0 :: xs) reduceLeft (_ + _)
def product(xs: List[Int]) = (1 :: xs) reduceLeft (_ * _)
```

Reduceleft can only work on non-empty list. But `FoldLeft` can work on an empty list.
However it takes an *accumulator* as an additional parameter, which is returned when foldLeft is called on an empty list.

`(List(x1, ..., xn) foldLeft z)(op) = (...(z op x1) op ...) op xn`

So above can be defined with foldLeft:

```scala
def sum(xs: List[Int]) = (xs foldLeft 0) (_ + _)
def product(xs: List[Int]) = (xs foldLeft 1) (_ * _)
```

Reduce right & fold right, leans to the right.

### List

Construction with cons. E.g. x :: xs
`val nums: List[Int] = 1 :: (2 :: (3 :: Nil))`

> Note: convention, Operations ending in ":" associate to the right (**Right Associativity**)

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
  case List() => List(x)
  case y :: ys => 
    if (x <= y) x :: xs
    else y :: insert(x, ys)
}
```

#### List methods

Sublists and element access:

```
xs.length
xs.last    - opp head
xs.init    - opp tail
xs take n
xs drop n
xs(n) - xs apply n, the element of xs at index n.
```

Creating new list:

```
xs ++ ys - concat two lists (also xs ::: ys)
xs.reverse
xs updated (n, x) - replace element at index n with x (immutable)
```

Finding elements:

```
xs indexOf x - index of the first element in xs equal to x, or -1 if x does not appear in xs
xs contains x - same as xs indexOf x >= 0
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