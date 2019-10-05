The `misc` templates are miscellaneous templates that do not belong to the other templates.

* `.wrap` - wraps the error given at `$expr$` with a message provided, `$end$`, using the `pkg.errors` package
```java
	ERROR      →  errors.wrap($expr$, "$end$")
```

* `.wrapf` - uses the native go 1.13 error type to wrap the error given at `$expr$` with a message provided, `$VAR0$`
```java
	ERROR      →  fmt.Errorf("$VAR0$: %w", $expr$)
```

* `.marshal` - marshals the variable, `$expr$`, into a json and returns the byte slice representation, `$VAR0$`, and any error, `$VAR1$`
```java
	ANY        →  $VAR0$, $VAR1$ := json.Marshal($expr$)
```

* `.unmarshal` - unmarshals the byte slice, `$expr$`, into the variable, `$VAR0$` and returns any error, `$VAR1$`
```java
	BYTESLICE  →  $VAR1$ := json.Unmarshal($expr$, $VAR0$)
```

* `.now` - generates a unix timestamp and assigns it to the int64, `$expr$`
```java
	INT64      →  $expr$ = time.Now().Unix()
```

* `.split` - splits the string, `$expr$`, at the substring `"$VAR0"`, returning a slice of matches
```java
	STRING     →  strings.Split($expr$, "$VAR0$")
```