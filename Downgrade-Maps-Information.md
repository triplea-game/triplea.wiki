A list of (case sensitive) changes, to downgrade a map from a TripleA version to another one.

## Downgrade from 1.9.0.0.3266 to 1.8.0.9:  
(new:old)  
Note: Some items are not validated; thus, if your game plays on 1.8.0.9, this doesn't necessarily mean that you correctly downgraded it.

### Set:

`<triplea minimumVersion="1.8.0.9"/>`

### xml changes:

`attachmentList`:`attatchmentList`  
`<attachment`:`<attatchment`  
`attachment>`:`attatchment>`  
`="games.strategy.triplea.attachments`:`="games.strategy.triplea.attatchments`  
`="techAttachment`:`="techAttatchment`  
`="unitAttachment`:`="unitAttatchment`  
`="territoryAttachment`:`="territoryAttatchment`  
`="canalAttachment`:`="canalAttatchment`  
`="rulesAttachment`:`="rulesAttatchment`  
`="playerAttachment`:`="playerAttatchment`  
`attachTo=`:`attatchTo=`  
`="isImpassable"`:`="isImpassible"`  
`="rounds"`:`="turns"`  
`="Units Repair Hits End Turn"`:`="Battleships repair at end of round"`  
`="Units Repair Hits Start Turn"`:`="Battleships repair at beginning of round"`  
`="Naval Bombard Casualties Return Fire"`:`="Naval Bombard Casualties Return Fire Restricted"`

### map.properties changes:

`color.Impassable=`:`color.Impassible=`

### sounds.properties changes:

`.mp3`:`.wav`

### Non-code changes:

Change all sounds inside "/sounds" from "mp3" to "wav" format.

**Note:**

The following xml codes, as being properties, are not validated (if you leave them, the game will play, but they will set nothing in the engine) (it is suggested you double check you don't have them anymore):  
`="Units Repair Hits End Turn"`  
`="Units Repair Hits Start Turn"`  
`="Naval Bombard Casualties Return Fire"`  