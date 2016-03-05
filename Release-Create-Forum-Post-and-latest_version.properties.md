## latest_version.properties file

The latest_version.properties file is a file that resides on the tripleawarclub.org web server (http://www.tripleawarclub.org/lobby/latest_version.properties) that controls what gets shown to users of older versions of triplea, when a new version of triplea is available.  This file is under version control of the TripleAMaps sourceforge svn, under `developer resources/triplea web/` (do not forget to commit changes).  The code that runs it can be found under games.strategy.engine.framework.GameRunner2.checkForLatestEngineVersionOut().  You can test out a copy of the properties file that you have uploaded by removing the checks to see if it has already been shown, and then iterate on the properties until they look the way you want them to.  The format is a .properties file format, which means each item on its own line, and no line breaks within an item.  The format is as follows:  
1.	`LATEST=1.8.0.5` -> This should be updated to whatever the newest version is.  This is the key that will tell people on older versions that it is time to upgrade.  
2.	`SHOW_FROM=1.6.1.4` -> This controls how far back the ‘changelog’ that is shown to the player will go.  I generally like to have it go back about 2 year’s worth of changes or so.  
3.	`LINK=http://triplea.sourceforge.net/` and `LINK_ALT=http://sourceforge.net/projects/tripleamaps/files/TripleA/` -> The links given to the player for where to go download the latest version.  
4.	`CHANGELOG=https://svn.code.sf.net/p/triplea/code/trunk/triplea/changelog.txt` -> Link for where to go to see the full changelog (needs to be updated to point to github).  
5.	` NOTES_1.8.0.5=<b style="font-size:120%">TripleA 1.8.0.5</b> (2015-Jan-01) <br /><b>- Bug Fixes: </b><br />Savegame size increasing exponentially bug fixed…….`  
  1.	The `NOTES_x.x.x.x=<html>` are the individual release notes for each of the versions, in html form.  Please follow the pattern that has already been established.  

The content for both will be quite similar, so I suggest doing both at the same time.  The main content is going to be a list of the new features, bugs, and changes.  To create this list, go take a look back through the changelog.  Any bug fixes that could have possibly affected the player should be listed.  Any changes to game rules or logic should be listed.  Any new major features should be listed.  Any new major refactorings or giant pieces of work that took forever to do should be listed.  Not everything in the changelog should be listed though, because we are only providing a summary to the end user, of things they care about.  


Once you are ready to release, you will upload the latest_version.properties file to the web servers.  The file is actually located on 2 different web servers, that way if one goes down we have a backup.  You will upload it to both the `triplea.sourceforge.net` web server, and also so `tripleawarclub.org` web server.`  Do this by scp’ing, or using win-scp, to upload it to `/srv/www/ tripleawarclub.org/public_html/lobby/` on the `tripleawarclub.org` web server, and by using SFTP to upload to `web.sourceforge.net` with your username and password, and then our project’s files will be in location `/home/project-web/t/tr/triplea/htdocs/`. 


## Creating the forum post
Avoid posting anything to the forum until we are ready to release.  
The forum post will be similar to past forum posts (example: http://tripleadev.1671093.n2.nabble.com/TripleA-1-8-0-5-Stable-has-been-released-tp7587305.html).  It is basically a notice to everyone that there is a new version, where to download it, and here are the cool features, bug fixes, and changes in it, etc.  Please use something close to the same format as previous posts.  

Also go create the forum thread on the following 3 websites: http://tripleadev.1671093.n2.nabble.com/Announcements-f1671668.html (pin it, and make sure only the latest stable (and unstable if applicable) are pinned), http://www.axisandallies.org/forums/index.php?board=53.0, and http://www.tripleawarclub.org/modules/newbb/viewforum.php?forum=1.  

