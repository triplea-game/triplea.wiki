1.	Ensure you have the latest version (git pull)  
2.	Decide if we need to upgrade any of the libraries and packages we use  
  1.	We have two locations for these:  
    1.	`lib/` directory contains the java libraries we use.  Some are used only for the server, some only for testing.  
    2.	`installer/` directory contains the embedded JRE used for the Windows release that comes bundled with Java.  
      1.	To create the embedded JRE, install the latest Java JRE on a windows computer, then zip up the installed directory, and copy it into the installer dir.  Do not forget to change the ant build script to point to the new version.  
  2.	These should be updated on a regular basis to the latest versions that meet our compatibility requirements (all libraries should work with java 6 still), but should NEVER be updated on a stable release.  Libraries and the JRE should only be updated on an unstable release, that way users can test them before we go to stable.  
3.	Ensure Java 6 compatibility:  
  1.	Download Oracle JDK6 and an old copy of Eclipse that works with java 6.  Install both on a VM, and make sure there no other Java versions installed so that Eclipse does not get mixed up.  
  2.	Download the source onto vm somehow and set up the eclipse project.  
  3.	Make sure there are no “problems” or Red X’s anywhere in the project.  
  4.	Ensure it compiles and can run a few games.  
  5.	If there	are any problems or red bits, then change the code to be java 6 compatible and commit to the repo.  
4.	Ensure all tests are passing:  
  1.	Using ant and/or eclipse, run all unit tests (`ant test`).  
  2.	Ensure that all are passing.  Fix any bugs and commit.  It might be worth running the tests under multiple versions of the JDK.  
5.	Ensure build scripts still work, and the game can run and play:  
  1.	Run `ant zip`  
  2.	Unpack the zip file generated.  Run triplea from this directory.  
  3.	Test the following situations at a bare minimum (our unit tests cover virtually nothing):  
    1.	Can download maps, and can see and load both maps that come with triplea and downloaded maps.  
    2.	Single player vs each different AI.  Just a single round or two is enough.  
      1.	Save the game midway through.  Try to load the game later, and make sure it worked.  
    3.	Online multiplayer through the lobby vs someone else with the same version of the engine.  
    4.	Local host + client  
      1.	This means start up two copies of triplea.  In one copy you click ‘host networked game’ and start hosting.  In the other copy you click ‘connect to networked game’ and join.  The client should choose the FIRST player in the list (this is to test that the delegates are sending data correctly).  Start the game and play a round against yourself, making sure everything looks good.  
    5.	Play by Email, and Play by Forum  
      1.	You can test both at once by setting up a game against yourself that has both settings enabled.  You will probably need to add two email addresses for this to work.  I also recommend testing the play by forum against both AxisAndAllies.org and TripleAWarClub.org, and also testing the play by email against both a gmail and a hotmail email account.  
  4.	Assuming this is all good, go ahead and delete this copy.	  
6.	Make sure the changelog is filled with just about all significant changes and bug fixes.  
7.	Make sure a ‘beta’ copy has been out in the wild for at least 1-2 weeks, with no bugs reported against it and no changes to it since it was out.  
  1.	This is especially true about “stable” releases.  When you think you are ready to take a beta (unstable) release, and re-release it as stable, make sure that the beta version had a full release and has been played in the online lobby for at least a couple weeks, with no bugs reported against it and no non-cosmetic commits to it, before you re-release it as a stable (and yes, you will bump the version number in order not to confuse people).  