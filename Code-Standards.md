
### Spell out variable names
Do not do this:
```
void foo(Unit u, Attachment a, int b) {
 if( b > 0 ) ...
 :
}
```

Do this:


A person is only able to remember about 7 things at once, using one of those memory slots to remember that r1 maps to 'round', and 'arg0' maps to quitEvent, and 'arg1' maps to quitResponse, and remembering where method was called, which method we are in, and a human mind is about at capacity already. Any further code and we'll have to do a code lookup to remind ourselves what arg0 means. 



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
