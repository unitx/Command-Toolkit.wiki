## applyImpulse
Applies impulse to an entity in a specified impulse vector<br /><br />
**Syntax:**  `/scriptevent unitx:applyImpulse <strength: x y z>`
***

## applyKnockback
Applies impulse to an entity/player in a specified direction and impulse vector<br /><br />
**Syntax:**  `/scriptevent unitx:applyKnockback <direction: x z> <strength: x z>`
***

## extinguishFire
Extinguishes fire from an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:extinguishFire <useEffects: boolean>`
***

## removeEffect
Removes an effect from an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:removeEffect <effectType: string>`
***

## setOnFire
Sets an entity/player on fire<br /><br />
**Syntax:**  `/scriptevent unitx:setOnFire <seconds: number> <useEffects: boolean>`
***

## setRotation
Sets the rotation of an entity<br /><br />
**Syntax:**  `/scriptevent unitx:setRotation <rotation: x y>`
***

## teleport
Teleports an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:teleport <location: x z y>`<br /><br />
**Options:**<br />
checkForBlocks: boolean<br />
dimension: string<br />
facingLocation: [location: x z y]<br />
keepVelocity: boolean<br />
rotation: [rotation: x y]<br />
***

## addEffect
Adds an effect to a entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:addEffect <effectType: string> <duration: number>`<br /><br />
**Options:**<br />
amplifier: ticks<br />
showParticles: boolean<br />
***

## nameTag
Sets the nametag of an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:nameTag <nameTag: string>`
***

## isSneaking
Makes the entity/player sneek<br /><br />
**Syntax:**  `/scriptevent unitx:isSneaking <isSneaking: boolean>`
***

## playAnimation
Plays an animation on the entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:playAnimation <animationName: string>`*<br />
**Options:**<br />
blendOutTime: ticks<br />
controller: string<br />
players: target<br />
stopExpression: string<br />
***

## selectedSlotIndex
Changes the players selected hotbar slot<br /><br />
**Syntax:**  `/scriptevent unitx:selectedSlotIndex <selectedSlotIndex: number>`
***

## addExperience
Gives the player experience orbs<br /><br />
**Syntax:**  `/scriptevent unitx:addExperience <amount: number>`
***

## setSpawnPoint
Plays an animation on the entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:setSpawnPoint <location: x y z>`*<br /><br />
**Options:**<br />
dimension: string<br />
***

## startItemCooldown
Starts a item cooldown on the players held item<br /><br />
**Syntax:**  `/scriptevent unitx:startItemCooldown <tickDuration: ticks> <cooldownCategory: string>`
***

## createExplosion
Creatives an explsion at a location<br /><br />
**Syntax:**  `/scriptevent unitx:createExplosion <location: x y z> <radius: number>`*<br /><br />
**Options:**<br />
dimension: string<br />
allowUnderwater: boolean<br />
causesFire: boolean<br />
***

## spawnItem
Spawns an item at a location<br /><br />
**Syntax:**  `/scriptevent unitx:spawnItem <itemType: string> <location: x y z>`*<br /><br />
**Options:**<br />
dimension: string<br />
amount: number<br />
nameTag: string<br />
setLore: string<br />
lockMode: string<br />
keepOnDeath: boolean<br />
setDynamicProperty: [identifier: string, value: string/boolean/number]<br />
***

## itemStack
Changes items on the ground or in an inventory slot<br /><br />
**Syntax:**  `/scriptevent unitx:itemStack <slotType: string> <slotId: number>`<br /><br />
**Options:**<br />
amount: number<br />
nameTag: string<br />
setLore: string<br />
lockMode: string<br />
keepOnDeath: boolean<br />
setDynamicProperty: [identifier: string, value: string/boolean/number]<br />
clearDynamicProperties: boolean<br />
typeId: string<br />
startCooldown: boolean<br />
damage: number<br />
addEnchantment: [type: string, level: number]<br />
removeAllEnchantments: boolean<br />
removeEnchantment: string<br />
***
