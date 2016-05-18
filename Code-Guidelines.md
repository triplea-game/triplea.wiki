For information about the PR / code review process, please see: https://github.com/triplea-game/triplea/wiki/Code-Reviewers-and-Pull-Request-Guidelines

This is a technical page about coding standards, things that are likely to get called out in PRs when spotted. These are also guidelines, roughly agreed upon, allowing us to skip over the trivial things and focus more on the important.


## Java Code Standards

### Please Use the code formatter

- https://github.com/triplea-game/triplea/wiki/Code-Format


### DRY - do not repeat yourself

- https://en.wikipedia.org/wiki/Don%27t_repeat_yourself

Avoid copy/paste code, repetitious code.


### Spell out variable names


Instead of:
```
void foo(Unit u, Attachment a, int b) {
 if( b > 0 ) ...
 :
}
```

Prefer:
```
void foo(Unit unit, Attachment attachment, int count) {
 if( count > 0 ) ...
 :
}
```


It's good to keep in mind that a human being can only remember so many things at once, around 7. If a person has to remember both what args "a" and "b" mean, that is already 2 out of 7. Chances are good a person will soon need to scroll back up the page to remind themselves of what "a" and "b" meant as they read through more code. One trick is to see if you can read code in one continuous downward pass and it all mostly make sense. The having to scan back and forth, searching for things, is one relatively sure sign that code will be more difficult to maintain and understand. This makes adding new code more difficult, since often we first seek to first understand the existing code.

*notable exceptions*
- `Exception e`
- `for(int i`
- one liner lambda 

###Use consistent Naming

Write TripleA wit a capitol 'A', and stay with the Java Code Standard (e.g. variable names lowercase, constants uppercase, class names start with a capitol letter etc.)

### Prefer to use mock objects from a library, rather than creating our own


Note the gradle dependency: `testCompile 'org.mockito:mockito-all:2.0.2-beta'`, which allows us to use mockito. 

An example usage:
https://github.com/triplea-game/triplea/blob/master/test/games/strategy/engine/framework/startup/mc/GameSelectorModelTest.java


Search for the "@mock" annotation to see some examples.

Note:
- the `@RunWith` at the top of the unit test
- the `@mock` variable declaration, allows you to use an object without actually constructing it
- the staticly imported method calls that define the behavior of the mock: 
   `when(mockGameData.getGameVersion()).thenReturn(mockVersion);`

### Prefer to use library implementations when available (do not re-invent the wheel)
- First use a `java.lang` feature if there is one to accomplish your task
- Failing that we have guava, apache commons that have a lot of library functions

Historically new dependencies are not eagerly added. New libraries likely deserve some discussion before they are added.

### Do not use nulls
Use empty collection types (empty set, empty list), or Optional instead

### Deprecate Correctly
When you have a good reason to derecate a method or complete class, add both - a @Deprecated annotation _and_ a @deprecated documentation in the javadocs

### Handle exceptions completely
- `ClientLogger` is a utility class to log errors. Can be used as: `ClientLogger.logError(e)`
- Always log surrounding context, if there are any args or relevant values, log them, for example:
```
public int processXmlData(Unit unit, XmlTransmitter transmitter) {
  try{
     transmitter.send(unit)
  } catch (IOException e ) {
     String failMsg = "Failed to send unit data: " + unit + ", using transmitter: " + transmitter;
     ClientLogger.logError(failMsg, e);
  }
}

```
In the above, note that we are logging the values of the two arg, if there were any interesting intermediate values in the method, we would log those too. Without this information, if we ever do get an exception, and it is related to data, we'll be scratching our heads on how to reproduce the problem. 
