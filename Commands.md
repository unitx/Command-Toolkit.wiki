# **Item/Inventory manipulation:**
Here is a list of commands you can use to manipulate the inventories of entity, containers, and items on the ground.
***
### selectedSlotIndex
Changes the player's selected hotbar slot<br />
**Syntax:**  `/scriptevent unitx:selectedSlotIndex <selectedSlotIndex: number>`<br /><br />
***
### startItemCooldown
Starts an item cooldown on the player's held item<br />
**Syntax:**  `/scriptevent unitx:startItemCooldown <tickDuration: ticks> <cooldownCategory: string>`<br /><br />
***
### spawnItem
Spawns an item at a location in the world<br />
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
### itemStack
Changes items on the ground or in an inventory slot<br />
**Syntax:**  
`/scriptevent unitx:itemStack entity <operationType: string> <slotType: string> <slotId: number> [options]`<br />
`/scriptevent unitx:itemStack block <operationType: string> <location: x y z> <slotId: number> [options]`<br /><br />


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
dimension: string<br />
***

### inventory
Does operations between slots in an inventory or between multiple inventorys<br />
**Syntax:**  
`/scriptevent unitx:inventory block <operationType: string> <location: x y z> <slotId: number> block <location: x y z> <slotId: number>`<br />
`/scriptevent unitx:inventory block <operationType: string> <location: x y z> <slotId: number> entity <slotType: string> <slotId: number>`<br />
`/scriptevent unitx:inventory entity <operationType: string> <slotType: string> <slotId: number> block <location: x y z> <slotId: number>`<br />
`/scriptevent unitx:inventory entity <operationType: string> <slotType: string> <slotId: number> entity <slotType: string> <slotId: number>`<br /><br />
***

# **Entity Actions:**
Here's a list of actions/properties for entities, note some actions are player or entity specific and properties will work on very few entities.
### addEffect
Adds an effect to an entity/player<br />
**Syntax:**  `/scriptevent unitx:addEffect <effectType: string> <duration: number>`<br /><br />
**Options:**<br />
amplifier: ticks<br />
showParticles: boolean<br />
***

### addExperience
Gives the player experience orbs<br />
**Syntax:**  `/scriptevent unitx:addExperience <amount: number>`<br /><br />
***

### applyImpulse
Applies impulse to an entity in a specified impulse vector<br />
**Syntax:**  `/scriptevent unitx:applyImpulse <strength: x y z>`<br /><br />
***

### applyKnockback
Applies impulse to an entity/player in a specified direction and impulse vector<br />
**Syntax:**  `/scriptevent unitx:applyKnockback <direction: x z> <strength: x z>`<br /><br />
***

### extinguishFire
Extinguishes fire from an entity/player<br />
**Syntax:**  `/scriptevent unitx:extinguishFire <useEffects: boolean>`<br /><br />
***

### isSneaking
Makes the entity/player sneak<br />
**Syntax:**  `/scriptevent unitx:isSneaking <isSneaking: boolean>`<br /><br />
***


### nameTag
Sets the nametag of an entity/player<br />
**Syntax:**  `/scriptevent unitx:nameTag <nameTag: string>`<br /><br />
***

### playAnimation
Plays an animation on the entity/player<br />
**Syntax:**  `/scriptevent unitx:playAnimation <animationName: string>`<br /><br />
**Options:**<br />
blendOutTime: ticks<br />
controller: string<br />
stopExpression: string<br />
***

### removeEffect
Removes an effect from an entity/player<br />
**Syntax:**  `/scriptevent unitx:removeEffect <effectType: string>`<br /><br />
***

### setOnFire
Sets an entity/player on fire<br />
**Syntax:**  `/scriptevent unitx:setOnFire <seconds: number> <useEffects: boolean>`<br /><br />
***

### setRotation
Sets the rotation of an entity<br />
**Syntax:**  `/scriptevent unitx:setRotation <rotation: x y>`<br /><br />
***

### setSpawnPoint
Sets the spawn point of an entity/player<br />
**Syntax:**  `/scriptevent unitx:setSpawnPoint <location: x y z>`<br /><br />
**Options:**<br />
dimension: string<br />
***

### teleport
Teleports an entity/player<br />
**Syntax:**  `/scriptevent unitx:teleport <location: x z y>`<br /><br />
**Options:**<br />
checkForBlocks: boolean<br />
dimension: string<br />
facingLocation: [location: x z y]<br />
keepVelocity: boolean<br />
rotation: [rotation: x y]<br />
***

### remove
Removes an entity from the world<br />
**Syntax:**  `/scriptevent unitx:remove`<br /><br />
***

### clearVelocity
Removes an entity veclocity<br />
**Syntax:**  `/scriptevent unitx:clearVelocity`<br /><br />
***

### attribute
Changes an entitys/players attribute<br />
**Syntax:**  `/scriptevent unitx:attribute <type: string> <action: string> <value: number>`<br /><br />
***

### color
Changes an entities color<br />
**Syntax:**  `/scriptevent unitx:color <value: number>`<br /><br />
***

### flyingSpeed
Changes an entities flying speed<br />
**Syntax:**  `/scriptevent unitx:flyingSpeed <value: number>`<br /><br />
***

### friction
Changes an entities friction<br />
**Syntax:**  `/scriptevent unitx:friction <value: number>`<br /><br />
***

### groundOffset
Changes an entities offset from the ground<br />
**Syntax:**  `/scriptevent unitx:groundOffset <value: number>`<br /><br />
***

### pushThrough
Changes an entities push through amount<br />
**Syntax:**  `/scriptevent unitx:pushThrough <value: number>`<br /><br />
***

### scale
Changes an entities scale<br />
**Syntax:**  `/scriptevent unitx:scale <value: number>`<br /><br />
***

### variant
Changes the different varients of an entity<br />
**Syntax:**  `/scriptevent unitx:variant <type: string> <value: number>`<br /><br />
***

### tameMount
Tames diffrent mount entitys<br />
**Syntax:**  `/scriptevent unitx:tameMount <showParticles: boolean>`<br /><br />
***

### projectile
Changes properties of a projectile or spawns in a new projectile <br />
**Syntax:**  `/scriptevent unitx:prjectile [junkWord] [options]`<br /><br />
**Options:**<br />
airInertia: number<br />
catchFireOnHurt: boolean<br />
critParticlesOnProjectileHurt: boolean<br />
destroyOnProjectileHurt: boolean<br />
gravity: number<br />
hitEntitySound: string<br />
hitGroundSound: string<br />
hitParticle: string<br />
lightningStrikeOnHit: boolean<br />
liquidInertia: number<br />
onFireTime: number<br />
shouldBounceOnHit: boolean<br />
stopOnHit: boolean<br />
shoot: [x: number, y: number, z: number, uncertainty: number]<br />
typeId: string<br />
location: [x: number, y: number, z: number]<br />
dimesnion: string<br />
***

# **World actions:**
These are actions that are directly related to the world and don't affect any entities directly.
***

### spawnParticle
Spawns a particle in the world with custom varibles<br />
**Syntax:**  `/scriptevent unitx:spawnParticle <particleName: string> <location: x y z> [options]`<br /><br />
**Options:**<br />
setColorRGB: [variableName: string, red: int, green: int, blue: int]<br />
setColorRGBA: [variableName: string, red: int, green: int, blue: int, alpha: int]<br />
setFloat: [variableName: string, value: number]<br />
setSpeedAndDirection: [x: number, y: number, z: number, speed: number]<br />
setVector3: [x: number, y: number, z: number]<br />
dimension: string<br />
***

### sign
Changes an existing signs properties<br />
**Syntax:**  `/scriptevent unitx:sign <location: x y z> [options]`<br /><br />
**Options:**<br />
setText: string<br />
setTextDyeColor: string<br />
setWaxed: boolean<br />
signSide: Int<br />
dimension: string<br />
***

### createExplosion
Creates an explosion at a location<br />
**Syntax:**  `/scriptevent unitx:createExplosion <location: x y z> <radius: number>`<br /><br />
**Options:**<br />
dimension: string<br />
allowUnderwater: boolean<br />
causesFire: boolean<br />
breaksBlocks: boolean<br />
***

# **Disabling Actions:**
These are actions that are triggered by entities/players, adding this tag to an entity disables the action like breaking a block.
    `effectAdd:cancel`<br />
    `explosion:cancel`<br />
    `itemUse:cancel`<br />
    `itemUseOn:cancel`<br />
    `playerBreakBlock:cancel`<br />
    `playerGameModeChange:cancel`<br />
***