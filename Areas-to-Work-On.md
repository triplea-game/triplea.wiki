## source forge deprecation
  - website
  - installation links of where to get the install file
  - migration of maps to github

## installation / user upgrades
  - old map saves can be loaded in new engines (lots of code benefits of doing this too)
  - faster upgrade / installation
  - smaller download file size

## improving code base
  - modernizing development pipeline
     - automated build of installation artifacts after pull requests are merged
  - removing unused or incomplete features
  - removing unnecessary complexity, simplify the necessary complexity
  - add automated integration and functional tests
  - improve unit test coverage

## gameplay efficiency improvements
  - pre-planning of purchases, purchases "templates"
  - pre-planning of combat moves (mechanism for this not terribly clear)
  - lower latency network play (client games can notice significant lag)

## game usability improvement on laptop
  - units are highlighed on hover, can be selected with space and then released with another space bar click
  - typing a number after moving a unit repeats the move "n" times where n == the number typed
  - (shipped) faster scrolling using arrow keys

## game experience and controls
  - map download indicator
  - uninstalled maps give prompt to download instead of the game closing
  - better sounds
  - better map gfx
  - better UI control layouts (for example, the welcome screen menu could be improved)
  - better selection of transports, easier timer moving units around
  - grouping and organizing settings together, adding a description to each setting

## lobby improvements
  - game staging screens show when you do not have a map
  - friends
  - save game automatically capture players, players from save games are highlighted in the lobby
  - show pings
  - save game manager, includes meta data when saving/load game, so you can browse your save games similar to how the download games are browsed.

## game/lobby usage statistics
  - Java version of lobby users (will allow devs to jump to more modern java)
  - Map play counts, which maps are really popular and should get focus?

## game internationalization
  - Strings grouped and framework added to show translated versions as an option

## AI work
  - AI code design updates, clean up / organize the code
  - fixes to gameplay logic
  - performance updates