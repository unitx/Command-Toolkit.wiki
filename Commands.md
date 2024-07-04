## addEffect
Adds an effect to an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:addEffect <effectType: string> <duration: number>`<br /><br />
**Options:**<br />
amplifier: ticks<br />
showParticles: boolean<br />
***

## addExperience
Gives the player experience orbs<br /><br />
**Syntax:**  `/scriptevent unitx:addExperience <amount: number>`<br /><br />
***

## applyImpulse
Applies impulse to an entity in a specified impulse vector<br /><br />
**Syntax:**  `/scriptevent unitx:applyImpulse <strength: x y z>`<br /><br />
***

## applyKnockback
Applies impulse to an entity/player in a specified direction and impulse vector<br /><br />
**Syntax:**  `/scriptevent unitx:applyKnockback <direction: x z> <strength: x z>`<br /><br />
***

## createExplosion
Creates an explosion at a location<br /><br />
**Syntax:**  `/scriptevent unitx:createExplosion <location: x y z> <radius: number>`<br /><br />
**Options:**<br />
dimension: string<br />
allowUnderwater: boolean<br />
causesFire: boolean<br />
***

## extinguishFire
Extinguishes fire from an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:extinguishFire <useEffects: boolean>`<br /><br />
***

## isSneaking
Makes the entity/player sneak<br /><br />
**Syntax:**  `/scriptevent unitx:isSneaking <isSneaking: boolean>`<br /><br />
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

## nameTag
Sets the nametag of an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:nameTag <nameTag: string>`<br /><br />
***

## playAnimation
Plays an animation on the entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:playAnimation <animationName: string>`<br /><br />
**Options:**<br />
blendOutTime: ticks<br />
controller: string<br />
players: target<br />
stopExpression: string<br />
***

## removeEffect
Removes an effect from an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:removeEffect <effectType: string>`<br /><br />
***

## selectedSlotIndex
Changes the player's selected hotbar slot<br /><br />
**Syntax:**  `/scriptevent unitx:selectedSlotIndex <selectedSlotIndex: number>`<br /><br />
***

## setOnFire
Sets an entity/player on fire<br /><br />
**Syntax:**  `/scriptevent unitx:setOnFire <seconds: number> <useEffects: boolean>`<br /><br />
***

## setRotation
Sets the rotation of an entity<br /><br />
**Syntax:**  `/scriptevent unitx:setRotation <rotation: x y>`<br /><br />
***

## setSpawnPoint
Sets the spawn point of an entity/player<br /><br />
**Syntax:**  `/scriptevent unitx:setSpawnPoint <location: x y z>`<br /><br />
**Options:**<br />
dimension: string<br />
***

## spawnItem
Spawns an item at a location<br /><br />
**Syntax:**  `/scriptevent unitx:spawnItem <itemType: string> <location: x y z>`<br /><br />
**Options:**<br />
dimension: string<br />
amount: number<br />
nameTag: string<br />
setLore: string<br />
lockMode: string<br />
keepOnDeath: boolean<br />
setDynamicProperty: [identifier: string, value: string/boolean/number]<br />
***

## startItemCooldown
Starts an item cooldown on the player's held item<br /><br />
**Syntax:**  `/scriptevent unitx:startItemCooldown <tickDuration: ticks> <cooldownCategory: string>`<br /><br />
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

### Item/Inventory manipulation
