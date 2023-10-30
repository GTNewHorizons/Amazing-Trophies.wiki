Condition Handlers define *when* an achievement or a trophy is awarded. These handlers are available by default:

### `achievement`
Triggers when the player gains the specified achievement.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.AchievementEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/AchievementEvent.java).*

#### Properties
|Name|Type|Format|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|id|String|Stat ID|*Required*|Stat ID for vanilla achievements is `achievement.` followed by its resource location. You can see a list of all achievements [here](https://minecraft.wiki/w/Achievement/Java_Edition).|


### `attack.entity`
Triggers when the player attacks an living entity.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingAttackEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingAttackEvent.java).*

#### Properties
Any combination of these properties is allowed.
|Name|Type|Format|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|damage|float||0.0|Raw damage, before accounting for invulnerability, resistance, armour, etc.|
|damageType|String array|Damage type|[]|Vanilla damage types are: `inFire`, `onFire`, `lava`, `inWall`, `drown`, `starve`, `cactus`, `fall`, `outOfWorld`, `generic`, `magic`, `wither`, `anvil`, `fallingBlock`.|
|isDamageTypesAllowList|boolean||false|true = allow list, false = deny list|
|entities|String array|entity name or fully qualified class name|[]|Combining entity names and classes is allowed.|
|isEntitiesAllowList|boolean||false|true = allow list, false = deny list|


### `attack.entity`
Triggers when a living entity attacks the player.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingAttackEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingAttackEvent.java).*

#### Properties
*See `attack.entity`.*


### `block.break`
Triggers when the player breaks the specified block.
<br />*Implementation note: Listens to [`net.minecraftforge.event.world.BlockEvent$BreakEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/world/BlockEvent.java#L67-L120).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|block|String|registry name|*Required*|`minecraft:` can be omitted.|
|meta|int|0 - 32767|32767|32767 is the wildcard value. If it's specified, all variants of the block are accepted.|


### `block.place`
Triggers when the player places the specified block.
<br />*Implementation note: Listens to [`net.minecraftforge.event.world.BlockEvent$PlaceEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/world/BlockEvent.java#L122-L148).*

#### Properties
*See `block.break`.*


### `block.interact`
Triggers when the player interacts with the specified block.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerInteractEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerInteractEvent.java).*

#### Properties
*See `block.break`.*