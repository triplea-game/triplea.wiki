# How to release TripleA  
## Steps to take before tagging a release:
1.	Ensure you have the latest version (git pull)
2.	Ensure Java 6 compatibility:
  1.	Download Oracle JDK6 and an old copy of Eclipse that works with java 6.  Install both on a VM, and make sure there no other Java versions installed so that Eclipse does not get mixed up.
  2.	Download the source onto vm somehow and set up the eclipse project.
  3.	Make sure there are no “problems” or Red X’s anywhere in the project.
  4.	Ensure it compiles and can run a few games.
  5.	If there	are any problems or red bits, then change the code to be java 6 compatible and commit to the repo.
3.	Ensure all tests are passing:
  1.	Using ant and/or eclipse, run all unit tests (`ant test`).  
  2.	Ensure that all are passing.  Fix any bugs and commit.  It might be worth running the tests under multiple versions of the JDK.
4.	Ensure build scripts still work, and the game can run and play:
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
5.	Make sure the changelog is filled with just about all significant changes and bug fixes.
6.	Make sure a ‘beta’ copy has been out in the wild for at least 1-2 weeks, with no bugs reported against it and no changes to it since it was out.
  1.	This is especially true about “stable” releases.  When you think you are ready to take a beta (unstable) release, and re-release it as stable, make sure that the beta version had a full release and has been played in the online lobby for at least a couple weeks, with no bugs reported against it and no non-cosmetic commits to it, before you re-release it as a stable (and yes, you will bump the version number in order not to confuse people).  

## About the TripleA Version Number:
The last step before tagging is to bump the version number.  
This is non-trivial, and we have a very specific scheme we follow because it does affect a lot of things, such as loading old savegames.  
The TripleA Version number looks like “X.X.X.X”, such as “1.6.1.5” or “1.8.0.5”.  The numbers are called, in order: major.minor.point.micro  
If we bump any number except for ‘micro’, then all savegames from the previous version will be incompatible with the new version.  However, if we only bump the ‘micro’, then triplea will attempt to load savegames from any other version of triplea that has the same major.minor.point numbers.  
What this means, is that we need to decide on what to bump the version number to, based on what has changed in the engine.  
If our changes have rendered savegames unable to load, most likely because we changed one of the serialized data objects that are part of either the GameData object or any of the Delegate objects, then we MUST bump our version number by a major, minor, and/or point.  
UI changes, AI changes, rules and logic changes, and even API changes in most cases, usually do not cause savegame compatibility to break.  In this case, we should test extensively by grabbing various savegames from the previous versions (that have the same major.minor.point) and making sure they all load and play just fine (you can find lots of savegames in the forum at A&A.org).  Assuming savegames still load and play just fine, then we ONLY bump the ‘micro’ number.  
A further thing to note: We generally bump the version numbers once we make a savegame breaking change to the engine, even if we are not ready to release for another few months.  This is so that people who download and test the development branch or pre-release jars do not have issues with trying to load old savegames.  Development build should end with an EVEN micro, and full releases should end in an ODD micro.  

Last thing to note about backwards compatibility: We include a folder called ‘old’ that contains older versions of TripleA.  If TripleA tries to open a savegame that was made from a version of triplea with a different major.minor.point, it would normally not be able to do so, and so instead starts a new process directing the appropriate TripleA jar file in the old directory to open this savegame.  This also works when trying to join an ‘older’ game in the lobby; TripleA will tell the older jar to open and join that lobby game.  
Because micro number changes do not matter for savegames, version 1.7.0.5 of triplea can open 1.7.0.3 and 1.7.0.2 and 1.7.0.1 savegames (and of course can not open 1.7.1.x or 1.6.x.x, etc).  This means that we do not need to include every single triplea release in the ‘old’ directory, we only need the ‘latest’ triplea release for any given major.minor.point combination.  
So, to give a full example:  
Our last release (and current version number) was 1.8.0.7, but after several months, we decide to remove several fields in the ‘Unit’ object, and add several more that require non-null values at all times.  Adding fields usually does not break savegame compatibility as long as a null value is acceptable, but removing or renaming fields will definitely mess things up.  Because of this, we bump our version number up to 1.8.1.0 immediately (even).  We then find a copy of the previous version’s jar file and rename it to “triplea_1_8_0_7.jar” and put it into the ‘old’ directory and commit.  Several more months of coding go by, and we decide to release a beta (unstable) version for testing, with the idea that if no bugs are found we will quickly move to make a stable version (because we dislike beta versions that do not quickly become stable, because that splits the lobby users up into different versions for too long a time).  All our tests and steps above pass, so we then bump the version to 1.8.1.1 (odd) because it is a release.  

## Change the version number, then Tag the release:
The version number actually exists in 3 places, and must be changed in all 3 to match:
*	src/games/strategy/engine/EngineVersion.java
  *	public static final Version VERSION = new Version(1, 8, 0, 7);
*	.ant.properties
  *	triplea.version=1_8_0_7
*	changelog.txt
  *	The top of the file is whatever version is current: Changes for 1.8.0.7
Change in all three, then assuming all previous steps have been good, Tag the release:
```
git checkout -b release_1_8_0_7
git tag -a 1.8.0.7 -m 'release_1_8_0_7'
git push origin release_1_8_0_7
git push origin --tags
git tag -l
git branch -a
```
That branch is then available for testing and having bug fixes merged into it. Those bug fixes would also be merged into the master branch as well.  

## Build all the versions we will need:
You will need both a Windows and a Mac computer.  We will assume you are lacking one of them.
We are going to create 2 versions of each release: a ‘basic’ version, and a version that contains extra maps.  (Optional in the future: switch to just using the extra map version, which users prefer because everyone comes for the WWIIvX games.)  
You can see the latest copy of all maps using SVN: https://sourceforge.net/p/tripleamaps/code
Before you begin building the releases, open up a copy of TripleA (any recent version) and download the following maps (or redownload them to make sure they are fresh, if you already have them):
*	270BC
*	270BC-old_skin
*	World War II Classic 
*	World War II Revised
*	World War II v3
*	World War II v4
*	World War II v5 1942
*	World War II v6 1941
*	World War II Pacific
*	World War II Europe
*	World War II Global
*	World War II Global-battlemap_skin  
  
Now to build:  
1.	If you are Windows:
  1.	`ant release`
    1.	This generates:
      1.	zip for all platforms
      2.	zip for bots
      3.	zip for lobby server (we do not distribute this)
      4.	zip with source files
      5.	windows installer exe
      6.	windows installer exe with bundled java
    2.	Copy these files out of the ‘release’ directory and into some temporary directory
  2.	Copy the above listed maps (and only those) into the ‘maps’ directory.  You want to copy BOTH the .zip and the .properties files for each of those listed maps.
  3.	`ant release`
    1.	Again, copy these larger files out of the release directory into a new different temp directory.  You can also delete the server-zip, since we don’t need both.
2.	If you are Mac OS:
  1.	`ant macRelease` and `ant zip` and `ant zipServer` and `ant zipSource` and `ant zipBots`
    1.	This generates: 
      1.	zip for all platforms
      2.	zip for bots
      3.	zip for lobby server (we do not distribute this)
      4.	zip with source files
      5.	Mac os dmg app
  2.	Copy the above listed maps (and only those) into the ‘maps’ directory.  You want to copy BOTH the .zip and the .properties files for each of those listed maps.
  3.	`ant macRelease` and `ant zip` and `ant zipServer` and `ant zipSource` and `ant zipBots`
    1.	Again, copy these larger files out of the release directory into a new different temp directory.  You can also delete the server-zip, since we don’t need both.
3.	Using SFTP, upload these to our sourceforge site: https://sourceforge.net/projects/triplea/files/
  1.	Assuming your version number is 1.8.0.7, you will create a “1_8_0_7” and “1_8_0_7_extra_maps” directories, under the root “triplea” directory for a stable release, and under “TripleA_Unstable” for beta releases.  
  
Unless you are rich and have both a Mac and Windows computers to release on, we will now need to find someone to release the version you were unable to.  
It seriously pisses off our users when we release a new version but have the Mac version missing for a week, so please:  
DO NOT TELL ANYONE ABOUT THE RELEASE YET  
So, start a thread in the forum asking if someone can pretty please release the Mac (or windows) version for you, and include a link to the two “source zips” (basic and extra maps versions) that you just uploaded.  
That person can then upload the mac dmg (or windows exe’s) to either sourceforge or sendspace or somewhere, and you can download it and then upload it to sit beside all the other verions.  
I also keep a backup copy in our other sourceforge project, TripleAMaps, so please upload all of these there as well: https://sourceforge.net/projects/tripleamaps/files/TripleA/  
(Unlike maps, do not commit releases to the svn or git.  They are WAY too big.)  


# Wait, we are not done yet.  We need to update the lobby server, the lobby and version properties files, the main website, and also create a forum post.  I’ll fill these details in tomorrow…