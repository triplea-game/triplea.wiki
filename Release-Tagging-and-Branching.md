Instructions for how to trigger a release build. Simply need to push a tag, git instructions below:

```
git fetch origin && git checkout master && git pull --rebase  ## update local git to latest
git checkout -b release_1_8_0_7    ## create release branch
git tag -a 1.8.0.7 -m 'release_1_8_0_7'    ## tag it
git push origin release_1_8_0_7    ## push the branch
git push origin --tags          ## push the tags
git tag -l           ## show the tags
git branch -a       ## show the branch
```
