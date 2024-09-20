When using my new implantation of commands due to how the /scriptevent command works there are a few changes to selectors. First off instead of using `@` you now need to use `#`, so for example `@p[r=5]` turns into `#p[r=5]`, the @n selector from java edition has been added, and lastly again due to issues with the Minecraft's ui when using more or less then statements in commands `..` you need to use 3 dots `...` But other than those changes we move onto the new/change selectors.

***

### hasitem
Hasitem now supports some highly requested features like names and enchantments on items, but before all of the new options here are a few changes which are also highly requested.<br />

* Hasitem can now detect empty slots by using `air` or `undefined` in the `item` field.<br />
* Hasitem now works without fields like `item` so now you can target item stacks that are not based on the item type.<br />
* The `location` property has lost several fields as scripts don't support them, now only supporting: `slot.armor.head`,`slot.armor.chest`,`slot.armor.legs`,`slot.armor.feet`,`slot.weapon.mainhand`,`slot.weapon.offhand`,`slot.hotbar`,`lot.inventory`,`slot.container`,`slot.cursor` but yes you did see that right the property now supports the inventory of the players cursor. 

Moving onto all of the old/new fields of hasitem selector.<br />
**Syntax:** <br />
`item=<string>` Checks the items id.<br />
`quantity=<int>` Checks the number of items.<br />
`location=<string>` Targets items in a specific container.<br />
`slot=<string>` Targets items in a specific slot.<br />
`name=<string>` checks an items name.<br /> 
`keepondeath=<boolean>` checks if an item has the keepOnDeath component.<br />
`stackable=<boolean>` checks if an item is stackable<br />
`maxamount=<int>` checks what the max item stack is for the item<br />
`lockmode=<string>` checks if an item as one of the lock modes <none slot inventory><br />
`stackswith=<string>` checks if item stacks with second item<br />
`tag=<string>` checks if item has tag<br />
`damage=<int>` checks the damage of the item<br />
`maxdamage=<int>` checks the max damage that the item can have<br />
`canalwayseat=<boolean>` checks if item can always be eaten<br />
`nutrition=<int>` checks the nutrition of the item<br />
`saturation=<int>` checks the saturation of the item<br />
`convertsto=<string>` checks what the item will become after being used<br />
`cooldowncategory=<string>` checks if item is in cooldown category<br />
`cooldownticks=<int>` checks the current cooldown ticks of the item<br />
`cooldownremaining=<int>` checks time remaining for items cooldown<br />
`bytecount=<int>` checks the item total dynamic property bite count<br />
`property=<string>` checks if an item has a dynamic property<br />
`lore=<boolean>`checks an items lore<br />
`candestroy=<object>` checks what canDestroy blocks that the item has<br />
`canplaceon=<object>` checks what canPlaceOn blocks that the item has
<div>
<code>enchantment=&lt;object&gt;</code> checks what enchantments that an item has<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;type&gt;</code> type of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>level=&lt;level&gt;</code> level of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>maxlevel=&lt;int&gt;</code> checks what the max level of enchantment can be<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>ismaxlevel=&lt;boolean&gt;</code> checks if enchantment is the max level
</div>

***

### nbt
This addon can check for a lot of data, most of this data is useless for most players but to be open-ended I decided to add all of them, but to not waste space instead of new selectors all of this data has been stuck in 1 selector which is listed below.<br />
**Syntax:** <br />
`nbt=<object>` <br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>groundoffset=&lt;int&gt;</code> Checks the ground offset of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>color=&lt;int&gt;</code> Checks the first color of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>color2=&lt;int&gt;</code> Checks second color of entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>scale=&lt;int&gt;</code> Checks the scale of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>markvariant=&lt;int&gt;</code> Checks the variant "markvariant" of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>variant=&lt;int&gt;</code> Checks the variant "variant" of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>skinid=&lt;int&gt;</code> Checks the variant "skinid" of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>pushthrough=&lt;int&gt;</code> Checks the push through of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>flyingspeed=&lt;int&gt;</code> Checks the flying speed of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>frictionmodifier=&lt;int&gt;</code> Checks the friction of an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>onfire=&lt;int&gt;</code> Checks the ticks of fire remaining when an entity is on fire.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>id=&lt;int&gt;</code> Checks the id of an entity<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>nametag=&lt;string&gt;</code> Checks nametag entity<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>totalxp=&lt;int&gt;</code> Checks the total amount of xp that the player has<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>nextlevelxp=&lt;int&gt;</code> Checks the total amount of xp that the player needs for the next level<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>currentlevelxp=&lt;int&gt;</code> Checks the total amount of xp that the player has at the current level<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>cdimension=&lt;string&gt;</code> Checks an entities dimension<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>flying=&lt;boolean&gt;</code> Checks an player is flying.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>gliding=&lt;boolean&gt;</code> Checks an player is gliding.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>jumping=&lt;boolean&gt;</code> Checks an player is jumping.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>swimming=&lt;boolean&gt;</code> Checks an entity swimming.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sprinting=&lt;boolean&gt;</code> Checks an player is sprinting.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sneaking=&lt;boolean&gt;</code> Checks an entity sneaking.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sleeping=&lt;boolean&gt;</code> Checks an entity sleeping.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>onground=&lt;boolean&gt;</code> Checks an entity is on the ground.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>inwater=&lt;boolean&gt;</code> Checks an entity is in water<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>falling=&lt;boolean&gt;</code> Checks an entity is falling.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>climbing=&lt;boolean&gt;</code> Checks an entity is climbing<br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>inventory=&lt;object&gt;</code> Checks inventory data about a entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>selectedslot=&lt;int&gt;</code> Checks the players current selected slot.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>additionalslotsperstrength=&lt;int&gt;</code> Checks how many inventory slots are added by strength.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>canbesiphonedfrom=&lt;boolean&gt;</code> Checks inventory can have items taken out of it.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>containertype=&lt;string&gt;</code> Checks the types of container.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>private=&lt;boolean&gt;</code> Checks if it's a private inventory.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>restricttoowner=&lt;boolean&gt;</code> Checks if an inventory is restricted to the owner of the inventory.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>emptyslotscount=&lt;int&gt;</code> Checks number of empty inventory slots.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>inventorysize=&lt;int&gt;</code> Checks the inventory size.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>size=&lt;int&gt;</code> Checks the size of a container.<br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>health=&lt;object&gt;</code>,<code>lavamovement=&lt;object&gt;</code>,<code>underwatermovement=&lt;object&gt;</code>,<code>movement=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>currentvalue=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>default=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>maxvalue=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>minvalue=&lt;int&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>projectile=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>airinertia=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>catchfireonhurt=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>critparticlesonprojectilehurt=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>destroyonprojectilehurt=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>gravity=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>hitentitysound=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>hitgroundsound=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>hitparticle=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>lightningstrikeonhit=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>liquidinertia=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>onfiretime=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>owner=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>shouldbounceonhit=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>stoponhit=&lt;boolean&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>healable=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>forceuse=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>feeditems=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>healamount=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>item=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>effect=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>amplifier=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>chance=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>duration=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>name=&lt;int&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>basemovement=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>amphibious=&lt;int&gt;</code>,<code>basic=&lt;int&gt;</code>,<code>fly=&lt;int&gt;</code>,<code>generic=&lt;int&gt;</code>,<code>hover=&lt;int&gt;</code>,<code>jump=&lt;int&gt;</code>,<code>skip=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>glide=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>turningspeed=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>startspeed=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>maxturn=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>sway=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>swayamplitude=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>swayfrequency=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>maxturn=&lt;int&gt;</code><br>

***
