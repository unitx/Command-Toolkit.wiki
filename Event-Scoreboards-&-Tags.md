Along with this addon featuring powerful selectors this addon also features two ways to detect/track data. These two methods are the new unitx:datastore command and unitx:scoreboard and unitx:tag commands. On minecraft java edition along with dummy scoreboards, other types of scoreboards exist like health, so my addon adds the same concept to tags/scoreboards. 

Scripts in addon on bedrock edition have something called events which trigger when certain actions are done like breaking a block, using my custom tag/scoreboard commands you can set up tags or scoreboards that track values when these actions are completed, these trackers come in 2-3 main part. 

The first part of triggers, which include the name of "source" in the trigger name or are names like entityhurt.damagesource.damagingentity, when setup as a tag these will add the id to the entity when the action is triggered, for example when placing a block with the tag tracker of "placeblock" the entity or source of the event will get the tag "placeblock". Something similar happens to the scoreboard tracker, however, instead of a set value the entity or source of the event will have 1 score for each activation added to their score on the scoreboard. 

For the second part of triggers, when these are triggered all of the entity tags which include the <id> will be removed and 1 new tag formed as <id>:<value> will be added to the entity which will give the entity the most up-to-date tag with the value from the event. Scoreboard triggers also do the same thing instead of adding 1 to the entity's value the entity's value is set directly trigger value, with one expectation many things ingame return strings for example gamemodes return something like "adventure" so for scoreboard values these strings are converted from descending order from the Microsoft docs into numbers so "adventure" would turn into 0 on the scoreboard. The other thing to note is scoreboards only accept integers so all decimal numbers are rounded down, so that's one use for tags along with strings that cannot be converted into a number like ids of blocks. 

***
### Button push
`buttonpush.source`<br />
`buttonpush.block.x`<br />
`buttonpush.block.y`<br />
`buttonpush.block.z`<br />

***
### Effect add

***
### Entity die

***
### Entity health changed

***
### Entity hit block

***
### Entity hit entity

***
### Entity hurt

***
### Entity load

***
### Entity spawn

***
### Item complete use

***
### Item release use

***
### Item start use

***
### Item start use on

***
### Item stop use

***
### Item stop use on

***
### Item use

***
### Effect add

***
### Effect add