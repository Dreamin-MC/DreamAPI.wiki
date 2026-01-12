# ✨ Glowing

Make entities and blocks glow with custom colors for specific players.

---

## Overview

The **Glowing** provides a powerful system for managing glowing effects:
- **Entity Glowing** — Make any entity glow with a custom color
- **Block Glowing** — Make blocks glow for specific viewers
- **Per-Viewer Control** — Different players see different glows
- **Timed Effects** — Auto-remove glows after a duration
- **Event System** — Cancel or modify glows before they apply
- **Automatic Cleanup** — Handles entity death, block breaks, player disconnects

---

## Table of Contents

- [Getting Started](#getting-started)
- [Entity Glowing](#entity-glowing)
- [Block Glowing](#block-glowing)
- [Viewer Management](#viewer-management)
- [Queries](#queries)
- [Events](#events)
- [Complete Examples](#complete-examples)
- [Best Practices](#best-practices)

---

## Getting Started

```java
import fr.dreamin.dreamapi.api.glowing.GlowingService;

public class MyPlugin extends DreamPlugin {

  @Override
  public void onDreamEnable() {
    getLogger().info("GlowingService ready!");
  }
}
```

---

## Entity Glowing

### Basic Entity Glow

```java
// Make an entity glow red for a player
glowingService.glowEntity(entity, ChatColor.RED, player);

// Multiple viewers
glowingService.glowEntity(entity, ChatColor.BLUE, player1, player2, player3);
```

### Timed Entity Glow

```java
// Glow for 5 seconds (100 ticks)
glowingService.glowEntity(entity, ChatColor.GREEN, 100L, player);

// Glow for 30 seconds
glowingService.glowEntity(entity, ChatColor.GOLD, 600L, player);
```

### Stop Entity Glow

```java
// Stop for specific viewers
glowingService.stopEntity(entity, player);

// Stop for all viewers
glowingService.stopEntity(entity);
```

### Entity Glow Example

```java
@EventHandler
public void onPlayerInteract(PlayerInteractEntityEvent event) {
  Player player = event.getPlayer();
  Entity target = event.getRightClicked();

  // Make the entity glow red for 10 seconds
  glowingService.glowEntity(target, ChatColor.RED, 200L, player);

  player.sendMessage(
    Component.text("Entity now glowing!", NamedTextColor.GREEN)
  );
}
```

---

## Block Glowing

### Basic Block Glow

```java
// Make a block glow yellow for a player
glowingService.glowBlock(block, ChatColor.YELLOW, player);

// Multiple viewers
glowingService.glowBlock(block, ChatColor.AQUA, player1, player2);
```

### Timed Block Glow

```java
// Glow for 10 seconds (200 ticks)
glowingService.glowBlock(block, ChatColor.LIGHT_PURPLE, 200L, player);

// Glow for 1 minute
glowingService.glowBlock(block, ChatColor.WHITE, 1200L, player);
```

### Stop Block Glow

```java
// Stop for specific viewers
glowingService.stopBlock(block, player);

// Stop for all viewers
glowingService.stopBlock(block);
```

### Block Glow Example

```java
@EventHandler
public void onBlockPlace(BlockPlaceEvent event) {
  Player player = event.getPlayer();
  Block block = event.getBlock();

  // Make the placed block glow green for 5 seconds
  glowingService.glowBlock(block, ChatColor.GREEN, 100L, player);

  player.sendMessage(
    Component.text("Block is glowing!", NamedTextColor.AQUA)
  );
}
```

---

## Viewer Management

### Clear All Glows

```java
// Remove all glowing entities and blocks for a viewer
glowingService.clearForViewer(player);
```

### Reapply Glows

```java
// Re-apply all glows for a viewer (useful after rejoin)
glowingService.reapplyForViewer(player);
```

### Reapply Target Player

```java
// Reapply glowing effect for a player across all viewers
glowingService.reapplyTargetPlayerForAllViewers(target);
```

### Management Example

```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
  Player player = event.getPlayer();

  // Automatically reapplied by the service
  // But you can manually trigger if needed
  glowingService.reapplyForViewer(player);
}

@EventHandler
public void onPlayerQuit(PlayerQuitEvent event) {
  Player player = event.getPlayer();

  // Clear all glows for this viewer
  glowingService.clearForViewer(player);
}
```

---

## Queries

### Get Glowing Entities

```java
// Get all entities glowing for a viewer
Set<Entity> entities = glowingService.getGlowingEntities(player);

for (Entity entity : entities) {
  getLogger().info("Entity glowing: " + entity.getType());
}
```

### Get Glowing Blocks

```java
// Get all blocks glowing for a viewer
Set<Block> blocks = glowingService.getGlowingBlocks(player);

for (Block block : blocks) {
  getLogger().info("Block glowing: " + block.getType() + " at " + 
    block.getX() + ", " + block.getY() + ", " + block.getZ());
}
```

### Query Example

```java
public void showGlowingInfo(Player player) {
  Set<Entity> entities = glowingService.getGlowingEntities(player);
  Set<Block> blocks = glowingService.getGlowingBlocks(player);

  player.sendMessage(
    Component.text("Glowing Entities: " + entities.size(), NamedTextColor.GOLD)
  );
  player.sendMessage(
    Component.text("Glowing Blocks: " + blocks.size(), NamedTextColor.AQUA)
  );
}
```

---

## Events

### GlowingEntitySetEvent

Fired when an entity starts glowing for a viewer.

```java
@EventHandler
public void onEntityGlow(GlowingEntitySetEvent event) {
  Player viewer = event.getViewer();
  Entity entity = event.getEntity();
  ChatColor color = event.getColor();

  // Cancel the glow
  if (entity instanceof Player target && target.hasPermission("glow.immune")) {
    event.setCancelled(true);
    viewer.sendMessage(
      Component.text("This player cannot be glowed!", NamedTextColor.RED)
    );
    return;
  }

  // Change the color
  if (entity.getType() == EntityType.CREEPER) {
    event.setColor(ChatColor.GREEN);
  }
}
```

### GlowingEntityUnSetEvent

Fired when an entity stops glowing for a viewer.

```java
@EventHandler
public void onEntityUnGlow(GlowingEntityUnSetEvent event) {
  Player viewer = event.getViewer();
  Entity entity = event.getEntity();

  viewer.sendMessage(
    Component.text("Entity stopped glowing", NamedTextColor.GRAY)
  );
}
```

### GlowingBlockSetEvent

Fired when a block starts glowing for a viewer.

```java
@EventHandler
public void onBlockGlow(GlowingBlockSetEvent event) {
  Player viewer = event.getViewer();
  Block block = event.getBlock();
  ChatColor color = event.getColor();

  // Change color for specific blocks
  if (block.getType() == Material.DIAMOND_ORE) {
    event.setColor(ChatColor.AQUA);
  } else if (block.getType() == Material.GOLD_ORE) {
    event.setColor(ChatColor.GOLD);
  }
}
```

### GlowingBlockUnSetEvent

Fired when a block stops glowing for a viewer.

```java
@EventHandler
public void onBlockUnGlow(GlowingBlockUnSetEvent event) {
  Player viewer = event.getViewer();
  Block block = event.getBlock();

  getLogger().info("Block stopped glowing at: " + block.getLocation());
}
```

---

## Complete Examples

### Treasure Hunt Plugin

```java
public class TreasureHuntPlugin extends DreamPlugin {

  private GlowingService glowingService;

  private final Map<UUID, Set<Block>> treasures = new HashMap<>();

  @Override
  public void onDreamEnable() {
    glowingService = getService(GlowingService.class);

    // Generate treasures
    generateTreasures();
  }

  private void generateTreasures() {
    World world = Bukkit.getWorlds().get(0);

    for (int i = 0; i < 10; i++) {
      int x = (int) (Math.random() * 1000);
      int z = (int) (Math.random() * 1000);
      int y = world.getHighestBlockYAt(x, z);

      Block treasure = world.getBlockAt(x, y, z);
      treasure.setType(Material.GOLD_BLOCK);

      // Make it glow for all players
      for (Player player : Bukkit.getOnlinePlayers()) {
        glowingService.glowBlock(treasure, ChatColor.GOLD, player);

        treasures.computeIfAbsent(player.getUniqueId(), k -> new HashSet<>())
          .add(treasure);
      }
    }
  }

  @EventHandler
  public void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    // Show treasures to new player
    for (Set<Block> blocks : treasures.values()) {
      for (Block treasure : blocks) {
        glowingService.glowBlock(treasure, ChatColor.GOLD, player);
      }
    }
  }

  @EventHandler
  public void onBlockBreak(BlockBreakEvent event) {
    Player player = event.getPlayer();
    Block block = event.getBlock();

    if (block.getType() == Material.GOLD_BLOCK) {
      Set<Block> playerTreasures = treasures.get(player.getUniqueId());

      if (playerTreasures != null && playerTreasures.contains(block)) {
        player.sendMessage(
          Component.text("Treasure found!", NamedTextColor.GOLD)
        );

        // Stop glowing for everyone
        glowingService.stopBlock(block);

        // Remove from tracking
        playerTreasures.remove(block);
      }
    }
  }
}
```

### Target Marking System

```java
public class TargetMarkPlugin extends DreamPlugin {

  private GlowingService glowingService;

  private final Map<UUID, Entity> targets = new HashMap<>();

  public void markTarget(Player marker, Entity target) {
    // Remove old target
    Entity oldTarget = targets.get(marker.getUniqueId());
    if (oldTarget != null) {
      glowingService.stopEntity(oldTarget, marker);
    }

    // Mark new target
    targets.put(marker.getUniqueId(), target);
    glowingService.glowEntity(target, ChatColor.RED, marker);

    marker.sendMessage(
      Component.text("Target marked!", NamedTextColor.RED)
    );
  }

  public void clearTarget(Player marker) {
    Entity target = targets.remove(marker.getUniqueId());

    if (target != null) {
      glowingService.stopEntity(target, marker);
      marker.sendMessage(
        Component.text("Target cleared", NamedTextColor.GRAY)
      );
    }
  }

  @EventHandler
  public void onPlayerInteractEntity(PlayerInteractEntityEvent event) {
    Player player = event.getPlayer();
    Entity entity = event.getRightClicked();

    if (player.isSneaking() && player.getInventory().getItemInMainHand().getType() == Material.COMPASS) {
      markTarget(player, entity);
      event.setCancelled(true);
    }
  }

  @EventHandler
  public void onEntityDeath(EntityDeathEvent event) {
    Entity entity = event.getEntity();

    // Automatically removed by GlowingService
    targets.values().removeIf(target -> target.equals(entity));
  }
}
```

### Ore Highlighter

```java
public class OreHighlighterPlugin extends DreamPlugin {

  
  private GlowingService glowingService;

  private final Set<Material> ORES = Set.of(
    Material.COAL_ORE, Material.DEEPSLATE_COAL_ORE,
    Material.IRON_ORE, Material.DEEPSLATE_IRON_ORE,
    Material.GOLD_ORE, Material.DEEPSLATE_GOLD_ORE,
    Material.DIAMOND_ORE, Material.DEEPSLATE_DIAMOND_ORE,
    Material.EMERALD_ORE, Material.DEEPSLATE_EMERALD_ORE
  );

  public void highlightOres(Player player, int radius) {
    Location center = player.getLocation();
    World world = player.getWorld();

    int highlighted = 0;

    for (int x = -radius; x <= radius; x++) {
      for (int y = -radius; y <= radius; y++) {
        for (int z = -radius; z <= radius; z++) {
          Block block = world.getBlockAt(
            center.getBlockX() + x,
            center.getBlockY() + y,
            center.getBlockZ() + z
          );

          if (ORES.contains(block.getType())) {
            ChatColor color = getOreColor(block.getType());
            glowingService.glowBlock(block, color, 600L, player);
            highlighted++;
          }
        }
      }
    }

    player.sendMessage(
      Component.text("Highlighted " + highlighted + " ores!", NamedTextColor.GOLD)
    );
  }

  private ChatColor getOreColor(Material ore) {
    return switch (ore) {
      case COAL_ORE, DEEPSLATE_COAL_ORE -> ChatColor.DARK_GRAY;
      case IRON_ORE, DEEPSLATE_IRON_ORE -> ChatColor.WHITE;
      case GOLD_ORE, DEEPSLATE_GOLD_ORE -> ChatColor.GOLD;
      case DIAMOND_ORE, DEEPSLATE_DIAMOND_ORE -> ChatColor.AQUA;
      case EMERALD_ORE, DEEPSLATE_EMERALD_ORE -> ChatColor.GREEN;
      default -> ChatColor.WHITE;
    };
  }
}
```

### Team System

```java
public class TeamGlowPlugin extends DreamPlugin {

  private GlowingService glowingService;

  private final Map<String, Set<Player>> teams = new HashMap<>();
  private final Map<String, ChatColor> teamColors = Map.of(
    "red", ChatColor.RED,
    "blue", ChatColor.BLUE,
    "green", ChatColor.GREEN,
    "yellow", ChatColor.YELLOW
  );

  public void addToTeam(Player player, String teamName) {
    teams.computeIfAbsent(teamName, k -> new HashSet<>()).add(player);

    // Make this player glow for teammates
    ChatColor color = teamColors.getOrDefault(teamName, ChatColor.WHITE);
    Set<Player> teammates = teams.get(teamName);

    for (Player teammate : teammates) {
      if (!teammate.equals(player)) {
        glowingService.glowEntity(player, color, teammate);
        glowingService.glowEntity(teammate, color, player);
      }
    }

    player.sendMessage(
      Component.text("Joined team: " + teamName, NamedTextColor.valueOf(color.name()))
    );
  }

  public void removeFromTeam(Player player, String teamName) {
    Set<Player> team = teams.get(teamName);
    if (team == null) return;

    team.remove(player);

    // Stop glowing for all teammates
    for (Player teammate : team) {
      glowingService.stopEntity(player, teammate);
      glowingService.stopEntity(teammate, player);
    }
  }

  @EventHandler
  public void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    // Reapply team glows
    glowingService.reapplyTargetPlayerForAllViewers(player);
  }
}
```

---

## Best Practices

### ✅ Do's

- **Use timed glows** — Prevent permanent glows with duration parameter
- **Clean up on disable** — Clear glows in `onDreamDisable()`
- **Use events** — Listen to glow events for custom logic
- **Check validity** — Verify entities/blocks are valid before glowing
- **Per-viewer control** — Use viewer-specific glows for better UX
- **Use appropriate colors** — Match colors to entity/block types
- **Handle edge cases** — Entity death, block breaks, player quits

### ❌ Don'ts

- **Don't glow AIR blocks** — Check `block.getType() != Material.AIR`
- **Don't forget to stop** — Always stop glows when done
- **Don't glow invalid entities** — Check `entity.isValid()`
- **Don't overuse** — Too many glows can be distracting
- **Don't mix with vanilla glowing** — Use only GlowingService
- **Don't leak memory** — Clean up tracking maps

---

## API Reference

### GlowingService Methods

| Method | Description |
|--------|-------------|
| `glowEntity(entity, color, viewers...)` | Make entity glow permanently |
| `glowEntity(entity, color, ticks, viewers...)` | Make entity glow for duration |
| `stopEntity(entity, viewers...)` | Stop entity glowing |
| `glowBlock(block, color, viewers...)` | Make block glow permanently |
| `glowBlock(block, color, ticks, viewers...)` | Make block glow for duration |
| `stopBlock(block, viewers...)` | Stop block glowing |
| `clearForViewer(viewer)` | Clear all glows for viewer |
| `reapplyForViewer(viewer)` | Reapply all glows for viewer |
| `reapplyTargetPlayerForAllViewers(target)` | Reapply player glow for all viewers |
| `getGlowingEntities(viewer)` | Get all glowing entities for viewer |
| `getGlowingBlocks(viewer)` | Get all glowing blocks for viewer |

### Available Colors

```java
ChatColor.RED          // Red
ChatColor.BLUE         // Blue
ChatColor.GREEN        // Green
ChatColor.YELLOW       // Yellow
ChatColor.AQUA         // Aqua/Cyan
ChatColor.GOLD         // Gold/Orange
ChatColor.LIGHT_PURPLE // Light Purple
ChatColor.WHITE        // White
ChatColor.GRAY         // Gray
ChatColor.DARK_GRAY    // Dark Gray
ChatColor.DARK_RED     // Dark Red
ChatColor.DARK_BLUE    // Dark Blue
ChatColor.DARK_GREEN   // Dark Green
ChatColor.DARK_AQUA    // Dark Aqua
ChatColor.DARK_PURPLE  // Dark Purple
ChatColor.BLACK        // Black (invisible)
```

---

## Next Steps

- 📦 **[Services](Services)** — Inject GlowingService
- 🎯 **[Event](Event)** — Listen to glowing events
- ⚡ **[Scheduler](Scheduler)** — Schedule timed glows
