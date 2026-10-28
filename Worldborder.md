# 🌐 WorldBorder Module (`dreamapi-worldborder`)

The `worldborder` module provides virtual, packet-level world border simulation on a per-player basis. It allows minigames, quests, and localized zones to set boundaries for individual players without altering the Minecraft world's actual global border.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-worldborder:0.6.0")
```

---

## 🧭 `WorldBorderService` Overview

`WorldBorderService` sends client-side `ClientboundInitializeBorderPacket` and `ClientboundSetBorderSizePacket` packets:

```java
import fr.dreamin.dreamapi.api.worldborder.service.WorldBorderService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var borderService = DreamPlugin.getService(WorldBorderService.class);
```

---

## 📐 Setting a Virtual Border

Constrain a player to an arena or boundary:

```java
import org.bukkit.entity.Player;

// Set center at (x: 0, z: 0) with a diameter of 100 blocks
borderService.setBorder(player, 0.0 /* x */, 0.0 /* z */, 100.0 /* size */);

// Configure warning distance and buffer
borderService.setWarningDistance(player, 5 /* blocks */);
```

---

## ⏳ Animated Transitions (Shrinking & Expanding)

Smoothly transition a player's virtual border over time (essential for battle royale zones):

```java
// Shrink border from current size to 20 blocks over 60 seconds
borderService.transitionBorder(player, 20.0 /* targetSize */, 60_000L /* durationMs */);

// Expand border to 500 blocks over 30 seconds
borderService.transitionBorder(player, 500.0, 30_000L);
```

---

## 🔴 Warning Pulse Effects

Trigger visual warning state (red tint on client's screen edges):

```java
// Flash red warning tint for 5 seconds
borderService.pulseWarning(player, 5000L);
```

---

## 🔄 Resetting Virtual Borders

Restore the player's view to the server's global world border:

```java
borderService.resetBorder(player);
```

---

## 🛠️ Administration Commands

- `/worldborder` (`WorldBorderCmd`): Admin command to test virtual border sizes, transitions, and viewer mappings in-game.
