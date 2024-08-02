A powerful feature of this addon is more types of scoreboards/tags, on Java 11 types of scoreboards exist. When using my new unitx:tag and unitx:scoreboard commands you can add the new event tag/scoreboard which track 100+ different things from addon events. That is a lot of data to tracked so I won't explain what each thing does but the name is self-explanatory and more information can be found on the [official microsoft addon documentation](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/worldafterevents?view=minecraft-bedrock-stable). There are also a few edge cases which I explain below. 

The first edge case is source tag/scoreboards types, which all have name "source" or something similar to that in the name like "deadentity", these are event trackers that track the activation of the event and not actual data. When a tracker tag with the name of "activatebutton" with some type of source activates, the source entity will get the tag "activatebutton". Similarly when a scoreboard tracker is setup an entity on the scoreboard "activatebutton" will have 1 score **added** to themselves every time that the event is activated. 

The second edge case is strings, for example [damage](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/entitydamagecause?view=minecraft-bedrock-stable) returns a string which is what the tag trackers use, however, scoreboards can't use strings so instead scoreboards will convert data like this into numbers in descending order, ex anvil=0, blockExplosion=1. This fixes a lot of issues but not all of them so full strings like typeid won't work as a scoreboard tracker. A last note is numbers ex: 3.14 is that scoreboards only can use integers so values like this would be converted into 3, however tags will still use the whole number. 

A last note is when a tag is not set up as a source, the tag that will be given by `<tagId>:<value>` ex: `test:3.14` which is part of this addons inbuilt variable system.
***
### Button push<br />
Triggers when a button is pushed by the player.<br />
`buttonpush.source`<br /><br />
`buttonpush.block.x`<br />
`buttonpush.block.y`<br />
`buttonpush.block.z`<br />

***
### Effect add
Triggers when a new effect is added to an entity.<br />
`effectadd.source`<br /><br />
`effectadd.effect.amplifier`<br />
`effectadd.effect.duration`<br />
`effectadd.effect.displayname`<br />
`effectadd.effect.typeid`<br />

***
### Entity die
Triggers when an entity dies.<br />
`entitydie.damagesource.entity`<br />
`entitydie.deadentity`<br />
`entitydie.damagesource.projectile`<br /><br />
`entitydie.damagesource.cause`<br />

***
### Entity health changed
Triggers when an entity's health changes.<br />
`entityhealthchanged.source`<br /><br />
`entityhealthchanged.newvalue`<br />
`entityhealthchanged.oldvalue`<br />

***
### Entity hit block
Triggers when a entity hits a block.<br />
`entityhitblock.source`<br /><br />
`entityhitblock.block.blockface`<br />
`entityhitblock.block.x`<br />
`entityhitblock.block.y`<br />
`entityhitblock.block.z`<br />

***
### Entity hit entity
Triggers when a entity hits another entity.<br />
`entityhitentity.damagingentity`<br />
`entityhitentity.hitentity`<br />

***
### Entity hurt
Triggers when an entity gets hurt.<br />
`entityhurt.hurtentity`<br />
`entityhurt.damagesource.damagingentity`<br />
`entityhurt.damagesource.damagingprojectile`<br /><br />
`entityhurt.damage`<br />
`entityhurt.damagesource.cause`<br />

***
### Entity load
Triggers when an entity gets loaded.<br />
`entityload.source`<br />

***
### Entity spawn
Triggers when a entity spawns.<br />
`entityspawn.source`<br /><br />
`entityspawn.cause`<br />

***
### Item complete use
Triggers when an item that is being used completes the action.<br />
`itemcompleteuse.source`<br /><br />
`itemcompleteuse.useduration`<br />

***
### Item release use
Triggers when an item that is being used is released from an action.<br />
`itemreleaseuse.source`<br /><br />
`itemreleaseuse.useduration`<br />

***
### Item start use
Triggers when an item that is being used starts being used.<br />
`itemstartuse.source`<br /><br />
`itemstartuse.useduration`<br />

***
### Item start use on
Triggers when an item that is being used on a block starts being used.<br />
`itemstartuseon.source`<br /><br />
`itemstartuseon.blockface`<br />
`itemstartuseon.block.x`<br />
`itemstartuseon.block.y`<br />
`itemstartuseon.block.z`<br />

***
### Item stop use
Triggers when a item that was being used stops being used.<br />
`itemstopuse.source`<br /><br />
`itemstopuse.useduration`<br />

***
### Item stop use on
Triggers when a item that was being used on a block stops being used.<br />
`itemstopuseon.source`<br /><br />
`itemstopuseon.block.x`<br />
`itemstopuseon.block.y`<br />
`itemstopuseon.block.z`<br />

***
### Item use
Triggers when an items is used.<br />
`itemuse.source`

***
### Item use on
Triggers when an items is used on a block.<br />
`itemuseon.source`<br /><br />
`itemuseon.blockface`<br />
`itemuseon.facelocation.x`<br />
`itemuseon.facelocation.y`<br />
`itemuseon.facelocation.z`<br />
`itemuseon.block.x`<br />
`itemuseon.block.y`<br />
`itemuseon.block.z`<br />

***
### Lever action
Triggers when a lever is flipped by an entity.<br />
`leveraction.source`<br /><br />
`leveraction.ispowerd`<br />
`leveraction.block.x`<br />
`leveraction.block.y`<br />
`leveraction.block.z`<br />

***
### Player break block
Triggers when a block is broken by a player.<br />
`playerbreakblock.source`<br /><br />
`playerbreakblock.block.x`<br />
`playerbreakblock.block.y`<br />
`playerbreakblock.block.z`<br />
`playerbreakblock.block.typeid`<br />

***
### Player dimension change
Triggers when a player changes dimension.<br />
`playerdimensionchange.source`<br /><br />
`playerdimensionchange.fromdimension`<br />
`playerdimensionchange.todimension`<br />
`playerdimensionchange.fromlocation.x`<br />
`playerdimensionchange.fromlocation.y`<br />
`playerdimensionchange.fromlocation.z`<br />
`playerdimensionchange.tolocation.x`<br />
`playerdimensionchange.tolocation.y`<br />
`playerdimensionchange.tolocation.z`<br />

***
### Player gamemode change
Triggers when a player changes gamemode.<br />
`playergamemodechange.source`<br /><br />
`playergamemodechange.fromgamemode`<br />
`playergamemodechange.togamemode`<br />

***
### Player place block
Triggers when a block is placed by a player.<br />
`playerplaceblock.source`<br /><br />
`playerplaceblock.block.x`<br />
`playerplaceblock.block.y`<br />
`playerplaceblock.block.z`<br />

***
### Pressure plate push
Triggers when an entity activates a pressureplate.<br />
`pressureplatepush.source`<br /><br />
`pressureplatepush.previousredstonepower`<br />
`pressureplatepush.redstonepower`<br />
`pressureplatepush.block.x`<br />
`pressureplatepush.block.y`<br />
`pressureplatepush.block.z`<br />

***
### Tripwire trip
Triggers when an entity activates a tripwire.<br />
`tripwiretrip.source`<br /><br />
`tripwiretrip.ispowered`<br />
`tripwiretrip.block.x`<br />
`tripwiretrip.block.y`<br />
`tripwiretrip.block.z`<br />

***
### Player spawn
Triggers when the player spawns.<br />
`playerspawn.source`<br /><br />
`playerspawn.initialspawn`<br />

***
### Projectile hit block
Triggers when a projectile hits a block.<br />
`projectilehitblock.source`<br />
`projectilehitblock.projectile`<br /><br />
`projectilehitblock.hitvector.x`<br />
`projectilehitblock.hitvector.y`<br />
`projectilehitblock.hitvector.z`<br />
`projectilehitblock.location.x`<br />
`projectilehitblock.location.y`<br />
`projectilehitblock.location.z`<br />
`projectilehitblock.block.x`<br />
`projectilehitblock.block.y`<br />
`projectilehitblock.block.z`<br />
`projectilehitblock.face`<br />
`projectilehitblock.facelocation.x`<br />
`projectilehitblock.facelocation.y`<br />
`projectilehitblock.facelocation.z`<br />

***
### Projectile hit entity
Triggers when a projectile hits an entity.<br />
`projectilehitentity.source`<br />
`projectilehitentity.projectile`<br />
`projectilehitentity.hitentity`<br /><br />
`projectilehitentity.hitvector.x`<br />
`projectilehitentity.hitvector.y`<br />
`projectilehitentity.hitvector.z`<br />
`projectilehitentity.location.x`<br />
`projectilehitentity.location.y`<br />
`projectilehitentity.location.z`<br />

***
### Target block hit
`targetblockhit.source`<br /><br />
`targetblockhit.hitvector.x`<br />
`targetblockhit.hitvector.y`<br />
`targetblockhit.hitvector.z`<br />
`targetblockhit.previousredstonepower`<br />
`targetblockhit.redstonepower`<br />
`targetblockhit.block.x`<br />
`targetblockhit.block.y`<br />
`targetblockhit.block.z`<br />