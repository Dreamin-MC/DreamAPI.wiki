# 🔮 Hologram Module (`dreamapi-hologram`)

The `hologram` module provides high-performance, non-flickering holograms utilizing modern Minecraft Display Entities (`TextDisplay` and `ItemDisplay`). It replaces legacy armor-stand holograms with lightweight, client-interpolated displays.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-hologram:0.6.0")
```

---

## 🌟 `HologramService` Overview

`HologramService` manages hologram creation, line modifications, billboarding, and persistence:

```java
import fr.dreamin.dreamapi.api.hologram.service.HologramService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var hologramService = DreamPlugin.getService(HologramService.class);
```

---

## 🏗️ Creating a Multi-Line Hologram

```java
import fr.dreamin.dreamapi.api.hologram.builder.HologramBuilder;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import net.kyori.adventure.text.format.TextDecoration;
import org.bukkit.Location;
import org.bukkit.entity.Display;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

final Location spawnLocation = player.getLocation().add(0, 2, 0);

final var hologram = HologramBuilder.create(spawnLocation)
    .addTextLine(Component.text("✦ WELCOME TO THE SERVER ✦", NamedTextColor.GOLD, TextDecoration.BOLD))
    .addTextLine(Component.text("Explore our unique custom realms below!", NamedTextColor.AQUA))
    .addItemLine(new ItemStack(Material.NETHER_STAR))
    .billboard(Display.Billboard.CENTER)
    .shadow(true)
    .lineSpacing(0.28)
    .build();

hologramService.spawn(hologram);
```

---

## 🔄 Dynamic Line Updates & Animations

Update individual lines without respawning or causing visual flicker:

```java
// Update second line with dynamic player count
hologram.setLine(1, Component.text("Online Players: " + Bukkit.getOnlinePlayers().size(), NamedTextColor.GREEN));

// Remove a line
hologram.removeLine(2);

// Add animated color cycle
hologram.addAnimation(new ColorCycleAnimation(/* speed */ 20));
```

---

## 💾 Hologram Persistence

Holograms can be persisted across server restarts:

```java
// Save hologram with a persistent identifier
hologramService.saveHologram("spawn_hub_welcome", hologram);

// Reload saved holograms
hologramService.loadHolograms();
```
