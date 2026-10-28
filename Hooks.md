# 🪝 Hooks Module (`dreamapi-hooks`)

The `hooks` module provides seamless integration bridges between DreamAPI and leading Minecraft community plugins. It employs graceful soft-dependency checks so your plugin continues running smoothly even if an integrated plugin is missing.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-hooks:0.6.0")
```

---

## 🛡️ Integrated Third-Party Plugins

| Plugin | Integration Service | Key Capabilities |
| :--- | :--- | :--- |
| **LuckPerms** | `LuckPermsService` | Asynchronous prefix, suffix, primary group, and permission queries |
| **Citizens 2** | `CitizensBridge` | Custom NPC trait binding, dialogue interaction, pathing |
| **ModelEngine** | `ModelEngineBridge` | Custom entity models, bone animations, state controllers |
| **BKCommonLib** | `BKCommonBridge` | Low-level packet manipulation and physics attachments |
| **Flow-NBT** | `NbtBridge` | High-performance NBT tag stream serialization |

---

## 🔑 `LuckPermsService` Overview

Query permissions, prefixes, and primary groups asynchronously:

```java
import fr.dreamin.dreamapi.api.hooks.luckperms.LuckPermsService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;
import java.util.UUID;

final var luckPermsService = DreamPlugin.getService(LuckPermsService.class);

if (luckPermsService.isAvailable()) {
    final UUID uuid = player.getUniqueId();
    final String prefix = luckPermsService.getPrefix(uuid);
    final String group = luckPermsService.getPrimaryGroup(uuid);

    getLogger().info("Player " + player.getName() + " has group: " + group + " and prefix: " + prefix);
}
```

---

## 🧩 Safe Hook Initialization

All bridges in `dreamapi-hooks` verify plugin presence using Paper's `PluginManager.isPluginEnabled()` before binding listeners or invoking classes:

```java
import fr.dreamin.dreamapi.api.hooks.HookManager;

if (HookManager.isHookEnabled("Citizens")) {
    // Safely invoke Citizens NPC logic
}
```
