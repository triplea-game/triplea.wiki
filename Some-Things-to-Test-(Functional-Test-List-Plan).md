List of some of the more important things to test. This list is intended to become a list of  of functional (aka acceptance or user story) tests.

- Maps have valid XML  (if we drop checkers/go/chess then we'll need to be loose about a valid map having valid java references)
- can do some stuff like launch the game
- launch the lobby locally, join it
- RMI stuff, though probably better to play a game headless via network lobby, should find networking problems that way. Also, I think we will want to get away from RMI pretty quickly, so less dependency on it the better.