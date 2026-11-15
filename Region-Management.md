# 🗺️ Region Management

Fabric Guard stores regions separately for each server world/dimension, and provides three region shapes:

| Type | Description | How to create |
| --- | --- | --- |
| **Cuboid** | Two opposite corners form a rectangular 3D volume. | `/rg define <id>` |
| **Polygonal** | A 2D polygonal outline with a minimum and maximum Y. | `/rg definepoly <id>` |
| **Global** | Special region covering the entire dimension. | Automatic `__global__`, or `/rg define __global__` |

## Create a cuboid

1. Make a cuboid WorldEdit selection.
2. Run `/rg define market`.
3. Use `/rg info market` to inspect the region.
4. Configure flags with `/rg flag market <flag> <value>`.

```mcfunction
/rg define market
/rg info market
/rg list market
```

The player who creates a normal cuboid region is added to its owners in the inspected implementation.

## Create a polygonal region

Make an applicable WorldEdit polygonal selection (using a compatible selection mode) and execute:

```mcfunction
/rg definepoly town
```

Use this for irregular outlines. Polygonal regions also have minimum and maximum heights. Confirm the selected vertical range before relying on protection.

## Manage an existing region

```mcfunction
/rg list
/rg info market
/rg select market
/rg tp market
```

`/rg select <id>` projects the region into a WorldEdit selection; selection behavior for a polygonal region may differ from that for a cuboid region.

## Remove a region

```mcfunction
/rg remove market
```

Removing a region removes its stored settings, so back up your regions first. This wiki does **not** document a `/rg redefine` subcommand because it is **not present** in the inspected 1.7.10 command tree.

## Global region

`__global__` is a special region ID used for rules across the **current dimension**:

```mcfunction
/rg flag __global__ pvp deny
/rg list __global__
```

If the global region has not yet been created, some flag operations create it automatically. A global rule does not necessarily override a higher-priority or more-specific region flag; review [[Region-Priority-and-Parents]].

## Dimension awareness

The same region name can appear in multiple dimensions because each dimension has a separate region store. Always perform region editing in the intended dimension and confirm with `/rg list`.

## More information

[[Owners-and-Members]] · [[Region-Priority-and-Parents]] · [[WorldEdit-Integration]] · [[Configuration]]
