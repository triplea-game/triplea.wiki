Instructions for how to trigger a release build. Simply need to push a tag, git instructions below:

```
  ## update local git to latest
git fetch origin && git checkout master && git pull --rebase  
  ## tag it
git tag -a 1.8.0.7 -m 'release_1_8_0_7'

  ## push the tags
git push origin --tags

  ## check the tag was created
git tag -l 
```

Once complete head over to travis (https://travis-ci.org/) to verify a build has started. Release artifacts will land in: https://github.com/triplea-game/triplea/releases

Find the one matching the tag pushed. Now testing should happen (perhaps a few days to a week or so,  several games should be played for a few hours to make sure things are solid).When things are looking good, go back and uncheck the "prerelease" checkbox.
