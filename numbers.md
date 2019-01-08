## numbers

The `numbers` postfix templates provides conversions for primitive types.

* `.toInt` - converts the string expression, `$expr$`, to an integer, `$VAR0$`. Any error is assigned to `$VAR1$`.
``` java
    STRING     →  $VAR0$, $VAR1$ := strconv.Atoi($expr$)
```

* `.toString` - converts either an integer, float64 or byte slice to its string representation. 
``` java
    INT        →  strconv.Itoa($expr$)
    FLOAT      →  strconv.FormatFloat($expr$, 'f', 6, 64)
    BYTESLICE  →  string($expr$)
```

* `.toUInt` - converts a 64 bit integer to an unsigned 64 bit integer
``` java
    INT64      →  uint64($expr$)
```

* `.toByte` - converts a string to a byte slice
``` java
    STRING     →  []byte($expr$)
```

* `.toFloat` - converts an integer to a float64
``` java
    INT        →  float64($expr$)
```

* `.equal` - a function that returns `true` if the byte slice, `$expr$` is identical to the byte slice provided at `$end$` 
``` java
    BYTESLICE  →  bytes.Equal($expr$, $end$)
```

* `.deepEqual` - returns `true` if a struct or slice, `$expr$`, is equal to the variable provided at `$end$`, checking recursively
``` java
    ANY        →  reflect.DeepEqual($expr$, $end$)
```

* `.putuint64L` - converts a `uint64` provided at `$end$` to its byte slice representation, in LittleEndian order, storing the result in the provided byte slice, `$expr$`
``` java
    BYTESLICE  →  binary.LittleEndian.PutUint64($expr$, $end$)
```

* `.putuint64B` - converts a `uint64` provided at `$end$` to its byte slice representation, in BigEndian order, storing the result in the provided byte slice, `$expr$`
``` java
    BYTESLICE  →  binary.BigEndian.PutUint64($expr$, $end$)
```