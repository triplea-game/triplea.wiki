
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
 - to the extent possible, allow a reader to read code in a single vertical pass from top to bottom
   without having to jump around to find method definitions.
 - checkstyle will require method overloads to be declared next to each other
