**Options** is my equivalent to Minecraft java's nbt data, just in a more understandable format. The format that **options** follow is the same format as selectors where you use names of properties, equal signs, and the values of the properties `[name=unitx]`, and more complex command users know that you can have nested data like in hasitem `[hasitem={item=diamond}]` all of these ideas apply to options, this system is how you add hidden data to your command, so let's look at an example. Using `scriptevent unitx:item modify entity #p slot.weapon.mainhand 0 [name=newname,lore=customlore]` allows you to add lore and a name to whatever item you are currently holding. Note this is **not** nbt data<link>, anyway listed below is a list of different types of **options** you can also find where they can be used <link>.

***
### [fireOptions]
`effects=<boolean>`
</div>

***
### [tameMountOptions]
`particles=<boolean>`

***
### [projectileOptions]
`air_inertia=<number>`<br />
`fire=<boolean>`<br />
`crit_particle=<string>`<br />
`destructible=<boolean>`<br />
`gravity=<number>`<br />
`entity_hit_sound=<string>`<br />
`ground_hit_sound=<string>`<br />
`hit_particle=<string>`<br />
`lightning=<boolean>`<br />
`liquid_inertia=<number>`<br />
`fire_time=<number>`<br />
`bounces=<boolean>`<br />
`collision=<boolean>`<br />
`velocity=<vector>`<br />
`uncertainty=<number>`<br />
<code>velocity=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>x=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>y=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>z=&lt;number&gt;</code><br>

***
### [signOptions]
`text=<string>`<br>
`color=<int>`<br>
`waxed=<boolean>`<br>
`side=<int>`<br>

***
### [recordOptions]
`play=<boolean>`<br>

***
### [explosionOptions]
`underwater=<boolean>`<br>
`destruction=<boolean>`<br>
`fire=<boolean>`<br>

***
### [fluidContainerOptions]
`filllevel=<int>`<br>
`adddye=<string>`<br>
`fluid=<int>`<br>
`potion=<string>`<br>
<code>color=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>red=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>green=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>blue=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>alpha=&lt;number&gt;</code><br>

***
### [particleOptions]
`spread=<gaussian/normal>`<br>
<code>color=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>red=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>green=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>blue=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>alpha=&lt;number&gt;</code><br>
<code>float=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>value=&lt;number&gt;</code><br>
<code>velocity=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>x=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>y=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>z=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>speed=&lt;number&gt;</code><br>

***
### [itemOptions]
`amount=<int>`<br>
`keepondeath=<boolean>`<br>
`name=<string>`<br>
`lore=<string>`<br>
`damage=<int>`<br>
`removeallenchantments=<boolean>`<br>
`startcooldown=<boolean>`<br>
`cleardynamicproperties=<boolean>`<br>
`lockmode=<none/slot/inventory>`<br>
<code>dynamicproperty=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>id=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>value=&lt;any&gt;</code><br>
<code>enchantment=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>level=&lt;any&gt;</code><br>
<code>removeenchantment=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code><br>
<code>canplaceon=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code><br>
<code>candestory=&lt;object&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code><br>

