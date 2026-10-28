# 📦 All Module (`dreamapi-all`)

The `all` module is the published umbrella distribution artifact for DreamAPI. It aggregates all 20 specialized feature modules and the foundational `core` module (21 library modules in total) using Gradle `api project(...)` transitive exposures.

---

## 🎯 When to Use `dreamapi-all`

- **Rapid Prototyping & Development**: Instantly access all DreamAPI builders, services, packet visualizers, and tools without curating individual module dependencies.
- **Full-Featured Server Core Plugins**: Ideal for large network core plugins that leverage menus, recipes, holograms, databases, animations, and commands simultaneously.

> 💡 **Tip:** For lightweight or focused micro-plugins (e.g. a plugin that only creates custom GUIs), declaring granular dependencies (such as `dreamapi-gui` and `dreamapi-core`) is recommended to minimize final jar size.

---

## 📦 JitPack Coordinates

### Gradle (Kotlin DSL)
```kotlin
dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2.build.+")
    implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-all:0.6.0")
}
```

### Gradle (Groovy DSL)
```groovy
dependencies {
    compileOnly "io.papermc.paper:paper-api:26.1.2.build.+"
    implementation "com.github.Dreamin-MC.DreamAPI:dreamapi-all:0.6.0"
}
```

### Maven (`pom.xml`)
```xml
<dependency>
    <groupId>com.github.Dreamin-MC.DreamAPI</groupId>
    <artifactId>dreamapi-all</artifactId>
    <version>0.6.0</version>
    <scope>compile</scope>
</dependency>
```

---

## 📋 Included Modules (21 Library Modules)

By depending on `dreamapi-all`, your project automatically receives transitively:

1. **[Core](Core)** — `DreamPlugin`, IoC container, `@DreamAutoService`, `@RequiresVersion`, schedulers.
2. **[NMS](Nms)** — Fake entities, fake blocks, client-side packet visual effects.
3. **[Item](Item)** — `ItemBuilder`, `@DreamItem` registry, custom interactions.
4. **[GUI](Gui)** — InvUI paged/filtered inventory framework, navigation history.
5. **[Recipe](Recipe)** — Shaped, shapeless, furnace, and smithing recipe builders.
6. **[Cuboid](Cuboid)** — 3D volume calculations, block iterations, enter/leave events.
7. **[Particle](Particle)** — Particle sequence shapes, morphing, and easing functions.
8. **[Hologram](Hologram)** — Display entity holograms with TextDisplay and ItemDisplay.
9. **[Glowing](Glowing)** — Packet-based client-side glowing block and entity outlines.
10. **[WorldBorder](Worldborder)** — Per-player virtual worldborder simulation.
11. **[World](World)** — Dynamic arena cloning, void worlds, minigame state machines.
12. **[Navigate](Navigate)** — A* pathfinding and entity waypoint navigation.
13. **[Lang](Lang)** — Adventure Component translation bundles and locale management.
14. **[Dialog](Dialog)** — Interactive branching dialogue trees.
15. **[Skin](Skin)** — Asynchronous player and NPC skin fetching.
16. **[Database](Database)** — HikariCP MySQL and PostgreSQL connection pool.
17. **[HTTP](Http)** — Async HTTP/2 client with Apache HttpClient 5.
18. **[Command](Command)** — Cloud Paper command framework with `@DreamCmd`.
19. **[Animation](Animation)** — Cutscene timeline sequencer and camera movements.
20. **[Hooks](Hooks)** — Bridges for LuckPerms, Citizens 2, ModelEngine, BKCommonLib.
21. **[All](All)** — Umbrella wrapper module itself.
