# ❓ Frequently Asked Questions

### Is Fabric Guard a client mod?

No. The inspected 1.7.10 metadata identifies it as a **dedicated-server** mod.

### Does it require WorldEdit?

Yes. The 1.7.10 implementation declares a dependency on **WorldEdit for Fabric**, which supplies the selection system.

### Can I use it on Paper or Spigot?

No. The supplied JARs target the **Fabric** loader.

### What Minecraft versions are covered by these files?

The three 1.7.10 distributions cover 1.19–1.19.4, 1.20–1.20.6, and 1.21–1.21.11, with separate nested implementations for exact versions. See [[Installation]].

### Can I protect the whole world?

Yes, use the `__global__` region in the **dimension** you want to configure:

```mcfunction
/rg flag __global__ pvp deny
```

### Is it identical to WorldGuard?

No. It is a Fabric-specific WorldGuard-derived port. Refer to its own commands and version-specific behavior rather than assuming full plugin parity.

### Can I make irregular regions?

Yes, `/rg definepoly <id>` uses a suitable WorldEdit polygon selection.

### How can I view a region's flags?

```mcfunction
/rg list spawn
```

Avoid `/rg flag spawn pvp` for inspection in 1.7.10: that registered command clears the flag.

### Can I grant a bypass for just one flag in one region?

Yes. The JAR includes region-specific bypass permission formats. See [[Permissions]].

### Does `__global__` apply to every dimension?

No. Region storage is dimension-specific, so configure the global region in each dimension as needed.

### What happens when two regions overlap?

Priority, parent relationships and flag evaluation can affect the result. See [[Region-Priority-and-Parents]].

### Where are regions stored?

In per-dimension `fabricguard/regions.json` files within the world save. See [[Configuration]].

### Does the mod have a GUI?

No GUI command is registered in the examined 1.7.10 command tree. Management is command-based.

### Where can I report problems?

Use the support/community link published on the mod's [Modrinth page](https://modrinth.com/mod/fabric-guard). Include your exact versions and steps to reproduce.
