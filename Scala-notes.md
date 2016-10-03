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