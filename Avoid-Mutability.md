## Avoid Mutability

Try to make all variables final and immutable.

Instead of:
```
int value = 2;
if(condition) {
  value = 3;
}
```

Prefer:
```
final int value = condition ? 3 : 2;
```

## Do not mutate parameters, avoid "out" and avoid "in/out" parameters [#5489](https://github.com/triplea-game/triplea/issues/5489)

Instead of:
```
void processCollection(Collection<String> input) {
  input.add("new value");
}
```

Favor:
```
Collection<String> processCollection(Collection<String> input) {
  Collection<String> copy = new ArrayList<>(input);
  copy.add("new value");
  return copy;
}

```
