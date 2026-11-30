# Simplify if-return-and-return

File `%{file}`, line %{line}: use a simplified return statement over an `if-return-and-return`.

```gdscript
# Avoid this pattern.
if some_condition:
	return true
return false

# Prefer this simplified version.
return some_condition

# Or, if the values are flipped, add a `not`.
return not some_condition
```
