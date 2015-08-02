## Get a linux style shell
(edit: chris: this is not necessary, you can use git for windows, or tortoiseGit)
Either:
- use linux
- find the Mac OS terminal
- use cygwin

## Get git
The following command should work 
`% which git`

## Fork the main repo in github to your account
## Do the git clone
`git clone <repo-url-you-just-forked>`

## Set up your IDE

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


## Running tripleA and tests

Main game launcher is "GameRunner.java". When running, you need the following folders on the classpath:
- maps
- assets

Same for when running tests.