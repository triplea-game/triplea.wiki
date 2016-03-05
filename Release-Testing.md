1. Test the following situations at a bare minimum (our unit tests cover virtually nothing):  
 1.	Can download maps, and can see and load both maps that come with triplea and downloaded maps.  
 2.	Single player vs each different AI.  Just a single round or two is enough.  
   1.	Save the game midway through.  Try to load the game later, and make sure it worked.  
 3.	Online multiplayer through the lobby vs someone else with the same version of the engine.  
 4.	Local host + client  
   1.	This means start up two copies of triplea.  In one copy you click ‘host networked game’ and start hosting.  In the other copy you click ‘connect to networked game’ and join.  The client should choose the FIRST player in the list (this is to test that the delegates are sending data correctly).  Start the game and play a round against yourself, making sure everything looks good.  
2. Play by Email, and Play by Forum  
  1.	You can test both at once by setting up a game against yourself that has both settings enabled.  You will probably need to add two email addresses for this to work.  I also recommend testing the play by forum against both AxisAndAllies.org and TripleAWarClub.org, and also testing the play by email against both a gmail and a hotmail email account.  
3.	Make sure the changelog is filled with just about all significant changes and bug fixes.  
4.	Make sure a ‘beta’ copy has been out in the wild for at least 1-2 weeks, with no bugs reported against it and no changes to it since it was out.  
  1.	This is especially true about “stable” releases.  When you think you are ready to take a beta (unstable) release, and re-release it as stable, make sure that the beta version had a full release and has been played in the online lobby for at least a couple weeks, with no bugs reported against it and no non-cosmetic commits to it, before you re-release it as a stable (and yes, you will bump the version number in order not to confuse people).  