# 📦 Installation

Fabric Guard 1.7.10 is a **server-side Fabric mod**. It depends on a compatible version of **WorldEdit for Fabric** and the **Fabric API**.

## Requirements

| Item | Requirement |
| --- | --- |
| Minecraft | **1.19–1.19.4**, **1.20–1.20.6**, or **1.21–1.21.11** (as listed in supplied 1.7.10 distributions) |
| Mod loader | Fabric; the supplied outer distribution JARs declare **Fabric Loader 0.19.5+** |
| Java | **Java 17+** for Minecraft 1.19.x and 1.20–1.20.4; **Java 21+** for 1.20.5–1.20.6 and 1.21.x |
| Required mods | Fabric API and WorldEdit for Fabric, versions compatible with your *exact* Minecraft release |
| Environment | Dedicated server |
| Optional | LuckPerms or PlayerRoles for granular permissions, as suggested by the JAR metadata |

> The public CurseForge page captured for research displayed an older file; use a matching **1.7.10** distribution when following this wiki. Check your exact Minecraft minor release before installing.

## Choose your JAR

| File | Minecraft versions |
| --- | --- |
| `fabricguard-1.7.10-mc1.19.X.jar` | 1.19, 1.19.1, 1.19.2, 1.19.3, 1.19.4 |
| `fabricguard-1.7.10-mc1.20.X.jar` | 1.20, 1.20.1, 1.20.2, 1.20.3, 1.20.4, 1.20.5, 1.20.6 |
| `fabricguard-1.7.10-mc1.21.X.jar` | 1.21 through 1.21.11 |

The uploaded packages contain multiple version-specific implementation JARs under `META-INF/jars/`. **Install only one** Fabric Guard distribution corresponding to the server's Minecraft version; do not put all three family packages in `mods/`.

## Steps

1. Stop the server and make a backup.
2. Ensure the server uses the correct Fabric Loader and Java runtime.
3. Download Fabric API and WorldEdit for **the same Minecraft version**.
4. Place those dependency JARs and the matching Fabric Guard distribution JAR in the server's `mods/` folder.
5. Start the dedicated server and check the log for dependency or mixin errors.
6. In game, run `/rg` to see the help menu. You can also run `/fabricguard version` or `/worldguard version` to check the loaded mod version.
7. Continue to [[Getting-Started]].

## Server-only installation

The supplied `fabric.mod.json` files set the environment to `server`. Ordinary players do not need to install Fabric Guard on their clients just to join a server using it.

## If the server will not start

- Read the **first** Fabric Loader error rather than only the last stack trace.
- Confirm the exact Minecraft minor version matches a listed version.
- Ensure WorldEdit is a **Fabric** build, not a Bukkit or Paper plugin.
- Check Java (especially **1.20.5+**, which needs Java 21+).
- Verify that the Fabric API is installed and that no extra incompatible WorldGuard or region-protection mod is conflicting.

See [[Troubleshooting]].
