This plugin has a comprehensive API for getting along with developers! There are two (2) classes in which you should become used to for managing custom arrow trail effects.

---
### ArrowTrailEvent
| Method        | Description |
| ------------- |:-------------:|
| ArrowTrailEvent#getShooter()      | Returns the Arrow's shooter (always a Player) |
| ArrowTrailEvent#getArrow()      | Returns the Arrow      |
| ArrowTrailEvent#getEffect() | Returns the bukkit Particle (can be null) applied to this Arrow      |
| ArrowTrailEvent#setEffect(org.bukkit.Particle) | Sets the bukkit Particle for this Arrow (will be applied if the event is not cancelled)      |
| ArrowTrailEvent#isCancelled() | Returns true if the event is cancelled      |
| ArrowTrailEvent#setCancelled(boolean) | Sets whether the event is cancelled or not      |

#### This class is a cancel-able Bukkit event which is triggered _every_ time a player shoots an arrow. You are able to modify the effect (or add an effect) to the arrow.

---
### ArrowTrailManager
| Method        | Description |
| ------------- |:-------------:|
| ArrowTrailManager#getArrowTrail(UUID)      | Returns the enabled Arrow Trail effect, if any, returns null if not found |
| ArrowTrailManager#setArrowTrail(UUID, org.bukkit.Particle)      | Sets the enabled Arrow Trail effect for a player      |
| ArrowTrailManager#hasPermission(UUID, org.bukkit.Particle) | Returns true if the online player has permission to enable the specified Arrow Trail effect.      |
| ArrowTrailManager#reloadDataFile() | Reloads the data.yml file      |

#### This class can be accessed through `CustomArrowTrails.getPlugin(CustomArrowTrails.class).getArrowTrailManager();`
---

Also note that Bukkit effects can be enabled/disabled through the `CustomArrowTrails#getArrowTrailEffects();` List.