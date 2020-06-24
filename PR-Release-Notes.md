Include a release note for notable changes that players would probably want to know about. Do not include a release note if there is no visible change to players.

Example formats:

FIX|Game can crash when attacking neutrals
UPDATE|Player names in lobby are now alpha sorted
FEATURE|Can right click player names to see info, including registration date.

Note, the first token should be one of: { FIX, UPDATE, FEATURE }, following by a pipe, followed
by the release note text. The release note is intended for a non-technical audience, it should make sense,
be concise and give an overview of what changes that would be useful information  for the player.

Think of a player asking you, "what has changed since the last version", and how you would answer that.
Description text can be long, Do not add line breaks, just use line wrapping and keep typing. Example:

< !--START_BLOCK -- > FEATURE|This is a very long feature request comment.  This is a very long feature request comment.  This is a very long feature request comment. This is a very long feature request comment. This is a very long feature request comment.< !-- END BLOCK -- >
-->
<!--
Add a comment for the release notes below between the RELEASE_NOTE comment blocks below
-->

```
<!--RELEASE_NOTE--><!--END_RELEASE_NOTE-->
```