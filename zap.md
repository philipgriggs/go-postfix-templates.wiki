The `zap` postfix templates provide templates for the zap logging package, [https://github.com/uber-go/zap](https://github.com/uber-go/zap).

* `.zapInfo` - prints an Info level message given by the string, `$expr$`
``` java
    STRING     →  zap.L().Info($expr$)
```

* `.zapDebug` - prints a Debug level message given by the string, `$expr$`
``` java
    STRING     →  zap.L().Debug($expr$)
```

* `.zapWarn` - prints a Warn level message given by the string, `$expr$`
``` java
    STRING     →  zap.L().Warn($expr$)
```

* `.zapError` - prints an Error level message containing the error, `$expr$`. A message is provided at `$end$`
``` java
    ERROR      →  zap.L().Error("$end$", zap.Error($expr$))
```

* `.zapFatal` - prints a Fatal level message given by the string, `$expr$`
``` java
    STRING     →  zap.L().Fatal($expr$)
```

* `.zapPanic` - prints a Panic level message given by the string, `$expr$`
``` java
    STRING     →  zap.L().Panic($expr$)
```

* `.zapDebugInt` - prints the value of an integer, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$`
``` java
    INT        →  zap.L().Debug("$VAR0$", zap.Int("$VAR1$", $expr$))
```

* `.zapDebugStr` - prints the value of a string, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$`
``` java
    STRING     →  zap.L().Debug("$VAR0$", zap.String("$VAR1$", $expr$))
```

* `.zapDebugFloat` - prints the value of a float64, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$`
``` java
    FLOAT      →  zap.L().Debug("$VAR0$", zap.Float64("$VAR1$", $expr$))
```

* `.zapDebugBs` - prints the contents of a byte slice, `$expr$`, as Debug level message. The user is prompted for a label, `$VAR0$`, and a message, `$VAR1$`
``` java
    BYTESLICE  →  zap.L().Debug("$VAR0$", zap.ByteString("$VAR1$", $expr$))
```