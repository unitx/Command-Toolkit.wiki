I have used as much as possible of the vanilla syntax, however, Minecraft bedrock text ui has built-in limitations which I am unable to bypass, so as a solution, these are the changes that make syntax work.

***
### Selectors
`@` for selectors has changed to `#`<br />

***
### More/less then statements 
`..` for more or less then statements in selectors has changed to `...`<br />

***
### Line indents
The syntax also supports line indents in things like changing an entity's name to allow for multiple lines of code which is done using `\n`<br />

***
### Variables
I have tried to use as much vanilla syntax as possible however one of the huge limitations that commands have is variable support, I felt that it was necessary so I added my own system while keeping a vanilla theme. Placing one of these arguments in place of a value like a string or a number will make the addon retrieve the data from the entity and use it in place.<br /><br />
`score(scoreboardName)` will get the player's score from a scoreboard name `scoreboardName`<br />
`tag(tagIdentifier)` will use the first tag that matches the identifier, removing the identifier part. For example using `tag(test)` when the player has the tag `test:99` will use the value of `99` in the command.<br />