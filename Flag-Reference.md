# 📖 Complete Flag Reference (Fabric Guard 1.7.10)

This reference lists **all 92 flag names registered in the supplied Fabric Guard 1.7.10 JARs**. The registry was checked in representative Minecraft 1.19.x, 1.20.x and 1.21.x implementations; the 92 names matched.

> The descriptions explain the intent of each flag. Some enforcement details depend on the Minecraft version, event source, membership, priority, and other flags. **Test behavior on your server.** `State` flags generally accept `allow`/`deny`.

## Quick syntax

```mcfunction
/rg flag <region> <flag> <value>
/rg list <region>
```

**Warning:** `/rg flag <region> <flag>` without a value **clears** the flag in the inspected 1.7.10 command registration. Read with `/rg list <region>`.

## Build and interaction

| Flag | Type | Purpose |
| --- | --- | --- |
| `passthrough` | State | Change how this region participates in build/protection handling. |
| `build` | State | Build-related permission state. |
| `block-break` | State | Allow or deny breaking blocks. |
| `block-place` | State | Allow or deny placing blocks. |
| `use` | State | Control use of blocks or items. |
| `interact` | State | Control interactions with the world. |
| `ride` | State | Control entering or riding vehicles/entities. |
| `vehicle-place` | State | Control placement of vehicles. |
| `lighter` | State | Control fire-starting interactions. |
| `block-trampling` | State | Control trampling actions. |
| `item-frame-rotation` | State | Control rotating items in frames. |
| `firework-damage` | State | Control firework-related damage. |
| `use-anvil` | State | Control anvil usage. |
| `use-dripleaf` | State | Control dripleaf interactions. |
| `chest-access` | State | Control opening/interacting with containers. |
| `sleep` | State | Control sleeping interactions. |
| `respawn-anchors` | State | Control respawn-anchor interactions. |
| `item-frame-destroy` | State | Control destruction of item frames. |
| `vehicle-destroy` | State | Control destruction of vehicles. |
| `worldedit` | State | Control WorldEdit edits in protected areas. |

## Combat and player conditions

| Flag | Type | Purpose |
| --- | --- | --- |
| `damage-animals` | State | Control damage to animals. |
| `pvp` | State | Control player-versus-player combat. |
| `item-drop` | State | Control item dropping. |
| `invincible` | State | Toggle region invincibility policy. |
| `fall-damage` | State | Control fall damage. |
| `item-pickup` | State | Control pickup of items. |
| `natural-health-regen` | State | Control natural player health regeneration. |
| `natural-hunger-drain` | State | Control natural hunger depletion. |
| `exp-drops` | State | Control experience-orb drops. |
| `potion-splash` | State | Control splash/area potion effects. |
| `game-mode` | Integer | Integer-valued game-mode setting; verify mappings on the target version. |

## Mobs, explosions, fire and physics

| Flag | Type | Purpose |
| --- | --- | --- |
| `mob-spawning` | State | Control mob spawning. |
| `creeper-explosion` | State | Control creeper explosions. |
| `other-explosion` | State | Control explosions not handled by the creeper flag. |
| `fire-spread` | State | Control spreading fire. |
| `lava-fire` | State | Control lava-caused fire. |
| `lightning` | State | Control lightning effects. |
| `water-flow` | State | Control flowing water. |
| `lava-flow` | State | Control flowing lava. |
| `pistons` | State | Control piston movement. |
| `tnt` | State | Control TNT interactions/explosions. |
| `enderman-grief` | State | Control Endermen moving blocks. |
| `enderdragon-block-damage` | State | Control block damage from the Ender Dragon. |
| `ghast-fireball` | State | Control ghast fireball effects. |

## Growth and natural changes

| Flag | Type | Purpose |
| --- | --- | --- |
| `grass-growth` | State | Control grass growth/spread. |
| `mushroom-growth` | State | Control mushroom growth. |
| `leaf-decay` | State | Control leaf decay. |
| `rock-growth` | State | Control rock/cave growth effects. |
| `sculk-growth` | State | Control sculk-related growth. |
| `crop-growth` | State | Control crop growth. |
| `coral-fade` | State | Control coral fading/death. |
| `copper-fade` | State | Control copper oxidation changes. |
| `mycelium-spread` | State | Control mycelium spread. |
| `vine-growth` | State | Control vine growth. |
| `snow-fall` | State | Control snow accumulation. |
| `snow-melt` | State | Control snow melting. |
| `ice-form` | State | Control ice forming. |
| `ice-melt` | State | Control ice melting. |
| `frosted-ice-form` | State | Control formation of frosted ice. |
| `frosted-ice-melt` | State | Control melting of frosted ice. |
| `soil-dry` | State | Control farmland soil drying. |

## Movement, access and messages

| Flag | Type | Purpose |
| --- | --- | --- |
| `entry` | State | Allow or deny entry to a region. |
| `exit` | State | Allow or deny exit from a region. |
| `exit-via-teleport` | State | Control teleport-based exiting. |
| `exit-override` | Boolean | Boolean option influencing exit handling. |
| `notify-enter` | Boolean | Boolean option for entry notifications. |
| `notify-leave` | Boolean | Boolean option for exit notifications. |
| `entry-deny-message` | Text | Message shown when region entry is denied. |
| `exit-deny-message` | Text | Message shown when region exit is denied. |
| `entry-group` | Group | Specify which region membership group entry applies to. |
| `exit-group` | Group | Specify which region membership group exit applies to. |
| `greeting` | Text | Text displayed on region entry. |
| `farewell` | Text | Text displayed on region exit. |
| `greeting-title` | Text | Title text on region entry. |
| `farewell-title` | Text | Title text on region exit. |
| `deny-message` | Text | General protection denial message. |
| `portals` | State | Control portal interactions/travel. |
| `location-teleport` | State | Control location-based teleportation. |

## Chat, commands and environment

| Flag | Type | Purpose |
| --- | --- | --- |
| `send-chat` | State | Control a player sending chat. |
| `receive-chat` | State | Control a player receiving chat. |
| `blocked-cmds` | Command set | Comma-separated blocked command prefixes. |
| `allowed-cmds` | Command set | Comma-separated allowed command prefixes. |
| `time-lock` | Time lock | Set a local time lock using integer ticks. |
| `weather-lock` | Weather lock | Lock local weather using clear or rain. |

## Healing and feeding

| Flag | Type | Purpose |
| --- | --- | --- |
| `heal-delay` | Integer | Interval for region healing behavior. |
| `heal-amount` | Integer | Health amount used in healing behavior. |
| `feed-delay` | Integer | Interval for region feeding behavior. |
| `feed-amount` | Integer | Food amount used in feeding behavior. |
| `heal-min-health` | Integer | Lower health threshold in healing logic. |
| `heal-max-health` | Integer | Upper health threshold in healing logic. |
| `feed-min-hunger` | Integer | Lower hunger threshold in feeding logic. |
| `feed-max-hunger` | Integer | Upper hunger threshold in feeding logic. |

## Special value formats

| Flag(s) | Values / pattern |
| --- | --- |
| Most **State** flags | `allow`, `deny` |
| `notify-enter`, `notify-leave`, `exit-override` | `true` / `false` (also yes/no or on/off) |
| `entry-group`, `exit-group` | `all`, `members`, `owners`, `nonmembers`, `nonowners` |
| `blocked-cmds`, `allowed-cmds` | Comma-separated command prefixes, e.g. `/home, /spawn` |
| `time-lock` | Integer ticks; optional leading `+` or `-` |
| `weather-lock` | `clear`, `rain` |
| Healing, feeding, `game-mode` | Integers |
| Greeting, farewell and denial messages | Text |

**For entry/exit groups:** use the registered special syntax `/rg flag <region> -g <group> entry|exit <allow|deny>`; see [[Entry-and-Exit]].

## Notes

- An **unset** flag is not automatically a denial. Several flags have implementation defaults.
- `passthrough`, `build`, `entry`, `exit`, and `worldedit` deserve separate testing due to membership and overlap rules.
- Do not treat this registry as an exact one-to-one claim of full Bukkit WorldGuard feature parity.

See [[Flags]] and [[Examples]].
