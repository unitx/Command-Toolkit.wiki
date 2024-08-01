Along with this addon featuring powerful selectors this addon also features two ways to detect/track data. These two methods are the new unitx:datastore command and unitx:scoreboard and unitx:tag commands. On minecraft java edition along with dummy scoreboards, other types of scoreboards exist like health, so my addon adds the same concept to tags/scoreboards. 

Scripts in addon on bedrock edition have something called events which trigger when certain actions are done like breaking a block, using my custom tag/scoreboard commands you can set up tags or scoreboards that track values when these actions are completed, these trackers come in 2-3 main part. 

The first part of triggers, which include the name of "source" in the trigger name or are names like entityhurt.damagesource.damagingentity, when setup as a tag these will add the id to the entity when the action is triggered, for example when placing a block with the tag tracker of "placeblock" the entity or source of the event will get the tag "placeblock". Something similar happens to the scoreboard tracker, however, instead of a set value the entity or source of the event will have 1 score for each activation added to their score on the scoreboard. 

For the second part of triggers, when these are triggered all of the entity tags which include the <id> will be removed and 1 new tag formed as <id>:<value> will be added to the entity which will give the entity the most up-to-date tag with the value from the event. Scoreboard triggers also do the same thing instead of adding 1 to the entity's value the entity's value is set directly trigger value, with one expectation many things ingame return strings for example gamemodes return something like "adventure" so for scoreboard values these strings are converted from descending order from the Microsoft docs into numbers so "adventure" would turn into 0 on the scoreboard. The other thing to note is scoreboards only accept integers so all decimal numbers are rounded down, so that's one use for tags along with strings that cannot be converted into a number like ids of blocks. 

***
### Button push<br />
Triggers when a button is pushed by the player.<br />
`buttonpush.source`<br />
`buttonpush.block.x`<br />
`buttonpush.block.y`<br />
`buttonpush.block.z`<br />

***
### Effect add
[Microsoft docs](https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/effectaddafterevent?view=minecraft-bedrock-stable)<br />
Triggers when a new effect is added to an entity.<br />
`effectadd.source`<br />
`effectadd.effect.amplifier`<br />
`effectadd.effect.duration`<br />
`effectadd.effect.displayname`<br />
`effectadd.effect.typeid`<br />

***
### Entity die
`entitydie.damagesource.cause`<br />
`entitydie.damagesource.entity`<br />
`entitydie.damagesource.projectile`<br />
`entitydie.deadentity`<br />

***
### Entity health changed
`entityhealthchanged.source`<br />
`entityhealthchanged.newvalue`<br />
`entityhealthchanged.oldvalue`<br />

***
### Entity hit block
`entityhitblock.source`<br />
`entityhitblock.block.blockface`<br />
`entityhitblock.block.x`<br />
`entityhitblock.block.y`<br />
`entityhitblock.block.z`<br />

***
### Entity hit entity
`entityhitentity.damagingentity`<br />
`entityhitentity.hitentity`<br />

***
### Entity hurt
`entityhurt.damage`<br />
`entityhurt.hurtentity`<br />
`entityhurt.damagesource.cause`<br />
`entityhurt.damagesource.damagingentity`<br />
`entityhurt.damagesource.damagingprojectile`<br />

***
### Entity load
`entityload.source`<br />

***
### Entity spawn
`entityspawn.cause`<br />
`entityspawn.source`<br />

***
### Item complete use
`itemcompleteuse.source`<br />
`itemcompleteuse.useduration`<br />

***
### Item release use
`itemreleaseuse.source`<br />
`itemreleaseuse.useduration`<br />

***
### Item start use
`itemstartuse.source`<br />
`itemstartuse.useduration`<br />

***
### Item start use on
`itemstartuseon.source`
`itemstartuseon.blockface`
`itemstartuseon.block.x`
`itemstartuseon.block.y`
`itemstartuseon.block.z`

***
### Item stop use

***
### Item stop use on

***
### Item use

***
### Item use on

***
### Lever action

***
### Player break block

***
### Player dimension change

***
### Player gamemode change

***
### Player place block

***
### Pressure plate push

***
### Tripwire trip

***
### Player spawn

***
### Projectile hit block

***
### Projectile hit entity

***
### Target block hit