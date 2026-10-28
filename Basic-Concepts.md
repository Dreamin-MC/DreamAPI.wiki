# 🧠 Basic Concepts

Understanding these core concepts will help you build maintainable, high-performance plugins with **DreamAPI**.

---

## 🏛️ Modern Architecture Overview

DreamAPI follows a **decoupled, modular architecture** built around Java 25 and Paper 26.1.2+:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Your Custom Plugin                              │
│             extends fr.dreamin.dreamapi.plugin.DreamPlugin             │
├────────────────────────────────────────────────────────────────────────┤
│                     dreamapi-core (Inversion of Control)               │
│         @DreamAutoService • @Inject • Dependency Topological Sort      │
├────────────────────────────────────────────────────────────────────────┤
│                       20 Specialized Feature Modules                   │
│   item • gui • recipe • cuboid • particle • hologram • glowing • nms   │
│   world • navigate • lang • dialog • skin • database • http • command  │
│                   animation • worldborder • hooks                      │
├────────────────────────────────────────────────────────────────────────┤
│                       Paper API 26.1.2+ (Java 25)                      │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 The `DreamPlugin` Lifecycle

Instead of Bukkit's standard `JavaPlugin`, extend `fr.dreamin.dreamapi.plugin.DreamPlugin` (located directly in `dreamapi-core`):

```java
package com.example.myplugin;

import fr.dreamin.dreamapi.plugin.DreamPlugin;

public class MyPlugin extends DreamPlugin {

    @Override
    public void onDreamLoad() {
        // Called during onLoad() before services are initialized
        getLogger().info("Plugin loading...");
    }

    @Override
    public void onDreamEnable() {
        // Called during onEnable() after IoC container registers services
        getLogger().info("Plugin enabled!");
    }

    @Override
    public void onDreamDisable() {
        // Called during onDisable() before service teardown
        getLogger().info("Plugin disabling...");
    }
}
```

### Lifecycle Execution Sequence

1. **`onLoad()`**: `DreamPlugin` initializes the internal API provider (`ApiProviderImpl`).
2. **`onDreamLoad()`**: Your plugin executes preliminary configuration or data path validation.
3. **`onEnable()`**:
   - `DreamPlugin` scans for services marked with `@DreamAutoService`.
   - Checks Paper version restrictions via `@RequiresVersion`.
   - Performs topological sorting on service dependencies.
   - Instantiates services via constructor dependency injection (`@Inject`).
   - Automatically registers event listeners if the service implements `org.bukkit.event.Listener`.
   - Calls `DreamService.start()` on all loaded services.
4. **`onDreamEnable()`**: Your plugin's main activation logic executes.
5. **`onDisable()`**:
   - `onDreamDisable()` executes first.
   - Services are stopped in reverse dependency order (`DreamService.stop()`).
   - Schedulers, connection pools, and event listeners are cleanly terminated.

---

## ⚙️ Service Pattern & Inversion of Control

DreamAPI avoids global static singletons wherever possible by offering a managed service container.

### 1. Declaring a Service

```java
package com.example.myplugin.service;

import fr.dreamin.dreamapi.api.services.DreamAutoService;
import fr.dreamin.dreamapi.api.services.DreamService;
import fr.dreamin.dreamapi.api.services.Inject;
import fr.dreamin.dreamapi.api.database.SqlManager;

@DreamAutoService(dependencies = {SqlManager.class})
public class PlayerProfileService implements DreamService {

    private final SqlManager sqlManager;

    @Inject
    public PlayerProfileService(final SqlManager sqlManager) {
        this.sqlManager = sqlManager;
    }

    @Override
    public void start() {
        // Initialize caches
    }

    @Override
    public void stop() {
        // Flush caches
    }
}
```

### 2. Accessing Services

From anywhere in your plugin code, retrieve loaded services using `DreamPlugin.getService()` or `DreamAPI.getService()`:

```java
final var profileService = DreamPlugin.getService(PlayerProfileService.class);
```

---

## 🎨 Fluent Builders Pattern

DreamAPI heavily utilizes fluent, type-safe builders to minimize Minecraft boilerplate:

- **Items:** `ItemBuilder.of(Material.DIAMOND_SWORD).name("Excalibur").lore("Legendary blade").build()`
- **GUIs:** `FilterablePagedGuiBuilder` for pagination, item filtering, and title animation.
- **Recipes:** `ShapedBuilder`, `ShapelessBuilder`, `FurnaceBuilder`, `SmithingBuilder`.
- **Holograms:** `HologramBuilder` using modern Display Entities with text/item lines.

---

## 🌐 Packet-Based Visuals

Unlike traditional plugins that manipulate server-side world data to create visual effects, DreamAPI's visual modules (`dreamapi-nms`, `dreamapi-glowing`, `dreamapi-worldborder`) operate on the **client packet level**:

- **Fake Entities:** Spawn entities that only specific players can see.
- **Glowing Outlines:** Outline blocks or entities in distinct colors per viewer.
- **Virtual Borders:** Confine or guide individual players with virtual world borders without altering the server's global world border.

---

## 🧭 Next Steps

- **[Quick Start](Quick-Start)** — Build a functional plugin in 5 minutes.
- **[Architecture & Modules](Architecture-and-Modules)** — Deep dive into the 21 library modules.
- **[Multi-Version Support](Multi-Version-Support)** — Support Paper 26.1.2 through 26.4+.
