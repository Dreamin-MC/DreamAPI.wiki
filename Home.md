# 🏠 Welcome to the DreamAPI Wiki

**DreamAPI** is a high-performance, modular Minecraft Paper 26.1.2+ development framework built for Java 25. It provides a modern, decoupled architecture of 21 specialized library modules, an inversion-of-control service container (`@DreamAutoService`, `@Inject`), packet-driven visual and NMS systems, fluent builders, and seamless runtime management.

---

## ⚡ Quick Navigation

| Resource | Purpose | Target Audience |
| :--- | :--- | :--- |
| **[Installation & JitPack](Installation-and-JitPack)** | Gradle Kotlin/Groovy & Maven setup | All Developers |
| **[Quick Start Guide](Quick-Start)** | Create your first DreamAPI plugin in 5 minutes | New Developers |
| **[Architecture & Modules](Architecture-and-Modules)** | IoC container, lifecycle, module structure | Plugin Architects |
| **[Multi-Version Support](Multi-Version-Support)** | Paper 26.1.2, 26.2, 26.3, 26.4+ runtime compatibility | Advanced Developers |
| **[Basic Concepts](Basic-Concepts)** | Core abstractions and service patterns | All Developers |

---

## 📦 Modular Ecosystem (21 Library Modules)

DreamAPI is organized into 21 independent, published library modules plus one published umbrella module (`all`), allowing you to depend only on what your plugin needs:

### 🏛️ Core & Foundation
- **[Core](Core)** — Central engine: `DreamPlugin` foundation, IoC DI container (`@DreamAutoService`, `@Inject`), service lifecycle, scheduling, expiring maps, math, and version utilities.
- **[All](All)** — Published umbrella module providing all 21 library modules in a single dependency.

### 🎮 Gameplay, Items & Inventory
- **[Item](Item)** — Fluent `ItemBuilder`, `@DreamItem` registration, custom item actions, and administration commands.
  - Deep Dives: **[Item Builders](Item-Builders)** • **[Item Registry](Item-Registry)**
- **[GUI](Gui)** — Advanced interactive inventory GUI framework powered by InvUI, with pagination, filtering, and navigation history.
- **[Recipe](Recipe)** — Custom recipe registry (shaped, shapeless, furnace, smithing) with condition gates and UI viewers.
  - Deep Dives: **[Recipe Builders](Recipe-Builders)** • **[Recipe Registry](Recipe-Registry)**
- **[Cuboid](Cuboid)** — 3D volume calculations, block iteration, region paste, and player enter/leave detection.
  - Deep Dive: **[Cuboid Service](CuboidService)**

### 👁️ Visuals, Effects & Display Entities
- **[NMS](Nms)** — Packet-level client-side fake entities, fake blocks, and tab list customization.
- **[Glowing](Glowing)** — Packet-based client-side entity and block outlines with animated pulse/rainbow effects.
- **[Hologram](Hologram)** — Modern Display Entity holograms (Text & Item Displays) with Billboard orientation and color cycles.
- **[Particle](Particle)** — Advanced particle effects, shape rendering, morph transitions, and mathematical interpolations.
- **[Animation](Animation)** — Keyframed cutscenes, camera sequencers, title/sound cues, and cinematic sequences.
- **[WorldBorder](Worldborder)** — Per-player virtual world border packet simulation and animated transitions.

### 🌐 World, Entities & Navigation
- **[World](World)** — Dynamic world management (temporary worlds, cloning, void/flat generation) and minigame state machines.
- **[Navigate](Navigate)** — Custom A* pathfinding and waypoint navigation engine for entities and players.
- **[Skin](Skin)** — Asynchronous player and NPC skin fetching from Mojang/Mineskin and GameProfile application.

### 🛠️ Infrastructure, Utilities & Integrations
- **[Command](Command)** — Annotation-driven Bukkit command system powered by Cloud Paper (`@DreamCmd`).
- **[Database](Database)** — High-performance HikariCP connection pools for MySQL and PostgreSQL with async queries.
- **[HTTP](Http)** — Modern asynchronous HTTP/2 client built on Apache HttpClient 5 with Jackson serialization.
- **[Lang](Lang)** — Adventure Component localization, dynamic placeholder substitution, and multi-language JSON bundles.
- **[Dialog](Dialog)** — Interactive branching dialogue trees and conversation flows with NPCs and players.
- **[Hooks](Hooks)** — First-class integrations with LuckPerms, Citizens 2, ModelEngine, BKCommonLib, and Flow-NBT.

---

## 🚀 Key Framework Features

1. **Java 25 & Modern Paper Baseline**: Leverages modern Java language features (`final var`, records, virtual threads, pattern matching) and Paper 26.1.2+ server APIs.
2. **True Inversion of Control**: Automatically discovers and dependency-sorts services annotated with `@DreamAutoService` using topological sorting, resolving constructor `@Inject` dependencies without reflection bottlenecks.
3. **Multi-Version Compatibility**: Run safely across Paper 26.1.2, 26.2, 26.3, and 26.4+ using runtime version gating (`@RequiresVersion`, `VersionUtils`).
4. **Packet-Level Client Side Effects**: Render fake blocks, custom glowing colors, virtual borders, and fake entities per viewer without touching server world state.
5. **Zero Boilerplate Bootstrap**: Inheriting `DreamPlugin` handles service scanning, Cloud command registration, event listening, and clean lifecycle shutdown automatically.

---

## 📋 Target Environment

- **Server Platform:** Paper 26.1.2+ (including 26.2, 26.3, 26.4+)
- **Java Runtime:** Java 25 (OpenJDK 25 / Temurin 25)
- **Artifact Repository:** [JitPack](https://jitpack.io/#Dreamin-MC/DreamAPI)
- **Current Version:** `0.6.0`

---

## 🤝 Community & Support

- **Source Code:** [GitHub Repository](https://github.com/Dreamin-MC/DreamAPI)
- **Bug Tracker:** [GitHub Issues](https://github.com/Dreamin-MC/DreamAPI/issues)
- **Community Chat:** [Discord](https://discord.dreamin.fr)