# 🚀 Getting Started

This tutorial creates a protected **spawn** region and prevents ordinary players from placing or breaking blocks inside it.

## Before you begin

- Install Fabric Guard, Fabric API and WorldEdit for Fabric. See [[Installation]].
- Join as an administrator (or as a player granted the relevant permissions).
- Work in the dimension containing the area you want to protect.

## Step 1 — Select the region with WorldEdit

Use a WorldEdit cuboid selection. Either select two corners with the wand or use the position commands while standing at the two corners:

```mcfunction
//wand
//pos1
//pos2
```

`//pos1` and `//pos2` are separate actions at opposite corners; do not execute both without moving unless you intend a very small selection. Include the complete height of the structure to be protected.

## Step 2 — Define the region

```mcfunction
/rg define spawn
```

This uses the **current player's WorldEdit cuboid selection**. Check the result:

```mcfunction
/rg info spawn
/rg list
```

## Step 3 — Add protection flags

```mcfunction
/rg flag spawn block-break deny
/rg flag spawn block-place deny
/rg flag spawn pvp deny
/rg flag spawn mob-spawning deny
```

The four flags above target breaking, placing, PvP and mob spawning. They do not automatically cover every interaction type; configure extra flags only for actions you actually want to restrict.

## Step 4 — Add an arrival message

```mcfunction
/rg flag spawn greeting Welcome to Spawn!
```

## Step 5 — Verify the settings

```mcfunction
/rg list spawn
/rg info spawn
```

Have a non-privileged player test breaking, placing and combat. Operators and bypass-permission holders may be treated differently from ordinary players.

## Step 6 — Save your region data

```mcfunction
/rg save
```

Individual edits also invoke a save in this build. `/rg save` explicitly saves the region stores.

## Next steps

- [[Commands]] — every management command
- [[Flags]] — how flags work
- [[Owners-and-Members]] — add trusted players
- [[Examples]] — spawn, town and arena recipes

> **Important 1.7.10 detail:** `/rg flag <region> <flag>` *without a value* is wired to **clear** a flag in the inspected build. Use `/rg list <region>` to **read** current flags without changing them.
