# 🏛️ Architecture and Modules

DreamAPI is designed from the ground up as a decoupled, high-performance Minecraft development framework. It provides a lightweight inversion-of-control (IoC) runtime container and splits functionality across 21 specialized library modules, allowing developers to consume only what they require or use the umbrella module `all`.

---

## 🏗️ High-Level System Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Your Custom Paper Plugin                        │
│                     (extends DreamPlugin in core)                      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        DreamAPI Core Engine                            │
│  - DreamPlugin Base Class           - IoC Container (@DreamAutoService)│
│  - Service Lifecycle (DreamService) - Scheduler & ExpiringMap          │
│  - Math & Geometry Engine           - Multi-Version Utils & Dependency │
└───────┬──────────────┬──────────────┬──────────────┬───────────┬───────┘
        │              │              │              │           │
        ▼              ▼              ▼              ▼           ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐ ┌─────────┐
   │  item   │    │   gui   │    │ recipe  │    │ cuboid  │ │   nms   │
   └─────────┘    └─────────┘    └─────────┘    └─────────┘ └─────────┘
   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐ ┌─────────┐
   │ glowing │    │hologram │    │particle │    │animation│ │worldbd. │
   └─────────┘    └─────────┘    └─────────┘    └─────────┘ └─────────┘
   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐ ┌─────────┐
   │  world  │    │navigate │    │  lang   │    │ dialog  │ │  skin   │
   └─────────┘    └─────────┘    └─────────┘    └─────────┘ └─────────┘
   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐ ┌─────────┐
   │database │    │  http   │    │ command │    │  hooks  │ │   all   │
   └─────────┘    └─────────┘    └─────────┘    └─────────┘ └─────────┘
```

---

## 🧩 Architectural Evolution: Elimination of `plugin-base` (Requirement R0)

Historically, DreamAPI separated plugin bootstrapping into a distinct `plugin-base` artifact. Under modern DreamAPI architecture:
1. **`plugin-base` is completely eliminated**:
   - `DreamPlugin` and `BroadcastContext` now reside natively in `core` under `fr.dreamin.dreamapi.plugin`.
   - Plugin developers extend `fr.dreamin.dreamapi.plugin.DreamPlugin` directly from `dreamapi-core`.
2. **Decentralized Admin Commands**:
   - Administrative commands previously bundled in `plugin-base` are now co-located with their respective domain modules:
     - `ItemRegistryCmd` -> `item`
     - `GUICmd` -> `gui`
     - `GlowingCmd` -> `glowing`
     - `LangCmd` -> `lang`
     - `NavigateCmd` -> `navigate`
     - `VisualCmd` -> `nms`
     - `WorldBorderCmd` -> `worldborder`
     - `ServiceCmd`, `DebugCmd`, `BroadcastCmd`, `GlobalSuggestCmd` -> `core` / `command`
   - Modules declare optional Cloud command support via `compileOnly project(':command')`.

---

## ⚙️ Inversion of Control & Service Container

DreamAPI provides an automatic, reflection-minimized dependency injection and service lifecycle system.

### The Service Lifecycle (`DreamService`)

All managed services implement `fr.dreamin.dreamapi.api.services.DreamService`. Each service transitions through distinct lifecycle states:

```
[UNLOADED] ──> [LOADING] ──> [LOADED] ──> [RELOADING]
                                │               │
                                ▼               ▼
                            [CLOSED] <────── [FAILED]
```

### Auto-Discovery with `@DreamAutoService`

Classes annotated with `@DreamAutoService` are automatically discovered at runtime during plugin enable:

```java
package com.example.plugin.service;

import fr.dreamin.dreamapi.api.services.DreamAutoService;
import fr.dreamin.dreamapi.api.services.DreamService;
import fr.dreamin.dreamapi.api.services.Inject;
import fr.dreamin.dreamapi.api.database.SqlManager;

@DreamAutoService(dependencies = {SqlManager.class})
public class EconomyService implements DreamService {

    private final SqlManager sqlManager;

    @Inject
    public EconomyService(final SqlManager sqlManager) {
        this.sqlManager = sqlManager;
    }

    @Override
    public void start() {
        // Initialize tables, caches, or background tasks
    }

    @Override
    public void stop() {
        // Flush pending transactions safely
    }
}
```

### Topological Dependency Resolution

The `ServiceAnnotationProcessor` within `core` organizes services into a Directed Acyclic Graph (DAG) and executes a topological sort:
- Services are initialized in strict dependency order (e.g., `DatabaseService` before `EconomyService`).
- Circular dependencies are detected during bootstrap and fail fast with an explanatory `IllegalStateException`.
- Automatic registration with Bukkit's `ServicesManager` makes services retrievable anywhere via `Bukkit.getServicesManager().load(Service.class)` or `DreamPlugin.getService(Service.class)`.

### Load Profiles via `LoadMode`

Developers can selectively control which core services load using `@EnableServices`:

```java
import fr.dreamin.dreamapi.api.LoadMode;
import fr.dreamin.dreamapi.api.annotations.EnableServices;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

@EnableServices(mode = {LoadMode.MINIMAL, LoadMode.GAMEPLAY})
public final class BattleMinigamePlugin extends DreamPlugin {
    @Override
    public void onDreamEnable() {
        getLogger().info("Minigame ready!");
    }
}
```

Available `LoadMode` presets:
- `ALL`: Loads all discovered services across all imported modules.
- `MINIMAL`: Minimal footprint (core services, basic logging, scheduler).
- `GAMEPLAY`: Loads cuboids, items, recipes, and world management.
- `VISUAL`: Loads NMS packet visuals, glowing, tab list, holograms, and particles.
- `DATA`: Loads SQL database pools and cache managers.

---

## 📋 The 21 Library Modules

| Module | Published Artifact | Description |
| :--- | :--- | :--- |
| **[Core](Core)** | `dreamapi-core` | DI container, `DreamPlugin`, scheduler, math, versioning |
| **[NMS](Nms)** | `dreamapi-nms` | Packet-based client-side fake entities, fake blocks, and tab list |
| **[Item](Item)** | `dreamapi-item` | Fluent `ItemBuilder`, `@DreamItem` registry, custom interactions |
| **[GUI](Gui)** | `dreamapi-gui` | InvUI integration, paged/filtered menus, session history |
| **[Recipe](Recipe)** | `dreamapi-recipe` | Custom crafting, smelting, and smithing recipe registries & viewers |
| **[Cuboid](Cuboid)** | `dreamapi-cuboid` | 3D bounding boxes, block iterators, paste, enter/leave events |
| **[Particle](Particle)** | `dreamapi-particle` | Complex particle FX, chain morphing, easing interpolations |
| **[Hologram](Hologram)** | `dreamapi-hologram` | 1.19.4+ Display Entity holograms with Billboarding & color cycles |
| **[Glowing](Glowing)** | `dreamapi-glowing` | Packet glowing outlines with color animations for blocks & entities |
| **[WorldBorder](Worldborder)** | `dreamapi-worldborder`| Per-player virtual worldborder simulation |
| **[World](World)** | `dreamapi-world` | Dynamic worlds, rollback templates, minigame state machine |
| **[Navigate](Navigate)** | `dreamapi-navigate` | A* pathfinding and entity waypoint tracking |
| **[Lang](Lang)** | `dreamapi-lang` | Kyori Adventure localization and JSON language management |
| **[Dialog](Dialog)** | `dreamapi-dialog` | Branching interactive NPC dialogue trees |
| **[Skin](Skin)** | `dreamapi-skin` | Mojang and Mineskin skin resolver with GameProfile application |
| **[Database](Database)** | `dreamapi-database` | HikariCP connection pooling for MySQL and PostgreSQL |
| **[HTTP](Http)** | `dreamapi-http` | Async HTTP/2 client with Apache HttpClient 5 and Jackson |
| **[Command](Command)** | `dreamapi-command` | Cloud Paper command integration with `@DreamCmd` |
| **[Animation](Animation)** | `dreamapi-animation` | Keyframe cutscene timeline, camera movements, sound/particle cues |
| **[Hooks](Hooks)** | `dreamapi-hooks` | Bridges for LuckPerms, Citizens 2, ModelEngine, BKCommonLib |
| **[All](All)** | `dreamapi-all` | Published umbrella library bundling all 20 feature modules + `core` |

---

## 🔌 Subproject Layout & Structure

The repository contains 22 Gradle subprojects (21 library modules + 1 demo plugin):
```
DreamAPI/
├── core/             # Base plugin, IoC container, runtime foundations
├── nms/              # Client-side fake entities & packet manipulation
├── item/             # Item builders & registry
├── gui/              # InvUI GUI framework
├── ...               # 17 additional specialized feature modules
├── all/              # Umbrella aggregator library (api project(...) for all 21)
└── example-plugin/   # Reference Paper plugin demonstrating usage
```
Each library module builds an independent Maven publication `com.github.Dreamin-MC.DreamAPI:dreamapi-<module>:<version>`, accompanied by `-sources.jar` and `-javadoc.jar`.
