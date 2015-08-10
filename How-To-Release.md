
Create release branch:
```
git checkout -b <new_version>
git tag -a <new_version> -m '<new_version>'
git push origin <new_version>
git push origin --tags
```

That branch is then available for testing and having bug fixes merged into it. Those bug fixes would also be merged into the master branch as well.