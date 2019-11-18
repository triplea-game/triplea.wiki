# Java Conventions
- Follow: [Google java style](http://google.github.io/styleguide/javaguide.html)
- Install and use IDE checkstyle and formatting, see the IDE setup notes in wiki.

### `null` handling
- Avoid returning `null` values. Prefer `Optional`.
- Avoid passing `null` values as parameters to public APIs. Prefer method overloads so the parameter does not need to be specified at all
- Avoid `Optional` parameters, prefer method overloads that omit parameters
- If `null` is unavoidable, annotate nullable values with `@Nullable`


### Deprecate Correctly
To deprecate add both a `@Deprecated` annotation  _and_ a `@deprecated` documentation 
in the javadocs. Include a comment on what can be done to avoid the deprecated call.

Example:
```
/**
 * @Deprecated Use 'fooBar()' instead
 */
 @deprecated
 public void foo(int param) {
 :
 :
```

## Depth first method ordering
For full details, please see *Chapter 5 'Formatting'* in [Clean Code](http://ricardogeek.com/docs/clean_code.html)

Example:
```java

public void firstPublicMethod() {
  firstPrivateMethodInvoked();
  secondPrivateMethodInvoked();
}

private void firstPrivateMethodInvoked() { }
private void secondPrivateMethodInvoked() { }

public void secondPublicMethod() { }
```

Note:
 - goal is to keep vertical distance between first usage and declaration reasonably short / minimized. 
 - checkstyle will require method overloads to be declared next to each other

## Variables
Define variables as close to their usage as possible.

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


## TODO comments: attach a tracking 'token' [#5249](https://github.com/triplea-game/triplea/issues/5249)

Attach a 'tracking token', or a 'grep token' to TODO comments so that they can all be found as part of larger piece of work. Favor TODO statements that are a clear in terms of what needs to be done.

EG:
```
TODO: Project#12 ... this relates to a github project
TODO: Issue#5312 ... this relates to an initiative discussed in github issues 
TODO: Topic#1183 ... this relates to a forum discussion 
```

## Import inner classes

Instead of:
```
someClass.innerClass.methodCall();
```
Favor:

```
import someClass.innerClass;

innerClass.methodCall();
```

### Refer to objects by their interfaces

Effective Java Item 52: http://thefinestartist.com/effective-java/52

Instead of:
```
ArrayList<String> strings = new ArrayList<>();
```
Favor:
```
Collection<String> strings = new ArrayList<>();
```