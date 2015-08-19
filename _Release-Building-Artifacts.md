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
If you are Windows:  
Before beginning, you will need to download Launch4J (http://launch4j.sourceforge.net/) and NSIS (http://nsis.sourceforge.net/).   Launch4J is not necessary to use every time, it purely for editing the triplea.exe file and what options it passes onto java and the triplea.jar, such as minimum java version, heap size, icon, etc.  NSIS creates the packaged installer for TripleA, and it is required that the nsis.exe be put on your system path before you can create the triplea windows installer.  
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
  
If you are Mac OS:  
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

Using SFTP, upload these to our sourceforge site: https://sourceforge.net/projects/triplea/files/.  The settings to sftp it are host = `frs.sourceforge.net`, with your username and password.  The files will be located under `/home/pfs/project/triplea` (and `/home/pfs/project/tripleamaps/TripleA/`).  
Assuming your version number is 1.8.0.7, you will create a “1_8_0_7” and “1_8_0_7_extra_maps” directories, under the root “triplea” directory for a stable release, and under “TripleA_Unstable” for beta releases.  
  
Unless you are rich and have both a Mac and Windows computers to release on, we will now need to find someone to release the version you were unable to.  
It seriously pisses off our users when we release a new version but have the Mac version missing for a week, so please:  
DO NOT TELL ANYONE ABOUT THE RELEASE YET  
So, start a thread in the forum asking if someone can pretty please release the Mac (or windows) version for you, and include a link to the two “source zips” (basic and extra maps versions) that you just uploaded.  
That person can then upload the mac dmg (or windows exe’s) to either sourceforge or sendspace or somewhere, and you can download it and then upload it to sit beside all the other verions.  
I also keep a backup copy in our other sourceforge project, TripleAMaps, so please upload all of these there as well: https://sourceforge.net/projects/tripleamaps/files/TripleA/  
(Unlike maps, do not commit releases to the svn or git.  They are WAY too big.)  
Contact Veqryn / Chris Duncan for any logins and authentication you need.  

