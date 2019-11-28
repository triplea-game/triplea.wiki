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
