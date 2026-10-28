# 🏛️ Core Module (`dreamapi-core`)

The `core` module is the central engine of DreamAPI. It provides the base plugin foundation (`DreamPlugin`), an Inversion of Control (IoC) service container, dependency injection (`@Inject`), multi-version runtime validation, tick-accurate schedulers, expiring caches, and foundational administration commands.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-core:0.6.0")
```

---

## 🚀 The `DreamPlugin` Foundation

Following Requirement R0, `plugin-base` has been unified into `core` under `fr.dreamin.dreamapi.plugin.DreamPlugin`. All DreamAPI-powered plugins extend `DreamPlugin`:

```java
package com.example.plugin;

import fr.dreamin.dreamapi.plugin.DreamPlugin;
import org.jetbrains.annotations.NotNull;

public final class MyPlugin extends DreamPlugin {

    @Override
    public void onDreamLoad() {
        getLogger().info("Phase 1: Pre-service loading and configuration");
    }

    @Override
    public void onDreamEnable() {
        getLogger().info("Phase 2: Services initialized, Cloud commands bound, listeners registered");
    }

    @Override
    public void onDreamDisable() {
        getLogger().info("Phase 3: Clean shutdown and cache flushing");
    }
}
```

### Key Methods on `DreamPlugin`

- `getService(Class<T> serviceClass)`: Retrieves a managed service from the IoC container.
- `registerService(Class<T> serviceClass, T instance)`: Manually registers an external service.
- `registerCommand(Object commandInstance)`: Registers a Cloud Paper annotated command.
- `getBroadcastContext()`: Retrieves the contextual broadcast dispatcher for multi-target messaging.

---

## ⚙️ Inversion of Control (`@DreamAutoService`)

The core engine automatically discovers classes annotated with `@DreamAutoService` upon plugin startup, resolves dependencies via topological sorting, and instantiates them with `@Inject`:

```java
package com.example.plugin.service;

import fr.dreamin.dreamapi.api.services.DreamAutoService;
import fr.dreamin.dreamapi.api.services.DreamService;
import fr.dreamin.dreamapi.api.services.Inject;

@DreamAutoService
public class MetricService implements DreamService {

    @Inject
    public MetricService() {
        // Constructor injection
    }

    @Override
    public void start() {
        // Invoked automatically when the plugin enables
    }

    @Override
    public void stop() {
        // Invoked automatically when the plugin disables
    }
}
```

---

## 🌐 Multi-Version Engine (`@RequiresVersion` & `VersionUtils`)

`dreamapi-core` includes a robust multi-version compatibility system:

### 1. `@RequiresVersion`
Annotate services or methods to gate execution based on the running Paper version:

```java
import fr.dreamin.dreamapi.api.dependency.RequiresVersion;
import fr.dreamin.dreamapi.api.services.DreamAutoService;

@DreamAutoService
@RequiresVersion(min = "26.2", max = "")
public class ModernFeatureService implements DreamService {
    // Only instantiated on Paper 26.2 or higher
}
```

### 2. `VersionUtils`
Normalize and compare semantic versions with build numbers and suffixes:

```java
import fr.dreamin.dreamapi.api.util.VersionUtils;

// Handles versions with '+' and '-rc' suffixes safely
boolean supported = VersionUtils.isHigherOrEqual("26.4+", "26.1.2"); // returns true
boolean inRange = VersionUtils.isWithinRange("26.2", "26.1.2", "26.3"); // returns true
```

---

## ⏱️ Concurrency & Utilities

### 1. `ExpiringMap`
Thread-safe, self-cleaning cache with configurable expiration durations:

```java
import fr.dreamin.dreamapi.core.util.ExpiringMap;
import java.util.concurrent.TimeUnit;
import java.util.UUID;

final var cooldowns = new ExpiringMap<UUID, Long>(30, TimeUnit.SECONDS);
cooldowns.put(player.getUniqueId(), System.currentTimeMillis());
```

### 2. `TickTask`
High-resolution tick-accurate task loop scheduling tasks aligned with Paper server ticks:

```java
import fr.dreamin.dreamapi.core.time.TickTask;

final var task = new TickTask(plugin, 20L /* period */) {
    @Override
    public void run() {
        // Executes synchronously or asynchronously every 20 ticks
    }
};
task.start();
```

---

## 📢 Broadcast Messaging (`BroadcastContext`)

`BroadcastContext` provides a unified interface for targeting messages across players, permissions, worlds, and console:

```java
import fr.dreamin.dreamapi.core.broadcast.BroadcastContext;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;

final var broadcast = plugin.getBroadcastContext();
broadcast.permission("admin.notify", Component.text("Server backup started", NamedTextColor.YELLOW));
broadcast.world(Bukkit.getWorld("world_nether"), Component.text("Nether purge in 5m", NamedTextColor.RED));
```

---

## 🛠️ Administrative Commands

The core module bundles essential administration commands:
- `/service` (`ServiceCmd`): Inspects running services, dependency graphs, and statuses.
- `/debug` (`DebugCmd`): Toggles real-time verbose debugging logs per subsystem.
- `/broadcast` (`BroadcastCmd`): Sends scoped announcements.
- `/suggest` (`GlobalSuggestCmd`): Auto-completion suggestion diagnostics.
