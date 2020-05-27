## `null` handling

### Prefer Optional Return Values

Avoid returning `null` values. Prefer returning `Optional`


**Good**
```
Optional<Value> method() {
```

**Avoid**
```
Value method() {
```

### As boolean parameters - Prefer Multiple Method Signatures  

Avoid passing `null` values as parameters to public APIs. Prefer method overloads so the parameter does not need to be specified at all

**Good**
```
void goodMethod() { }
void badMethod() { }
```

**Avoid**
```
void method(boolean isGood) { }
```

### Avoid optional parameters
- Avoid `Optional` parameters, prefer method overloads that omit parameters

**Good**
```
void goodMethod() { }
void goodMethod(int value) { }
```

**Avoid**
```
void method(Optional<Integer> value) { }
```

### Annotate methods returning null with `@Nullable`

- If `null` is unavoidable, annotate nullable values with `@Nullable`

**Good**
```
@Nullable Value method() { }
```

**Avoid**
```
Value method() { }
```
