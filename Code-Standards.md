### Use the code formatter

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

### Prefer to use library implementations when available
- First use a `java.lang` feature if there is one to accomplish your task
- Failing that we have guava, apache commons that have a lot of library functions

Historically new dependencies are not eagerly added. New libraries likely deserve some discussion before they are added.

### Do not use nulls
Use empty collection types (empty set, empty list), or Optional instead
