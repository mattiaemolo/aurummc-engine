<p align="center">
  <img src="assets/social.png" alt="AurumMC — Engine & Server (BMC Bridge) banner" width="100%">
</p>

# AurumMC — Engine & Server (BMC Bridge)

Mod compatibility layer: vanilla, newer Java and Bedrock clients join a modded server.

| Status | Year | Role |
|---|---|---|
| Live | 2026 | Creator |

## About

The engine behind the AurumMC network, a modded NeoForge server that players join without installing any client mods. BMC Bridge scans the installed mod JARs statically, without ever executing them, and builds a content model that does not depend on the Minecraft version.

From that model it generates a representation for each client: vanilla carrier items and blocks, deterministic Java and Bedrock resource packs, and translated GUIs and tooltips. Anything that cannot be translated gets an honest diagnostic instead of fake behaviour.

The server runs on Youer, so NeoForge mods and Bukkit plugins load together. Vanilla Java, newer Java through ViaProxy and Bedrock through Geyser all connect to the same world.

## Highlights

- 11 Bridge modules, from the Minecraft-free core and model to the NeoForge and Geyser integrations
- Three client paths: vanilla Java, newer Java via ViaProxy, Bedrock via Geyser
- Hostile-input JAR scanning with ZIP and ASM readers only, no class loading
- Deterministic Java and Bedrock resource packs generated from the same model
- Four AurumMC companion plugins: welcome, economy, admin and rentable market plots
- 2,345 modded items, 245 creatures and 9 worlds served to vanilla clients

## Stack

- Languages: Java
- Tools: NeoForge, Youer, Bukkit, Gradle, ViaProxy, Geyser, ASM

## Previews

![AurumMC world on the Bridge-powered server](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
