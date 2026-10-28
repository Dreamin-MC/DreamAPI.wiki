# 🧭 Navigate Module (`dreamapi-navigate`)

The `navigate` module provides an A* 3D pathfinding engine and waypoint tracking system for living entities and players. It allows custom NPC movement, pet following, guidance particles, and obstacle avoidance.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-navigate:0.6.0")
```

---

## 🗺️ `NavigateService` Overview

```java
import fr.dreamin.dreamapi.api.navigate.service.NavigateService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var navigateService = DreamPlugin.getService(NavigateService.class);
```

---

## 🚶 A* Path Calculation

Calculate an optimal path between two locations avoiding solid blocks, lava, and steep cliffs:

```java
import fr.dreamin.dreamapi.api.navigate.path.NavigationPath;
import fr.dreamin.dreamapi.api.navigate.options.PathOptions;
import org.bukkit.Location;

final Location start = entity.getLocation();
final Location destination = targetPlayer.getLocation();

final PathOptions options = PathOptions.builder()
    .maxDistance(100.0)
    .canOpenDoors(true)
    .canSwim(true)
    .avoidHazards(true)
    .build();

// Calculate path asynchronously to avoid server tick stalls
navigateService.findPathAsync(start, destination, options).thenAccept(path -> {
    if (path.isFound()) {
        navigateService.navigateEntity(entity, path, 1.25 /* speed */);
    } else {
        player.sendMessage(Component.text("No valid path found to destination."));
    }
});
```

---

## 📍 Waypoint Sequences & Callbacks

Set up multi-point patrol paths with arrival listeners:

```java
import fr.dreamin.dreamapi.api.navigate.waypoint.Waypoint;

final var patrol = navigateService.createPatrol(livingEntity)
    .addWaypoint(new Waypoint(locA, 5.0 /* reachRadius */, () -> entity.getWorld().strikeLightningEffect(locA)))
    .addWaypoint(new Waypoint(locB, 5.0, () -> player.sendMessage(Component.text("Checkpoint reached!"))))
    .loop(true)
    .build();

patrol.start();
```

---

## 🛠️ Administration Commands

- `/navigate` (`NavigateCmd`): In-game pathfinding diagnostics, displaying calculated path vectors as particle breadcrumbs.
