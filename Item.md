# ⚔️ Item Module (`dreamapi-item`)

The `item` module provides a comprehensive toolset for creating, modifying, registering, and managing custom items in Minecraft Paper 26.1.2+. It includes specialized fluent builders, an annotated registry system (`@DreamItem`), and action dispatchers.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-item:0.6.0")
```

---

## 📚 Specialized Deep Dives

For exhaustive guides on specific sub-systems:
- **[Item Builders Guide](Item-Builders)** — Complete documentation for `ItemBuilder`, `SkullBuilder`, `PotionBuilder`, `BannerBuilder`, and `FireworkBuilder`.
- **[Item Registry Guide](Item-Registry)** — Detailed setup for `@DreamItem`, persistent data containers (PDC), cooldowns, and click handlers.

---

## 🔨 Fluent `ItemBuilder`

Build complex items with Adventure components, custom model data, enchantments, and item flags in a single chained call:

```java
import fr.dreamin.dreamapi.api.item.ItemBuilder;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import net.kyori.adventure.text.format.TextDecoration;
import org.bukkit.Material;
import org.bukkit.enchantments.Enchantment;
import org.bukkit.inventory.ItemFlag;
import org.bukkit.inventory.ItemStack;

final ItemStack excalibur = new ItemBuilder(Material.NETHERITE_SWORD)
    .setName(Component.text("Excalibur", NamedTextColor.GOLD, TextDecoration.BOLD))
    .setLore(
        Component.empty(),
        Component.text("Forged in celestial light.", NamedTextColor.GRAY),
        Component.text("Deals +25 True Damage.", NamedTextColor.RED)
    )
    .addEnchantment(Enchantment.SHARPNESS, 6)
    .addEnchantment(Enchantment.UNBREAKING, 3)
    .addItemFlags(ItemFlag.HIDE_ENCHANTS, ItemFlag.HIDE_ATTRIBUTES)
    .setCustomModelData(1001)
    .setUnbreakable(true)
    .build();
```

---

## 🏷️ Custom Item Registration (`@DreamItem`)

Register custom items with automatic event handling and persistent data container (PDC) tracking:

```java
package com.example.plugin.items;

import fr.dreamin.dreamapi.api.item.annotations.DreamItem;
import fr.dreamin.dreamapi.api.item.builder.ItemBuilder;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.event.player.PlayerInteractEvent;
import org.bukkit.inventory.ItemStack;

@DreamItem(id = "grappling_hook", name = "Grappling Hook")
public class GrapplingHookItem {

    public ItemStack create() {
        return new ItemBuilder(Material.FISHING_ROD)
            .setName(Component.text("Grappling Hook", NamedTextColor.AQUA))
            .setCustomModelData(501)
            .build();
    }

    public void onRightClick(final Player player, final PlayerInteractEvent event) {
        final var target = player.getTargetBlockExact(30);
        if (target != null) {
            player.setVelocity(target.getLocation().toVector().subtract(player.getLocation().toVector()).normalize().multiply(1.8));
            player.sendMessage(Component.text("Whoosh!", NamedTextColor.GREEN));
        }
    }
}
```

---

## 🗃️ `ItemRegistryService`

The `ItemRegistryService` manages custom item definitions and validates item interaction events automatically:

```java
import fr.dreamin.dreamapi.api.item.service.ItemRegistryService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var registry = DreamPlugin.getService(ItemRegistryService.class);

// Register annotated custom items
registry.registerItem(new GrapplingHookItem());

// Retrieve registered items by unique ID
final var hook = registry.getItem("grappling_hook").orElseThrow();
player.getInventory().addItem(hook.create());
```

---

## 🛠️ Administration Commands

- `/itemregistry` (`ItemRegistryCmd`): In-game administration command to inspect registered custom items, grant them to players, or verify PDC tags.
