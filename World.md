# 🌍 World Module (`dreamapi-world`)

The `world` module provides dynamic Bukkit world lifecycle management (cloning, temporary arena instantiation, void/flat world generation) and minigame state machine infrastructure (`GameService`).

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-world:0.6.0")
```

---

## 🗺️ `WorldService` Overview

`WorldService` handles dynamic creation, loading, resetting, and safe unloading of worlds:

```java
import fr.dreamin.dreamapi.api.world.service.WorldService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var worldService = DreamPlugin.getService(WorldService.class);
```

---

## 🌀 Temporary Arena Worlds & Cloning

Instantiate ephemeral worlds for minigames, duels, or dungeons from template directories:

```java
import java.io.File;
import org.bukkit.World;

// Clone template folder into an active game arena world
final World arenaWorld = worldService.cloneWorld("arena_template", "arena_active_01");

// Teleport players to the cloned world
player.teleport(arenaWorld.getSpawnLocation());

// Unload and permanently delete the temporary arena world without memory leaks
worldService.unloadAndDeleteWorld("arena_active_01");
```

---

## 🌌 Creating Void Worlds

Create ultra-lightweight void worlds with custom biomes:

```java
import org.bukkit.block.Biome;

final World voidWorld = worldService.createVoidWorld("void_hub", Biome.THE_VOID);
```

---

## 🎮 Minigame State Machine (`GameService`)

Manage structured minigame stages with automated transitions and tick loops:

```java
import fr.dreamin.dreamapi.api.world.game.GameService;
import fr.dreamin.dreamapi.api.world.game.GameState;

final var gameService = DreamPlugin.getService(GameService.class);

// Transition state
gameService.setState(GameState.WAITING);

// Listen to state changes
gameService.onStateChange((oldState, newState) -> {
    Bukkit.broadcast(Component.text("Game transitioning: " + oldState + " -> " + newState));
});
```

Supported `GameState` phases:
- `WAITING`: Lobby phase waiting for minimum player threshold.
- `STARTING`: Countdown sequence.
- `IN_GAME`: Active gameplay and win conditions.
- `ENDING`: Victory display and rewards distribution.
- `RESETTING`: Arena teardown and player teleportation back to lobby.
