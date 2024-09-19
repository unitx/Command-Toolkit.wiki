When using my new implantation of commands due to how the /scriptevent command works there are a few changes to selectors

First off instead of using @ you now need to use #, so for example @p[r=5] turns into #p[r=5].

A nice change is the new @n selector from the java edition of Minecraft was added, ex #n.

Lastly, a pile of new selectors was added along with all of the vanilla ones which can be seen below. 

***

### hasitem
hasitem now supports a lot of new agruments.<br />
**Syntax:** <br />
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
`bytecount=<int>` checks the items total dynamic property bite count<br />
`property=<string>` checks if an item has a dynamic property<br />
`name=<string>` checks an items name<br />
`lore=<boolean>`checks an items lore<br />
`quantity=<int>` checks number of items<br />
`candestroy=<object>` checks what canDestroy blocks that the item has<br />
`canplaceon=<object>` checks what canPlaceOn blocks that the item has<br />
<div>
<code>enchantment=&lt;object&gt;</code> checks what enchantments that an item has<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;type&gt;</code> type of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>level=&lt;level&gt;</code> level of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>maxlevel=&lt;int&gt;</code> checks what the max level of enchantment can be<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>ismaxlevel=&lt;boolean&gt;</code> checks if enchantment is the max level
</div>

***
### dimension
Checks if entity is in dimension<br />
**Syntax:** <br />
`dimension=<string>`
***
### nbt
Checks if entities nbt data<br />
**Syntax:** <br />
`nbt=<object>` <br />
&nbsp;&nbsp;&nbsp;&nbsp;<code>groundoffset=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>color=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>color2=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>scale=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>markvariant=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>variant=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>skinid=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>pushthrough=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>flyingspeed=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>frictionmodifier=&lt;int&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>onfire=&lt;int&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>id=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>nametag=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>totalxp=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>nextlevelxp=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>currentlevelxp=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>cdimension=&lt;string&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>flying=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>gliding=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>jumping=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>swimming=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sprinting=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sneaking=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>sleeping=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>onground=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>inwater=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>falling=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>climbing=&lt;boolean&gt;</code><br>

&nbsp;&nbsp;&nbsp;&nbsp;<code>inventory=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>selectedslot=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>additionalslotsperstrength=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>canbesiphonedfrom=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>containertype=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>private=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>restricttoowner=&lt;boolean&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>emptyslotscount=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>inventorysize=&lt;int&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>size=&lt;int&gt;</code><br>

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
