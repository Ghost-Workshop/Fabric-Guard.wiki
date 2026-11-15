# 🛡️ Fabric Guard Wiki

Welcome to the documentation for **Fabric Guard 1.7.10**, a region-protection mod for dedicated Minecraft Fabric servers. Fabric Guard uses **WorldEdit selections** and `/rg` commands to protect areas, assign owners or members, and configure region-specific rules.

> **Version scope:** This wiki was prepared from the Fabric Guard **1.7.10** distribution JARs for Minecraft 1.19.x, 1.20.x and 1.21.x. Public project descriptions may refer to older releases; commands and flag names here follow the supplied 1.7.10 builds.

## ✨ Highlights

- Create **cuboid** or **polygonal** protected regions using WorldEdit.
- Protect building, interaction, combat, spawning, environmental changes and more.
- Manage **owners**, **members**, overlapping regions, priorities and parent regions.
- Use the per-dimension **`__global__`** region for world-wide flags.
- Configure greetings, farewell messages, entry/exit restrictions and region groups.
- Use region-specific **flag bypass permissions** with supported permission providers.
- Configure a JSON-based blacklist and back up JSON region data.
- Use familiar `/rg` commands, plus `/fabricguard` and `/worldguard` utility commands.

## 🚀 Start here

1. [[Installation]] — install the correct mod build and dependencies.
2. [[Getting-Started]] — create a first protected area.
3. [[Commands]] — learn the available commands.
4. [[Flags]] and [[Flag-Reference]] — configure protections and browse all 92 registered flags.
5. [[Permissions]] — grant administrator and bypass access.

## 📚 Documentation

| Area | Pages |
| --- | --- |
| Basics | [[Installation]], [[Getting-Started]], [[FAQ]] |
| Regions | [[Commands]], [[Region-Management]], [[Owners-and-Members]], [[Region-Priority-and-Parents]] |
| Protection | [[Flags]], [[Flag-Reference]], [[Entry-and-Exit]], [[WorldEdit-Integration]], [[Blacklist-and-Protection]] |
| Administration | [[Permissions]], [[Configuration]], [[Troubleshooting]] |
| Practical setups | [[Examples]] |

## 📦 Downloads

- [Modrinth — Fabric Guard](https://modrinth.com/mod/fabric-guard)
- [CurseForge — Fabric Guard](https://www.curseforge.com/minecraft/mc-mods/fabric-guard)

## About WorldGuard

Fabric Guard's 1.7.10 JAR metadata describes it as a WorldGuard-derived Fabric port. It is **not the official WorldGuard plugin** and is not represented here as an EngineHub-supported release. When reading WorldGuard tutorials, always check the command and flag names against this wiki and your installed version.

---
**Documentation target:** Fabric Guard 1.7.10. The examples are meant for dedicated server administrators. Test destructive changes and protection policies before deploying to a public server.
