At the end of this document you will be able to:
- simulate a Travis build (local gradle build)
- run an ant build (current build process but soon to be deprecated with gradle)
- get set up in eclipse or intelliJ - import project, compile, run tests and run game

## Things you'll need

- eclipse or intelliJ
- github account
- A shell with: git, ant

Cygwin is a decent shell emulator for windows.


## Install and Config Git
- Make sure when you install git on a windows computer, that you tell it to only use UNIX style line endings, including when checking out!
- To ensure this, run this command after installing git: `git config --global core.autocrlf input`

## Cloning
- First fork the main repo
- `git clone <repo-url-you-just-forked>`  (TODO: this can be better captured with hub commands)

## Building

Simply matter of running ant (compiles, tests, builds jar), or ./gradlew check (compiles and tests). Travis runs the gradle command and will be expanded to also build artifacts.

```
$ cd triplea-game
$ ant
$ ./gradlew check
<placeholder, add commands to build gradle artifacts>
```

## IDE Setup

### IntelliJ
`<placeholder, please fill me in>`
`<placeholder for setting the code style formatter>`

### Eclipse
Workspace one folder above where you cloned triplea
- new project "triplea"
- fix build folders, src has an "excluded" in it:
-- build path should just be 'src' and 'test', and everything in them with no exclusion
- all jars in lib folder should be on classpath, likely picked up automatically
`<placeholder for setting the code style formatter>`


## IDE: Running tripleA and tests

Main game launcher is "GameRunner.java". When running, you need the following folders on the classpath:
- maps
- assets

Same for when running tests.