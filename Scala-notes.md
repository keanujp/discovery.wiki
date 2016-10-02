## Nothing type

```scala
def error(message: String): Nothing = 
  throw new RuntimeException(message)
```

Another

```scala
def divide(x: Int, y: Int): Int =
  if (y != 0) x / y
  else error("can't divide by zero")
```