The `collections` postfix template provides templates for slice operations. `ARRAY` may be a slice or an array.

* `.app` - appends the value provided at `$end$` to the given slice, `$expr$`, and assigns the resulting slice to `$expr$`
``` java
	ARRAY  →  $expr$ = append($expr$, $end$)
```

* `.reverse` - reverses the slice `$expr$` using a for loop
``` java
	ARRAY  →  for i, j := 0, len($expr$)-1; i < j; i, j = i+1, j-1 {\
				  $expr$[i], $expr$[j] = $expr$[j], $expr$[i]\
			  }
```

* `.concat` - concatenates the given expression, `$expr$`, with another slice, `$VAR0$`, and assigns to `$expr$`
``` java
	ARRAY  →  $expr$ = append($expr$, $VAR0$...)
```

* `.size` - returns the length of the slice, `$expr$`
``` java
	ARRAY  →  len($expr$)
```

* `.end` - gets the last element in a slice, `$expr$`
``` java
	ARRAY  →  $expr$[len($expr$)-1]
```

* `.deleteElem` - deletes a single element at index, `$VAR0$`, from the slice `$expr$`
``` java
.deleteElem : delete an element
	ARRAY  →  $expr$ = append($expr$[:$VAR0$], $expr$[$VAR0$+1:]...)
```