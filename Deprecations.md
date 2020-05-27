## Deprecate Correctly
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
