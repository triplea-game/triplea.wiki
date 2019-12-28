## Favor adding `@DisplayName` to each test case [#5525](https://github.com/triplea-game/triplea/issues/5525)


## Favor hamcrest assertThat for new tests  [#5526](https://github.com/triplea-game/triplea/issues/5526)

Use hamcrest matchers and `assertThat` syntax. 
- Keep existing tests consistent
- New tests should use 'hamcrest'

### Example

Instead of:
```
assertEquals(6, mfb.getAttackingUnits().size());
```
Use:
```
assertThat(mfb.getAttackingUnits(), hasSize(6);
```



## Testing, favor using helper functions  for "given, when, then" like structures to tests [#5489](https://github.com/triplea-game/triplea/issues/5489)

IE: we want to try and have tests that are as much as possible like:
```
void test() {
  givenConditionsReturningValue("value");
  String result = someObject.doSomething();
  assertThat(result, is("value"));
}
```
