Condition Handlers define *when* an achievement or a trophy is awarded. Custom Condition Handlers can be added by calling `AmazingTrophiesAPI::registerConditionHandler` during the preInit phase of your mod. These handlers are available by default:

### `achievement`
Triggers when the player gains the specified achievement.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.AchievementEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/AchievementEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|id|String|Stat ID|*Required*|Stat ID for vanilla achievements is `achievement.` followed by its resource location. You can see a list of all achievements [here](https://minecraft.wiki/w/Achievement/Java_Edition).|


### `attack.entity`
Triggers when the player attacks an living entity.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingAttackEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingAttackEvent.java).*

#### Properties
Any combination of these properties is allowed.
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|damage|float||0.0|Minimum raw damage, before accounting for invulnerability, resistance, armour, etc.|
|damageType|String array|Damage type|[]|Vanilla damage types are: `inFire`, `onFire`, `lava`, `inWall`, `drown`, `starve`, `cactus`, `fall`, `outOfWorld`, `generic`, `magic`, `wither`, `anvil`, `fallingBlock`.|
|isDamageTypesAllowList|boolean||false|true = allow list, false = deny list|
|entities|String array|entity name or fully qualified class name|[]|Combining entity names and classes is allowed.|
|isEntitiesAllowList|boolean||false|true = allow list, false = deny list|


### `attack.player`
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


### `block.interact`
Triggers when the player interacts with the specified block.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerInteractEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerInteractEvent.java).*

#### Properties
*See `block.break`.*


### `block.place`
Triggers when the player places the specified block.
<br />*Implementation note: Listens to [`net.minecraftforge.event.world.BlockEvent$PlaceEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/world/BlockEvent.java#L122-L148).*

#### Properties
*See `block.break`.*


### `container.open`
Triggers when the player opens the specified container.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerOpenContainerEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerOpenContainerEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|containers|String array|fully qualified class name|*Required*||


### `death`
Triggers when the player dies.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingDeathEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingDeathEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|sources|String array|Damage type|[]|Vanilla damage types are: `inFire`, `onFire`, `lava`, `inWall`, `drown`, `starve`, `cactus`, `fall`, `outOfWorld`, `generic`, `magic`, `wither`, `anvil`, `fallingBlock`.|
|isSourcesAllowList|boolean||false|true = allow list, false = deny list|


### `dimension.join`
Triggers when the player enters the specified dimension.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.EntityJoinWorldEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/EntityJoinWorldEvent.java).*

#### Properties
Either `id` or `provider` must be specified.
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|id|int||||
|provider|String|fully qualified class name|||


### `enderpearl`
Triggers when the player throws an enderpearl the specified distance.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.EnderTeleportEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/EnderTeleportEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|distance|double|||Minimum distance the enderpearl is thrown|


### `explosion`
Triggers when the player causes an explosion.
<br />*Implementation note: Listens to [`net.minecraftforge.event.world.ExplosionEvent$Detonate`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/world/ExplosionEvent.java#L48-L75).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|size|float||0.0|Minimum explosion size|


### `fall`
Triggers when the player falls down.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingFallEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingFallEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|distance|float||0.0|Minimum fall distance|


### `heal`
Triggers when the player regains health points.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingHealEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingHealEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|amount|float||0.0|Minimum amount of restored health points|


### `interact.entity`
Triggers when the player interacts with an entity.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.EntityInteractEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/EntityInteractEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|targets|String array|entity name or fully qualified class name|[]|Combining entity names and classes is allowed.|


### `item.craft`
Triggers when the player crafts the specified item.
<br />*Implementation note: Listens to [`cpw.mods.fml.common.gameevent.PlayerEvent$ItemCraftedEvent`](https://github.com/MinecraftForge/FML/blob/1.7.10/src/main/java/cpw/mods/fml/common/gameevent/PlayerEvent.java#L25-L34).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|item|String|registry name|*Required*|`minecraft:` can be omitted.|
|meta|int|0 - 32767|32767|32767 is the wildcard value. If it's specified, all variants of the block are accepted.|
|nbt|String|[SNBT](https://minecraft.wiki/w/NBT_format#SNBT_format) compound|null||


### `item.drop`
Triggers when the player crafts the specified item.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.item.ItemTossEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/item/ItemTossEvent.java).*

#### Properties
*See `item.craft`.*


### `item.pickup`
Triggers when the player picks up the specified item.
<br />*Implementation note: Listens to [`cpw.mods.fml.common.gameevent.PlayerEvent$ItemPickupEvent`](https://github.com/MinecraftForge/FML/blob/1.7.10/src/main/java/cpw/mods/fml/common/gameevent/PlayerEvent.java#L16-L23).*

#### Properties
*See `item.craft`.*


### `item.smelt`
Triggers when the player crafts the specified item.
<br />*Implementation note: Listens to [`cpw.mods.fml.common.gameevent.PlayerEvent$ItemSmeltedEvent`](https://github.com/MinecraftForge/FML/blob/1.7.10/src/main/java/cpw/mods/fml/common/gameevent/PlayerEvent.java#L35-L42).*

#### Properties
*See `item.craft`.*


### `item.use.start`
Triggers when the player starts using the specified item.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerUseItemEvent$Start`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerUseItemEvent.java#L19-L37).*

#### Properties
*See `item.craft`.*


### `item.use.stop`
Triggers when the player stops using the specified item before the use duration timed out (e.g. stop eating an Apple half way through).
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerUseItemEvent$Stop`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerUseItemEvent.java#L54-L73).*

#### Properties
*See `item.craft`.*


### `item.use.finish`
Triggers when the player finishes using the specified item.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerUseItemEvent$Finish`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerUseItemEvent.java#L75-L93).*

#### Properties
*See `item.craft`.*


### `kill`
Triggers when the player kills a living entity.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.living.LivingDeathEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/living/LivingDeathEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|targets|String array|entity name or fully qualified class name|[]|Combining entity names and classes is allowed.|
|isTargetsAllowList|boolean||false|true = allow list, false = deny list|


### `lightning`
Triggers when the player is struck by lightning.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.EntityStruckByLightningEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/EntityStruckByLightningEvent.java).*


### `xp`
Triggers when the player absorbs the specified amount of experience points via a single XP orb.
<br />*Implementation note: Listens to [`net.minecraftforge.event.entity.player.PlayerPickupXpEvent`](https://github.com/MinecraftForge/MinecraftForge/blob/1.7.10/src/main/java/net/minecraftforge/event/entity/player/PlayerPickupXpEvent.java).*

#### Properties
|Name|Type|Format/Range|Default|Notes|
|:---:|:---:|:---:|:---:|:---|
|amount|float||0.0|Minimum amount of absorbed experience points|