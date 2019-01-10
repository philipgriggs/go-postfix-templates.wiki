The `testing` postfix templates provides templates for the `assert` testing package, [https://github.com/stretchr/testify#assert-package](https://github.com/stretchr/testify#assert-package). By default, it is assumed that the test variable `t` is being used in the file.

* `.assertNoerr` - asserts that the error, `$expr$`, is `nil` and provides a failure message at `$end$`
``` java
    ERROR    →  assert.NoError(t, $expr$, "$end$")
```

* `.assertEqual` - asserts that the variable, `$expr$`, is equal to the expected value provided, `$VAR0$` and provide a failure message at `$end$`
``` java
    ANY      →  assert.Equal(t, $VAR0$, $expr$, "$end$")
```

* `.assertNil` - asserts that the error, pointer or slice, `$expr$`, is `nil` and provides a failure message at `$end$`
``` java
    NIL      →  assert.Nil(t, $expr$, "$end$")
```

* `.assertNotNil` - asserts that the error, pointer or slice, `$expr$`, is not `nil` and provides a failure message at `$end$`
``` java
    NIL      →  assert.NotNil(t, $expr$, "$end$")
```

* `.assertTrue` - asserts that the bool, `$expr$`, is `true` and provides a failure message at `$end$`
``` java
    BOOLEAN  →  assert.True(t, $expr$, "$end$")
```

* `.assertFalse` - asserts that the bool, `$expr$`, is `false` and provides a failure message at `$end$`
``` java
    BOOLEAN  →  assert.False(t, $expr$, "$end$")
```

* `.assertLen` - asserts that the slice, `$expr$`, has the length `$VAR0$` and provides a failure message at `$end$`
``` java
    NIL      →  assert.Len(t, $expr$, $VAR0$, "$end$")
```