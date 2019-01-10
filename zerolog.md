The `zerolog` template provides templates for the zerolog logging package, [https://github.com/rs/zerolog](https://github.com/rs/zerolog).

* `.logInfo` - prints an Info level message given by the string, `$expr$`
```java
    STRING     →  log.Info().Msg($expr$)
```

* `.logDebug` - prints a Debug level message given by the string, `$expr$`
```java
    STRING     →  log.Debug().Msg($expr$)
```

* `.logWarn` - prints a Warn level message given by the string, `$expr$`
```java
    STRING     →  log.Warn().Msg($expr$)
```

* `.logError` - prints an Error level message containing the error, `$expr$`. A message is provided at `$end$`
```java
    ERROR      →  log.Error().Err($expr$).Msg("$end$")
```

* `.logFatal` - prints a Fatal level message given by the string, `$expr$`
```java
    STRING     →  log.Fatal().Msg($expr$)
```

* `.logPanic` - prints a Panic level message given by the string, `$expr$`
```java
    STRING     →  log.Panic().Msg($expr$)
```

* `.logDebugInt` - prints the value of an integer, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$` 
```java
    INT        →  log.Debug().Int("$VAR0$", $expr$).Msg("$VAR1$")
```

* `.logDebugStr` - prints the value of a string, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$` 
```java
    STRING     →  log.Debug().Str("$VAR0$", $expr$).Msg("$VAR1$")
```

* `.logDebugFloat` - prints the value of a float64, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$` 
```java
    FLOAT      →  log.Debug().Float64("$VAR0$", $expr$).Msg("$VAR1$")
```

* `.logDebugBs` - prints the contents of a byte slice, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$` 
```java
    BYTESLICE  →  log.Debug().Bytes("$VAR0$", $expr$).Msg("$VAR1$")
```