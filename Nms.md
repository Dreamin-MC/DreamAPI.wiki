# 👁️ NMS & Visual Module (`dreamapi-nms`)

The `nms` module provides packet-level abstractions for client-side visual manipulation without modifying server world data. It enables fake entities, fake blocks, client-side frozen time, and tab list management.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-nms:0.6.0")
```

---

## 🌟 `VisualService` Overview

`VisualService` is the primary interface for spawning and managing per-viewer packet visuals:

```java
import fr.dreamin.dreamapi.api.nms.visual.service.VisualService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;
import org.bukkit.Material;
import org.bukkit.entity.EntityType;
import org.bukkit.entity.Player;

final var visual = DreamPlugin.getService(VisualService.class);
```

---

## 🧱 Fake Blocks

Send temporary or permanent block state packets to specific viewers:

```java
// Show a fake diamond block at target location for one player
visual.showFakeBlock(location, Material.DIAMOND_BLOCK, player);

// Show to multiple players
visual.showFakeBlock(location, Material.BARRIER, player1, player2);

// Revert to the real world block
visual.hideFakeBlock(location, player);
```

---

## 👾 Fake Entities

Spawn client-side entities that only designated players can see:

```java
// Spawn a fake Zombie at the target location visible only to 'player'
final var fakeZombie = visual.spawnFakeEntity(EntityType.ZOMBIE, targetLocation, player);

// Update fake entity metadata (e.g. glowing, custom name)
visual.updateFakeEntity(fakeZombie, metadata -> {
    metadata.setCustomName(Component.text("Ghost Zombie"));
    metadata.setCustomNameVisible(true);
}, player);

// Despawn the fake entity
visual.removeFakeEntity(fakeZombie, player);
```

---

## ⏳ Per-Player Frozen Time

Freeze or manipulate the client's day/night visual cycle without altering the world's real tick time:

```java
// Freeze player's visual time at midnight (18000 ticks)
visual.setFrozenTime(player, 18000L);

// Freeze player's visual time at noon (6000 ticks)
visual.setFrozenTime(player, 6000L);

// Restore natural server time synchronization
visual.resetTime(player);
```

---

## 📑 `TabListService`

Manage player visibility in the player tab list and configure custom headers and footers:

```java
import fr.dreamin.dreamapi.api.nms.tablist.TabListService;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;

final var tabService = DreamPlugin.getService(TabListService.class);

// Set animated header and footer
player.sendPlayerListHeaderAndFooter(
    Component.text("✦ Dreamin Network ✦", NamedTextColor.AQUA),
    Component.text("play.dreamin.fr", NamedTextColor.GRAY)
);

// Hide staff or vanished players from tab list for regular users
tabService.hidePlayerFromTab(staffMember, regularPlayer);
```

---

## 🛠️ Administration Commands

- `/visual` (`VisualCmd`): In-game administration command to spawn test fake entities, place fake blocks, and inspect viewer packet pipelines.
