# 📦 Item Registry

Register custom items with unique IDs and event handlers for advanced functionality.

---

## Overview

The **ItemRegistryService** allows you to create items that:
- Have unique IDs tracked via NBT
- Respond to player interactions (clicks, drops, equips, etc.)
- Persist across server restarts
- Can be grouped by tags
- Maintain custom behaviors independent of their appearance

This is perfect for RPG items, custom tools, quest items, and any item needing special functionality.

---

## Table of Contents

- [Getting Started](#getting-started)
- [ItemDefinition](#itemdefinition)
- [Item Actions](#item-actions)
- [Item Handlers](#item-handlers)
- [Item Tags](#item-tags)
- [Registration Methods](#registration-methods)
- [Registry Operations](#registry-operations)
- [Advanced Examples](#advanced-examples)
- [Best Practices](#best-practices)

---

## Getting Started

### Accessing the Service

```java
import fr.dreamin.dreamapi.api.item.ItemRegistryService;

public class MyPlugin extends DreamPlugin {

  @Override
  public void onDreamEnable() {
    ItemRegistryService itemRegistry = getService(ItemRegistryService.class);
  }
}
```

### Why Use Item Registry?

**Without Registry:**
```java
// ❌ Can't distinguish from regular diamonds
ItemStack diamond = new ItemStack(Material.DIAMOND);
player.getInventory().addItem(diamond);
// No way to add special behavior!
```

**With Registry:**
```java
// ✅ Tracked custom item with unique behavior
ItemDefinition magicDiamond = ItemDefinition.builder()
  .id("magic_diamond")
  .item(new ItemStack(Material.DIAMOND))
  .handler(ItemAction.RIGHT_CLICK, ctx -> {
    ctx.player().sendMessage("✨ Magic happens!");
    return false;
  })
  .build();

itemRegistry.register(magicDiamond);
ItemStack item = itemRegistry.getItem("magic_diamond");
```

---

## ItemDefinition

An `ItemDefinition` describes a custom item with its ID, ItemStack, tags, and event handlers.

### Basic Definition

```java
import fr.dreamin.dreamapi.api.item.ItemDefinition;

ItemDefinition apple = ItemDefinition.builder()
  .id("healing_apple")
  .item(new ItemBuilder(Material.APPLE)
    .setName(Component.text("Healing Apple", NamedTextColor.RED))
    .build()
  )
  .build();

itemRegistry.register(apple);
```

### With Event Handler

```java
ItemDefinition teleportStick = ItemDefinition.builder()
  .id("teleport_stick")
  .item(new ItemBuilder(Material.STICK)
    .setName(Component.text("Teleport Stick", NamedTextColor.AQUA))
    .setLore(Component.text("Right-click to teleport", NamedTextColor.GRAY))
    .build())
  .handler(ItemAction.RIGHT_CLICK, ctx -> {
    Block target = ctx.player().getTargetBlock(null, 100);
    ctx.player().teleport(target.getLocation().add(0, 1, 0));
    ctx.player().sendMessage(Component.text("Teleported!"));
    return true; // Cancel the event
  })
  .build();

itemRegistry.register(teleportStick);
```

### With Multiple Handlers

```java
ItemDefinition multiTool = ItemDefinition.builder()
  .id("multi_tool")
  .item(new ItemBuilder(Material.DIAMOND_PICKAXE)
    .setName(Component.text("Multi-Tool", NamedTextColor.GOLD))
    .build())
  .handler(ItemAction.RIGHT_CLICK, ctx -> {
    ctx.player().sendMessage(Component.text("Right-clicked!"));
    return false;
  })
  .handler(ItemAction.LEFT_CLICK, ctx -> {
    ctx.player().sendMessage(Component.text("Left-clicked!"));
    return false;
  })
  .handler(ItemAction.DROP, ctx -> {
    ctx.player().sendMessage(Component.text("Cannot drop this item!"));
    return true; // Cancel drop
  })
  .build();
```

---

## Item Actions

`ItemAction` enum defines all possible interactions:

### Click Actions

| Action | Description |
|--------|-------------|
| `RIGHT_CLICK` | Any right-click |
| `RIGHT_CLICK_AIR` | Right-click in air |
| `RIGHT_CLICK_BLOCK` | Right-click on block |
| `RIGHT_CLICK_ENTITY` | Right-click on entity |
| `LEFT_CLICK` | Any left-click |
| `LEFT_CLICK_AIR` | Left-click in air |
| `LEFT_CLICK_BLOCK` | Left-click on block |
| `LEFT_CLICK_ENTITY` | Left-click on entity |

### Shift Click Actions

| Action | Description |
|--------|-------------|
| `SHIFT_RIGHT_CLICK` | Shift + right-click |
| `SHIFT_RIGHT_CLICK_AIR` | Shift + right-click in air |
| `SHIFT_RIGHT_CLICK_BLOCK` | Shift + right-click on block |
| `SHIFT_RIGHT_CLICK_ENTITY` | Shift + right-click on entity |
| `SHIFT_LEFT_CLICK` | Shift + left-click |
| `SHIFT_LEFT_CLICK_AIR` | Shift + left-click in air |
| `SHIFT_LEFT_CLICK_BLOCK` | Shift + left-click on block |
| `SHIFT_LEFT_CLICK_ENTITY` | Shift + left-click on entity |

### Item Management

| Action | Description |
|--------|-------------|
| `DROP` | Q key pressed |
| `SWAP` | F key pressed (swap hands) |
| `SHIFT_SWAP` | Shift + F |
| `PICKUP` | Item picked up |

### Equipment

| Action | Description |
|--------|-------------|
| `SET_ARMOR` | Item equipped as armor |
| `REMOVE_ARMOR` | Item removed from armor slot |

### Combat

| Action | Description |
|--------|-------------|
| `ATTACK` | Attack entity |
| `INTERACT_ENTITY` | Interact with entity |

### Consumption

| Action | Description |
|--------|-------------|
| `EAT` | Eat food item |
| `CONSUME` | Consume potion |

### Special

| Action | Description |
|--------|-------------|
| `INTERACT_MODELENGINE` | ModelEngine entity interaction |
| `ATTACK_MODELENGINE` | ModelEngine entity attack |

---

## Item Handlers

Handlers are functions that execute when an action occurs.

### Handler Signature

```java
@FunctionalInterface
public interface ItemHandler {
  /**
  * Handle the item action
  * @param ctx Context containing player, item, etc.
  * @return true to cancel the event, false to allow it
  */
  boolean handle(ItemContext ctx);
}
```

### ItemContext API

```java
public interface ItemContext {
  Player player();              // The player using the item
  ItemStack item();             // The ItemStack being used
  String itemId();              // The registered item ID
  RegisteredItem registeredItem(); // Full registered item data
}
```

### Simple Handler

```java
.handler(ItemAction.RIGHT_CLICK, ctx -> {
  ctx.player().sendMessage(Component.text("You used the item!"));
  return false; // Don't cancel event
})
```

### Handler with Return Value

```java
.handler(ItemAction.DROP, ctx -> {
  if (ctx.player().hasPermission("items.drop")) {
    return false; // Allow drop
  } else {
    ctx.player().sendMessage(Component.text("You can't drop this!"));
    return true; // Cancel drop
  }
})
```

### Handler with Item Damage

```java
.handler(ItemAction.RIGHT_CLICK, ctx -> {
  ItemStack item = ctx.item();

  // Damage the item by 1
  item.damage(1, ctx.player());

  // Check if broken
  if (item.getType() == Material.AIR) {
    ctx.player().sendMessage(Component.text("Your item broke!"));
  } else {
    ctx.player().sendMessage(Component.text("Ability used!"));
  }

  return false;
})
```

### Handler with Cooldown

```java
public class CooldownHandler {
  private final Map<UUID, Long> cooldowns = new HashMap<>();
  private final long cooldownMs = 3000; // 3 seconds

  public ItemHandler create() {
    return ctx -> {
      Player player = ctx.player();
      UUID uuid = player.getUniqueId();
      long now = System.currentTimeMillis();

      // Check cooldown
      if (cooldowns.containsKey(uuid)) {
        long lastUse = cooldowns.get(uuid);
        long remaining = cooldownMs - (now - lastUse);

        if (remaining > 0) {
          player.sendMessage(Component.text("Cooldown: " + (remaining / 1000) + "s"));
          return true;
        }
      }

      // Execute action
      player.sendMessage(Component.text("Ability activated!"));
      cooldowns.put(uuid, now);

      return false;
    };
  }
}

// Usage
.handler(ItemAction.RIGHT_CLICK, new CooldownHandler().create())
```

---

## Item Tags

Tags group items for batch operations.

### Creating Tags

```java
import fr.dreamin.dreamapi.api.item.ItemTag;

ItemTag weaponTag = ItemTag.of("WEAPON");
ItemTag armorTag = ItemTag.of("ARMOR");
ItemTag questTag = ItemTag.of("QUEST_ITEM");
ItemTag consumableTag = ItemTag.of("CONSUMABLE");
```

### Using Tags in Definitions

```java
ItemDefinition sword = ItemDefinition.builder()
  .id("legendary_sword")
  .tag(weaponTag)
  .tag(questTag)  // Can have multiple tags
  .item(...)
  .build();
```

### Query by Tag

```java
// Get all weapons
Collection<RegisteredItem> weapons = itemRegistry.getAllRegisteredItems(weaponTag);

// Get weapon ItemStacks
Collection<ItemStack> weaponStacks = itemRegistry.getAllRegisteredItemStacks(weaponTag);
```

### Add Handler to Tag

```java
// Add handler to ALL items with this tag
itemRegistry.addHandler(weaponTag, ItemAction.ATTACK, ctx -> {
  ctx.player().sendMessage(Component.text("⚔ Critical Strike!"));
  // Deal extra damage
  return false;
});
```

---

## Registration Methods

### Manual Registration

```java
ItemDefinition item = ItemDefinition.builder()
  .id("my_item")
  .item(...)
  .build();

itemRegistry.register(item);
```

### Batch Registration

```java
List<ItemDefinition> items = List.of(
  createSword(),
  createBow(),
  createArmor()
);

itemRegistry.registers(items);
```

### Using @DreamItem Annotation

#### Factory Methods

```java
public final class MyItemFactory {

  @DreamItem()
  public ItemDefinition magicApple() {
    return ItemDefinition.builder()
      .id("magic_apple")
      .item(new ItemBuilder(Material.APPLE)
        .setName(Component.text("Magic Apple", NamedTextColor.LIGHT_PURPLE))
        .build())
      .handler(ItemAction.EAT, ctx -> {
        ctx.player().addPotionEffect(new PotionEffect(
          PotionEffectType.REGENERATION, 200, 1
        ));
        return false;
      })
      .build();
  }

  @DreamItem()
  public ItemDefinition teleportStick() {
    return ItemDefinition.builder()
      .id("teleport_stick")
      .item(...)
            .handler(ItemAction.RIGHT_CLICK, ...)
            .build();
  }
}
```

#### Supplier Classes

```java
@DreamItem()
public final class MagicSword implements ItemDefinitionSupplier {

  @Override
  public ItemDefinition get() {
    return ItemDefinition.builder()
      .id("magic_sword")
      .tag(ItemTag.of("WEAPON"))
      .item(new ItemBuilder(Material.DIAMOND_SWORD)
        .setName(Component.text("Magic Sword", NamedTextColor.GOLD))
        .build())
      .handler(ItemAction.ATTACK, ctx -> {
        // Lightning on hit
        ctx.player().getWorld().strikeLightningEffect(
          ctx.player().getLocation()
        );
        return false;
      })
      .handler(ItemAction.DROP, ctx -> {
        ctx.player().sendMessage(Component.text("Cannot drop quest item!"));
        return true;
      })
      .build();
  }
}
```

#### Scan and Register

```java
@Override
public void onPluginEnable() {
  ItemRegistryService itemRegistry = getService(ItemRegistryService.class);

  // Automatically scan package and register all @DreamItem items
  itemRegistry.scanAndRegister("fr.myplugin.items");
}
```

---

## Registry Operations

### Check if Registered

```java
// By ID
if (itemRegistry.isRegistered("magic_sword")) {
  // Item exists
}

// By ItemStack
ItemStack item = player.getInventory().getItemInMainHand();
if (itemRegistry.isRegistered(item)) {
  // This is a registered custom item
}
```

### Get Registered Item

```java
// By ID
RegisteredItem registered = itemRegistry.get("magic_sword");
if (registered != null) {
  String id = registered.getId();
  ItemStack item = registered.getItem();
}

// By ItemStack
ItemStack heldItem = player.getInventory().getItemInMainHand();
RegisteredItem registered = itemRegistry.get(heldItem);
if (registered != null) {
  player.sendMessage(Component.text("You're holding: " + registered.getI()));
}
```

### Get ItemStack by ID

```java
ItemStack item = itemRegistry.getItem("magic_sword");
if (item != null) {
  player.getInventory().addItem(item);
}
```

### Get All Items

```java
Collection<RegisteredItem> allItems = itemRegistry.getAllRegisteredItems();
Collection<ItemStack> allStacks = itemRegistry.getAllRegisteredItemStacks();
```

### Add Handler After Registration

```java
// Add handler to specific item
itemRegistry.addHandler("magic_sword", ItemAction.RIGHT_CLICK, ctx -> {
  ctx.player().sendMessage(Component.text("New handler!"));
  return false;
});

// Add handler to all items with tag
ItemTag weaponTag = ItemTag.of("WEAPON");
itemRegistry.addHandler(weaponTag, ItemAction.ATTACK, ctx -> {
  // All weapons get this handler
  return false;
});
```

---

## Advanced Examples

### Custom Armor with Effects

```java
@DreamItem()
public ItemDefinition nightVisionHelmet() {
  return ItemDefinition.builder()
    .id("night_vision_helmet")
    .tag(ItemTag.of("ARMOR"))
    .item(new ItemBuilder(Material.DIAMOND_HELMET)
      .setName(Component.text("Helmet of Night Vision", NamedTextColor.AQUA))
      .setEquipSlot(EquipmentSlot.HEAD)
      .build())
    .handler(ItemAction.SET_ARMOR, ctx -> {
      // Give night vision when equipped
      ctx.player().addPotionEffect(new PotionEffect(
        PotionEffectType.NIGHT_VISION,
        Integer.MAX_VALUE,
        0,
        false,
        false
      ));
      ctx.player().sendMessage(Component.text("You can see in the dark!"));
      return false;
    })
    .handler(ItemAction.REMOVE_ARMOR, ctx -> {
      // Remove night vision when unequipped
      ctx.player().removePotionEffect(PotionEffectType.NIGHT_VISION);
      ctx.player().sendMessage(Component.text("Darkness returns..."));
      return false;
    })
    .build();
}
```

### Consumable with Charges

```java
@DreamItem()
public ItemDefinition healingPotion() {
  return ItemDefinition.builder()
    .id("healing_potion_charged")
    .tag(ItemTag.of("CONSUMABLE"))
    .item(new ItemBuilder(Material.POTION)
      .setName(Component.text("Healing Potion (3 charges)", NamedTextColor.RED))
      .build())
    .handler(ItemAction.RIGHT_CLICK, ctx -> {
      ItemStack item = ctx.item();
      ItemMeta meta = item.getItemMeta();
      PersistentDataContainer pdc = meta.getPersistentDataContainer();

      // Get or initialize charges
      NamespacedKey chargeKey = new NamespacedKey(plugin, "charges");
      int charges = pdc.getOrDefault(chargeKey, PersistentDataType.INTEGER, 3);

      if (charges <= 0) {
        ctx.player().sendMessage(Component.text("No charges left!"));
        return true;
      }

      // Use one charge
      charges--;
      pdc.set(chargeKey, PersistentDataType.INTEGER, charges);
      meta.displayName(Component.text("Healing Potion (" + charges + " charges)", NamedTextColor.RED));
      item.setItemMeta(meta);

      // Heal player
      Player player = ctx.player();
      player.setHealth(Math.min(
        player.getHealth() + 10,
        player.getMaxHealth()
      ));
      player.sendMessage(Component.text("+5 ❤", NamedTextColor.RED));

      // Remove if depleted
      if (charges == 0) {
        item.setAmount(0);
        player.sendMessage(Component.text("Potion depleted!"));
      }

      return true;
    })
    .build();
}
```

### Multi-Function Tool

```java
@DreamItem()
public ItemDefinition swissTool() {
  return ItemDefinition.builder()
    .id("swiss_tool")
    .tag(ItemTag.of("TOOL"))
    .item(new ItemBuilder(Material.DIAMOND_PICKAXE)
      .setName(Component.text("Swiss Army Tool", NamedTextColor.AQUA))
      .setLore(
        Component.empty(),
        Component.text("Left-click: Mine quickly", NamedTextColor.GRAY),
        Component.text("Right-click: Place torch", NamedTextColor.GRAY),
        Component.text("Shift-click: Teleport", NamedTextColor.GRAY)
      )
      .build())
    .handler(ItemAction.LEFT_CLICK_BLOCK, ctx -> {
      // Fast mining
      Block block = ctx.player().getTargetBlock(null, 5);
      block.breakNaturally(ctx.item());
      return false;
    })
    .handler(ItemAction.RIGHT_CLICK_BLOCK, ctx -> {
      // Place torch
      Block block = ctx.player().getTargetBlock(null, 5);
      Block above = block.getRelative(BlockFace.UP);
      if (above.getType() == Material.AIR) {
        above.setType(Material.TORCH);
        ctx.player().sendMessage(Component.text("Torch placed!"));
      }
      return true;
    })
    .handler(ItemAction.SHIFT_RIGHT_CLICK, ctx -> {
      // Teleport to target block
      Block target = ctx.player().getTargetBlock(null, 50);
      ctx.player().teleport(target.getLocation().add(0, 1, 0));
      ctx.player().sendMessage(Component.text("Teleported!"));
      return true;
    })
    .build();
}
```

### Quest Item

```java
@DreamItem()
public ItemDefinition questScroll() {
  return ItemDefinition.builder()
    .id("dragon_quest_scroll")
    .tag(ItemTag.of("QUEST_ITEM"))
    .item(new ItemBuilder(Material.PAPER)
      .setName(Component.text("Dragon Quest Scroll", NamedTextColor.GOLD))
      .setLore(
        Component.empty(),
        Component.text("Quest: Slay the Dragon", NamedTextColor.YELLOW),
        Component.text("Reward: 1000 gold", NamedTextColor.YELLOW),
        Component.empty(),
        Component.text("Right-click to track", NamedTextColor.GRAY)
      )
      .build())
    .handler(ItemAction.RIGHT_CLICK, ctx -> {
      Player player = ctx.player();
      player.sendMessage(Component.text("Quest tracked: Slay the Dragon"));
      // Your quest tracking logic here
      return true;
    })
    .handler(ItemAction.DROP, ctx -> {
      ctx.player().sendMessage(Component.text("Quest items cannot be dropped!"));
      return true; // Prevent drop
    })
    .handler(ItemAction.PICKUP, ctx -> {
      ctx.player().sendMessage(Component.text("Quest item acquired!"));
      return false;
    })
    .build();
}
```

---

## Complete Plugin Example

```java
public class CustomItemsPlugin extends DreamPlugin {

  private ItemRegistryService itemRegistry;

  @Override
  public void onDreamEnable() {
    // Get service
    itemRegistry = getService(ItemRegistryService.class);

    // Register items
    registerCustomItems();

    // Register commands
    registerCommand(new GiveCustomItemCommand(itemRegistry));
  }

  private void registerCustomItems() {

    // Register manually
    itemRegistry.register(createMagicWand());
    itemRegistry.register(createHealingApple());
  }

  private ItemDefinition createMagicWand() {
    return ItemDefinition.builder()
      .id("magic_wand")
      .tag(ItemTag.of("MAGIC"))
      .item(new ItemBuilder(Material.BLAZE_ROD)
        .setName(Component.text("Magic Wand", NamedTextColor.LIGHT_PURPLE))
        .setLore(Component.text("Cast powerful spells!", NamedTextColor.GRAY))
        .setEnchantGlint(true)
        .build())
      .handler(ItemAction.RIGHT_CLICK, ctx -> {
        Player player = ctx.player();
        Location loc = player.getEyeLocation();
        Vector dir = loc.getDirection().multiply(2);

        player.getWorld().spawnParticle(
          Particle.FIREWORKS_SPARK,
          loc,
          50,
          dir.getX(), dir.getY(), dir.getZ()
        );

        player.playSound(player.getLocation(), Sound.ENTITY_FIREWORK_ROCKET_LAUNCH, 1f, 1.5f);
        player.sendMessage(Component.text("✨ Sparkles!"));

        return true;
      })
      .build();
  }

  private ItemDefinition createHealingApple() {
    return ItemDefinition.builder()
      .id("healing_apple")
      .tag(ItemTag.of("CONSUMABLE"))
      .item(new ItemBuilder(Material.APPLE)
        .setName(Component.text("Healing Apple", NamedTextColor.RED))
        .setEnchantGlint(true)
        .build())
      .handler(ItemAction.EAT, ctx -> {
        ctx.player().addPotionEffect(new PotionEffect(
          PotionEffectType.REGENERATION,
          100,
          1
        ));
        ctx.player().sendMessage(Component.text("You feel regenerated!"));
        return false;
      })
      .build();
  }
}

// Give command
public class GiveCustomItemCommand extends Command {
  private final @NotNull ItemRegistryService itemRegistry;

  @CommandDescription("Give Items")
  @CommandMethod("givecustomitem <item_id>")
  @CommandPermission("myplugin.cmd.giveitem")
  private void giveItem(CommandSender sender, @Argument("item_id") String itemId) {
    if (!(sender instanceof Player player)) return;
  
    ItemStack item = getService(ItemRegistryService.class).getItem(itemId);
    if (item == null) {
      player.sendMessage(("Item not found: " + itemId));
      return;
    }

    player.getInventory().addItem(item);
    player.sendMessage(Component.text("Give custom item: " + itemId)));

  }
}
```

---

## Best Practices

### ✅ Do's

- **Use unique IDs** — `"magic_sword"` not `"sword1"`
- **Document handlers** — Add lore explaining functionality
- **Use tags** — Organize items by category
- **Cache ItemStacks** — Don't call `getItem()` repeatedly
- **Return true to cancel** — Prevent default behavior when needed
- **Test edge cases** — Item breaking, inventory full, etc.
- **Use NBT wisely** — Store item-specific data (charges, cooldowns)

### ❌ Don'ts

- **Don't use generic IDs** — Avoid conflicts with other plugins
- **Don't forget registration** — Items must be registered in `onPluginEnable()`
- **Don't create items in loops** — Cache and clone instead
- **Don't ignore return values** — They control event cancellation
- **Don't store player data in ItemDefinition** — Use per-player maps
- **Don't skip null checks** — Always validate ItemStacks and players

---

## Performance Tips

### Cache Registered Items

```java
public class ItemManager {
    private final Map<String, ItemStack> cache = new HashMap<>();
    private final ItemRegistryService registry;

    public ItemStack getCached(String id) {
        return cache.computeIfAbsent(id, registry::getItem);
    }
}
```

### Clone for Distribution

```java
ItemStack template = itemRegistry.getItem("magic_sword");

for (Player player : players) {
    player.getInventory().addItem(template.clone());
}
```

---

## Next Steps

- 🔧 **[Item Builders](Item-Builders)** — Create beautiful ItemStacks
- 🖼️ **[GUI](GUI-API)** — Use custom items in GUIs
- ⚙️ **[Config](Config-API)** — Load items from config
- 🎯 **[Event](Event-API)** — Create custom item events
