Along with the addon being able to run vanilla commands the addon also has a pile of custom commands which are quite powerful. These commands use the same format as vanilla commands with the expectation of an extra property [options].

***
### attribute
This allows for changing many of an entity's attributes like name or health.<br />
**Syntax:** <br />
`/scriptevent unitx:attribute <selector> skinid <int>` Changes an entities skin property.<br /> 
`/scriptevent unitx:attribute <selector> markvariant <int>` Changes an entities mark variant property.<br /> 
`/scriptevent unitx:attribute <selector> scale <int>` Changes an entities scale property.<br /> 
`/scriptevent unitx:attribute <selector> pushthrough <int>` Changes an entities push through property.<br /> 
`/scriptevent unitx:attribute <selector> groundoffset <int>` Changes an entities ground offset property.<br /> 
`/scriptevent unitx:attribute <selector> friction <int>` Changes an entities friction property.<br /> 
`/scriptevent unitx:attribute <selector> flyingspeed <int>` Changes an entities flying speed property.<br />
`/scriptevent unitx:attribute <selector> color <int>` Changes an entities color property.<br /> 
`/scriptevent unitx:attribute <selector> nametag <string>` Changes an entities nametag property.<br /> 
<div>
<code>/scriptevent unitx:attribute &lt;selector&gt; health &lt;property&gt;</code> Changes an entities health propertys.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>resettodefaultvalue</code> Resets entities health to the default value.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>resettomaxvalue</code> Resets entities health to the max value.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>resettominvalue</code> Resets entities health to the min value.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>currentvalue &lt;value&gt;</code> Changes the entities health to a specified value.<br>
</div>

***
### velocity
This gives or removes velocity from entities.<br /> 
**Syntax:** <br />
`/scriptevent unitx:velocity <selector> impulse <Vector: x y z>` Applys an impulse to an entity, **This does not work on players**.<br /> 
`/scriptevent unitx:velocity <selector> knockback <Direction: x z> <Strength: x y>` Applys an knockback to an entity.<br /> 
`/scriptevent unitx:velocity <selector> clear` Clears the an velocity from an entity, **This does not work on players**.<br /> 

***
### kill
This acts like the normal kill command however instead of killing the entity it removes it so it leaves no drops, and there is no death animation.<br /> 
**Syntax:** <br />
`/scriptevent unitx:kill <selector>` Removes an entity from the world.<br /> 

***
### tamemount
This tames mountable entities.<br /> 
**Syntax:** <br />
`/scriptevent unitx:tamemount <selector> <showParticles: boolean>` Tames mountable entities.<br /> 

***
### effect
Gives an effect to an entity except using ticks instead of seconds for the effect length, this also fixes the showParticles true/false statement being flipped in the normal effect command.<br /> 
**Syntax:** <br />
`/scriptevent unitx:effect <selector> <type: string> <duration: ticks> <amplifier: int> <showParticles: boolean>` Gives an effect to an entity.<br /> 

***
### rotation
This changes an entity's rotation.<br /> 
**Syntax:** <br />
`/scriptevent unitx:rotation <selector> <rotation>` Changes entities rotation, **This does not work on players**.<br /> 

***
### explosion
Creates an explosion in the world.<br /> 
**Syntax:** <br />
<div>
<code>/scriptevent unitx:explosion &lt;location&gt; &lt;radius: int&gt; [options]</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>waterexplosion=&lt;boolean&gt;</code> Determines if explosion works under water.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>breaksblocks=&lt;boolean&gt;</code> Determines if explosion breaks blocks.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>causesfire=&lt;boolean&gt;</code> Determines if explosion causes fire<br>
</div>

***
### startcooldown
This starts a cooldown for a cooldown of items for a player.<br /> 
**Syntax:** <br />
`/scriptevent unitx:startcooldown <selector> <category: string> <duration: int>` **This only works on players**.<br />

***
### fire
This ignites an entity on fire or extinguish from entity fire<br /> 
**Syntax:** <br />
`/scriptevent unitx:fire <selector> extinguish <effects: boolean>`<br />  
`/scriptevent unitx:fire <selector> ignite <duration: int> <effects: boolean>`<br />  

***
### particle
Creates an particle in the world.<br /> 
**Syntax:** <br />
<div>
<code>/scriptevent unitx:particle &lt;name: string&gt; &lt;location&gt; [options]</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>rgb={object}</code> Determines the rgb color of a particle<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;colorVariable: string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>red=&lt;number: 0-1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>green=&lt;number: 0-1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>blue=&lt;number: 0-1&gt;</code><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>rgba={object}</code> Determines the rgba color of a particle<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;colorVariable: string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>red=&lt;number: 0-1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>green=&lt;number: 0-1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>blue=&lt;number: 0-1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>alpha=&lt;number: 0-1&gt;</code><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>float={object}</code> Determines the float of a particle<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;floatVariable: string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>value=&lt;number&gt;</code><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>direction={object}</code> Determines the direction of a particle<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;directionVariable: string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>x=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>y=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>z=&lt;number&gt;</code><br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>speeddirection={object}</code> Determines the speed and direction of a particle<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>variable=&lt;speedDirectionVariable: string&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>x=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>y=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>z=&lt;number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>speed=&lt;number&gt;</code><br>
</div>

***
### blocksign
Changes a signs data.<br /> 
**Syntax:** <br />
<div>
<code>/scriptevent unitx:blocksign &lt;location&gt; [options]</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>side=&lt;signSide: 0-1&gt;</code> Determines what side of the sign to edit.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>waxed=&lt;boolean&gt;</code> waxes/unwaxes the sign.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>color=&lt;textColor: 0-16&gt;</code> Changes the color of text on sign side<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>text=&lt;string&gt;</code> sets the text of the sign side.<br>
</div>

***
### projectile
Summons a projectile.<br /> 
**Syntax:** <br />
<div>
<code>/scriptevent unitx:projectile &lt;identifier: string&gt; &lt;location&gt; [options]</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>airinertia=&lt;int&gt;</code> Determines projectiles airinertia.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>liquidinertia=&lt;int&gt;</code> Determines projectiles liquidinertia.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>firelength=&lt;int&gt;</code> Determines for how long projectile lights entities on fire.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>critparticles=&lt;boolean&gt;</code> Determines projectiles produces critical particles.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>destroyable=&lt;boolean&gt;</code> Determines projectile gets destroyed when it hits an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>gravity=&lt;int&gt;</code> Determines the projectiles gravity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>hitentitysound=&lt;string&gt;</code> Determines what sound the projectile plays when it hits an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>hitgroundsound=&lt;string&gt;</code> Determines what sound the projectile plays when it hits the ground.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>hitparticle=&lt;string&gt;</code> Determines what particle the projectile plays when it hits.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>lightning=&lt;boolean&gt;</code> Determines if the projectile produces lightning when it hits an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>bounces=&lt;boolean&gt;</code> Determines if the projectile bounces off of entitys.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>stoponhit=&lt;boolean&gt;</code> Determines if the projectile stops moving when it hits an entity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>uncertainty=&lt;int&gt;</code> Determines the uncertainty of the projectile velocity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>velocity={object}</code> Determines the projectiles velocity.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>x=&lt;xVelocity: number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>y=&lt;yVelocity: number&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>z=&lt;zVelocity: number&gt;</code><br>
</div>

***
### item
This manipulates/creates items<br /> 
**Syntax:** <br />
`/scriptevent unitx:item give <entity/block> <selector/location> <itemIdentifier: string> [options]` Adds an item to the first empty slot of an inventory.<br>
`/scriptevent unitx:item replace <entity/block> <selector/location> <slot: string> <slotId: int> <itemIdentifier: string> [options]` Sets the item in a slot in an inventory.<br>
`/scriptevent unitx:item spawn <location> <itemIdentifier: string> [options]` Spawns an item in the world.<br>
`/scriptevent unitx:item modify <entity/block> <selector/location> <slot: string> <slotId: int> [options]` Modify existing items in an inventory.

**Options:**
<div>
&nbsp;&nbsp;&nbsp;&nbsp;<code>amount=&lt;int&gt;</code> Determines amount of items.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>keepondeath=&lt;boolean&gt;</code> Enables/disables keep on death on the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>lockmode=&lt;lockMode: none/slot/inventory&gt;</code> Determines lock mode of the item<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name=&lt;string&gt;</code> Determines items display name.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>clearproperties=&lt;true&gt;</code> Clears all dynamic properties from the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>candestroy={object}</code> Determines what can destroy properties that the item has.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;blockTypeId: string&gt;</code> The type of block<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>canplaceon={object}</code> Determines what can place on properties that the item has.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;blockTypeId: string&gt;</code> The type of block<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>setproperty={object}</code> Sets a dynamic property of the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>name=&lt;string&gt;</code> The name of the dynamic property<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>value=&lt;string/number/int/boolean&gt;</code> The value of the dynamic property<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>lore=&lt;string&gt;</code> Determines items lore.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>startcooldown=&lt;string&gt;</code> **NOT DONE YET**.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>damage=&lt;int&gt;</code> Determines items damage.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>removeallenchantments=&lt;true&gt;</code> Removes all enchantments from the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>removeenchantment={object}</code> Removes a enchantment from the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code> The type of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>enchantment={object}</code> Adds a enchantment from the item.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>type=&lt;string&gt;</code> The type of enchantment<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>level=&lt;int&gt;</code> The level of enchantment<br>
</div>  

***
### inventory
This manipulates an inventory of an entity/container or does operators between inventorys.<br /> 
**Syntax:** <br />
`/scriptevent unitx:inventory selectedslot entity <selector> <selectedSlotIndex: 0-8>` Changes the players selected slot, **This only works on players**.<br /> 
`/scriptevent unitx:inventory transfer <entity/block> <selector,location> <slot: string> <slotId: int> <entity/block> <selector,location> <slot: string>` Transfers an item from a slot to the first open slot.<br/> 
`/scriptevent unitx:inventory swap <entity/block> <selector,location> <slot: string> <slotId: int> <entity/block> <selector,location> <slot: string> <slotId: int>` Swaps items between 2 inventory slots.<br/> 
`/scriptevent unitx:inventory move <entity/block> <selector,location> <slot: string> <slotId: int> <entity/block> <selector,location> <slot: string> <slotId: int>` moves an item to a slot, replacing existing items.<br/> 
`/scriptevent unitx:inventory clear <entity/block> <selector,location>` clears an inventory of a bock or entity.<br/> 
`/scriptevent unitx:inventory copy <entity/block> <selector,location> <slot: string> <slotId: int> <entity/block> <selector,location> <slot: string> <slotId: int>` copys an item to a slot, replacing existing items.<br/> 
