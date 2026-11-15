# ⌨️ Commands

The command tree below was checked against the **Fabric Guard 1.7.10** JAR, not copied from WorldGuard plugin documentation.

## Region commands (`/rg`)

| Command | Description |
| --- | --- |
| `/rg` | Display built-in region help. |
| `/rg define <id>` | Create a **cuboid** region from your current WorldEdit selection. |
| `/rg definepoly <id>` | Create a **polygonal** region from an applicable WorldEdit polygon selection. |
| `/rg remove <id>` | Delete the specified region. |
| `/rg info` | Show regions at your current position. |
| `/rg info <id>` | Show details for a named region. |
| `/rg list` | List regions in the current dimension. |
| `/rg list <id>` | Show the available flags and values for a region. |
| `/rg flag <id> <flag> <value>` | Set a flag value. |
| `/rg flag <id> <flag>` | **Clear** the flag in this 1.7.10 build; see warning below. |
| `/rg flag <id> -g <group> entry <allow\|deny>` | Set entry access for a region group. |
| `/rg flag <id> -g <group> exit <allow\|deny>` | Set exit access for a region group. |
| `/rg flag <id> all <allow\|deny>` | Apply state to all supported state flags; in game this requires confirmation. **Use cautiously.** |
| `/rg addowner <id> <player>` | Add an owner. |
| `/rg removeowner <id> <player>` | Remove an owner. |
| `/rg addmember <id> <player>` | Add a member. |
| `/rg removemember <id> <player>` | Remove a member. |
| `/rg setpriority <id> <integer>` | Change region priority. |
| `/rg setparent <id> <parent>` | Set a parent region. |
| `/rg setparent <id>` | Clear the existing parent region. |
| `/rg select` | Create a WorldEdit selection from the region at your location. |
| `/rg select <id>` | Select a named region in WorldEdit. |
| `/rg tp <id>` | Teleport to a region. |
| `/rg save` | Save region stores to disk. |
| `/rg reload` | Reload saved region data. |
| `/rg debug` | Show flag/region diagnostic information. |

## Utility commands

| Command | Description |
| --- | --- |
| `/fabricguard version` | Show Fabric Guard and Minecraft version information. |
| `/fabricguard reload` | Reload the mod's configuration and region data. |
| `/fabricguard debug` | Toggle debug output for the invoking player. |
| `/worldguard version` | Alias of `/fabricguard version`. |
| `/worldguard reload` | Alias of `/fabricguard reload`. |
| `/worldguard debug` | Alias of `/fabricguard debug`. |

## Important command behavior

### How to view a flag safely

Use:

```mcfunction
/rg list spawn
```

Although an unused `flagGet` method exists in the inspected binary, the **registered argument-only** command `/rg flag spawn pvp` points to the **clear** handler. Supplying no value is **not** a safe way to inspect a flag in 1.7.10.

### Bulk flag changes

```mcfunction
/rg flag spawn all deny
```

This can alter a large number of protections at once. The build includes an in-game confirmation step with a **10-second** window. Review the consequences and back up region data before using the command; avoid using it as an ordinary setup shortcut.

### In-game versus console

Utility and administrative commands are registered on the server. Commands that require a **player position** or a **WorldEdit player selection** (such as `/rg define`, `/rg info` with no ID, or `/rg select`) cannot be treated as console-equivalent in all situations. Use the console for actions that do not need player-only context.

## Related pages

[[Region-Management]] · [[Flags]] · [[Permissions]] · [[Entry-and-Exit]]
