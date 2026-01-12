# 🔧 Item Builders

Create beautiful custom items with powerful builder classes.

---

## Overview

The **Item Builder** system provides fluent builders for creating ItemStacks with:
- Display names and lore (Adventure Components)
- Enchantments and item flags
- Custom model data
- Durability and unbreakable flag
- NBT data
- Specialized builders for skulls, potions, banners, and leather armor

---

## Table of Contents

- [ItemBuilder](#itembuilder)
- [SkullBuilder](#skullbuilder)
- [PotionBuilder](#potionbuilder)
- [BannerBuilder](#bannerbuilder)
- [Leather Armor](#leather-armor)
- [Advanced Techniques](#advanced-techniques)
- [Best Practices](#best-practices)

---

## ItemBuilder

The base builder for creating custom items.

### Basic Creation

```java
import fr.dreamin.dreamapi.core.item.builder.ItemBuilder;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;

ItemStack sword = new ItemBuilder(Material.DIAMOND_SWORD)
    .setName(Component.text("Legendary Sword", NamedTextColor.GOLD))
    .setLore(
        Component.empty(),
        Component.text("A powerful weapon", NamedTextColor.GRAY)
    )
    .build();

player.getInventory().addItem(sword);
```

### From Existing Item

```java
ItemStack existing = player.getInventory().getItemInMainHand();

ItemStack modified = new ItemBuilder(existing)
    .setName(Component.text("Modified Item", NamedTextColor.BLUE))
    .addLore(Component.text("Additional line", NamedTextColor.GREEN))
    .build();
```

---

## Display Name and Lore

### Setting Name

```java
new ItemBuilder(Material.DIAMOND)
    .setName(Component.text("✦ Rare Diamond ✦", NamedTextColor.AQUA))
    .build();
```

### Setting Lore

```java
new ItemBuilder(Material.BOOK)
    .setName(Component.text("Quest Book", NamedTextColor.GOLD))
    .setLore(
        Component.text("Chapter 1: The Beginning", NamedTextColor.GRAY),
        Component.text("Chapter 2: The Journey", NamedTextColor.GRAY),
        Component.empty(),
        Component.text("Click to read!", NamedTextColor.YELLOW)
    )
    .build();
```

### Adding Lore Lines

```java
ItemBuilder builder = new ItemBuilder(Material.PAPER)
    .setName(Component.text("Document", NamedTextColor.YELLOW));

// Add individual lines
builder.addLore(Component.text("Line 1", NamedTextColor.GRAY));
builder.addLore(Component.text("Line 2", NamedTextColor.GRAY));

// Add multiple lines at once
List<Component> additionalLore = List.of(
    Component.text("Line 3", NamedTextColor.GRAY),
    Component.text("Line 4", NamedTextColor.GRAY)
);
builder.addLore(additionalLore);

ItemStack item = builder.build();
```

---

## Enchantments

### Adding Enchantments

```java
new ItemBuilder(Material.DIAMOND_SWORD)
    .setName(Component.text("Excalibur", NamedTextColor.GOLD))
    .addEnchant(Enchantment.SHARPNESS, 5)
    .addEnchant(Enchantment.UNBREAKING, 3)
    .addEnchant(Enchantment.FIRE_ASPECT, 2)
    .build();
```

### Removing Enchantments

```java
new ItemBuilder(enchantedItem)
    .removeEnchant(Enchantment.SHARPNESS)
    .build();
```

---

## Item Flags and Attributes

### Hide Item Information

```java
new ItemBuilder(Material.DIAMOND_CHESTPLATE)
    .setName(Component.text("Mystic Armor", NamedTextColor.AQUA))
    .setHideToolType(true)        // Hide "When on body:" attributes
    .build();
```

### Specific Item Flags

```java
new ItemBuilder(Material.POTION)
    .addItemFlag(ItemFlag.HIDE_POTION_EFFECTS)
    .addItemFlag(ItemFlag.HIDE_ATTRIBUTES)
    .build();
```

### Glow Effect

```java
new ItemBuilder(Material.STICK)
    .setName(Component.text("Magic Wand", NamedTextColor.LIGHT_PURPLE))
    .setEnchantGlint(true)  // Adds glow without actual enchantment
    .build();
```

---

## Durability and Unbreakable

### Set Damage/Durability

```java
new ItemBuilder(Material.IRON_SWORD)
    .setDamage(50)  // Set damage value (reduces durability)
    .build();
```

### Unbreakable Items

```java
new ItemBuilder(Material.DIAMOND_PICKAXE)
    .setName(Component.text("Infinite Pickaxe", NamedTextColor.YELLOW))
    .setUnbreakable(true)
    .setHideToolType(true)  // Hide the unbreakable text
    .build();
```

---

## Custom Model Data

For use with resource packs:

```java
new ItemBuilder(Material.DIAMOND)
    .setName(Component.text("Special Gem", NamedTextColor.LIGHT_PURPLE))
    .addCustomModelData(1001)  // Requires resource pack with custom model
    .build();
```

---

## Amount and Material

### Set Amount

```java
new ItemBuilder(Material.DIAMOND)
    .setAmount(64)
    .build();
```

### Change Material

```java
new ItemBuilder(Material.STONE)
    .setType(Material.DIAMOND)
    .build();
```

---

## Equipment Slot

Specify which slot an item can be equipped in:

```java
new ItemBuilder(Material.EMERALD)
    .setName(Component.text("Emerald Hat", NamedTextColor.GREEN))
    .setEquipSlot(EquipmentSlot.HEAD)  // Can be worn as helmet
    .build();
```

---

## SkullBuilder

Specialized builder for player heads and custom skull textures.

### Player Head

```java
import fr.dreamin.dreamapi.core.item.builder.SkullBuilder;

// From Player object
ItemStack playerHead = new SkullBuilder(player)
    .setName(Component.text(player.getName() + "'s Head", NamedTextColor.YELLOW))
    .build();

// From player name
ItemStack namedHead = new SkullBuilder("Notch")
    .setName(Component.text("Notch's Head", NamedTextColor.GOLD))
    .build();
```

### Custom Texture (Base64)

```java
String texture = "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYWJjMTIzLi4uIn19fQ==";

ItemStack customHead = new SkullBuilder(texture)
    .setName(Component.text("Custom Head", NamedTextColor.AQUA))
    .setLore(Component.text("A unique skull", NamedTextColor.GRAY))
    .build();
```

---

## PotionBuilder

Create potions with effects.

### Basic Potion

```java
import fr.dreamin.dreamapi.core.item.builder.PotionBuilder;

ItemStack healingPotion = new PotionBuilder(PotionType.INSTANT_HEAL)
    .setName(Component.text("Healing Potion", NamedTextColor.RED))
    .build();
```

### Splash and Lingering Potions

```java
// Splash potion
ItemStack splash = new PotionBuilder(Material.SPLASH_POTION)
    .setBasePotionType(PotionType.STRONG_STRENGTH)
    .setName(Component.text("Splash Strength", NamedTextColor.DARK_RED))
    .build();

// Lingering potion
ItemStack lingering = new PotionBuilder(Material.LINGERING_POTION)
    .setBasePotionType(PotionType.LONG_INVISIBILITY)
    .setName(Component.text("Lingering Invisibility", NamedTextColor.GRAY))
    .build();
```

### Custom Potion Effects

```java
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;

ItemStack superPotion = new PotionBuilder(Material.POTION)
    .setName(Component.text("Super Potion", NamedTextColor.GOLD))
    .addEffect(new PotionEffect(PotionEffectType.STRENGTH, 600, 1))      // Strength II for 30s
    .addEffect(new PotionEffect(PotionEffectType.SPEED, 600, 1))         // Speed II for 30s
    .addEffect(new PotionEffect(PotionEffectType.REGENERATION, 200, 2))  // Regen III for 10s
    .setColor(Color.fromRGB(255, 215, 0))  // Gold color
    .build();
```

### Potion Color

```java
new PotionBuilder(Material.POTION)
    .setName(Component.text("Rainbow Potion", NamedTextColor.LIGHT_PURPLE))
    .setColor(Color.fromRGB(255, 105, 180))  // Hot pink
    .build();
```

---

## BannerBuilder

Create custom banners with patterns.

### Basic Banner

```java
import fr.dreamin.dreamapi.core.item.builder.BannerBuilder;
import org.bukkit.block.banner.Pattern;
import org.bukkit.block.banner.PatternType;
import org.bukkit.DyeColor;

ItemStack banner = new BannerBuilder(Material.WHITE_BANNER)
    .setName(Component.text("Kingdom Banner", NamedTextColor.GOLD))
    .addPattern(new Pattern(DyeColor.YELLOW, PatternType.STRIPE_BOTTOM))
    .addPattern(new Pattern(DyeColor.RED, PatternType.STRIPE_TOP))
    .addPattern(new Pattern(DyeColor.BLACK, PatternType.RHOMBUS_MIDDLE))
    .build();
```

### Shield with Banner Pattern

```java
ItemStack shield = new BannerBuilder(Material.SHIELD)
    .setName(Component.text("Knight's Shield", NamedTextColor.BLUE))
    .addPattern(new Pattern(DyeColor.BLUE, PatternType.STRIPE_LEFT))
    .addPattern(new Pattern(DyeColor.BLUE, PatternType.STRIPE_RIGHT))
    .addPattern(new Pattern(DyeColor.WHITE, PatternType.CROSS))
    .build();
```

---

## Leather Armor

Color leather armor pieces.

### Colored Armor

```java
// Predefined colors
ItemStack redChestplate = new ItemBuilder(Material.LEATHER_CHESTPLATE)
    .setName(Component.text("Red Tunic", NamedTextColor.RED))
    .setLeatherArmorColor(Color.RED)
    .build();

// RGB custom colors
ItemStack pinkBoots = new ItemBuilder(Material.LEATHER_BOOTS)
    .setName(Component.text("Pink Boots", NamedTextColor.LIGHT_PURPLE))
    .setLeatherArmorColor(Color.fromRGB(255, 192, 203))
    .build();
```

### Full Armor Set

```java
public class ArmorSets {

    public static ItemStack[] createRainbowSet() {
        return new ItemStack[] {
            new ItemBuilder(Material.LEATHER_HELMET)
                .setName(Component.text("Rainbow Helmet"))
                .setLeatherArmorColor(Color.RED)
                .build(),

            new ItemBuilder(Material.LEATHER_CHESTPLATE)
                .setName(Component.text("Rainbow Chestplate"))
                .setLeatherArmorColor(Color.YELLOW)
                .build(),

            new ItemBuilder(Material.LEATHER_LEGGINGS)
                .setName(Component.text("Rainbow Leggings"))
                .setLeatherArmorColor(Color.GREEN)
                .build(),

            new ItemBuilder(Material.LEATHER_BOOTS)
                .setName(Component.text("Rainbow Boots"))
                .setLeatherArmorColor(Color.BLUE)
                .build()
        };
    }
}
```

---

## Advanced Techniques

### Weapon Builder Utility

```java
public class WeaponFactory {

    public static ItemStack createSword(String name, int sharpness) {
        return new ItemBuilder(Material.DIAMOND_SWORD)
            .setName(Component.text(name, NamedTextColor.GOLD))
            .setLore(
                Component.empty(),
                Component.text("Sharpness: " + sharpness, NamedTextColor.GRAY),
                Component.empty(),
                Component.text("LEGENDARY WEAPON", NamedTextColor.DARK_PURPLE)
            )
            .addEnchant(Enchantment.SHARPNESS, sharpness)
            .addEnchant(Enchantment.UNBREAKING, 3)
            .setEnchantGlint(true)
            .setUnbreakable(true)
            .setHideToolType(true)
            .build();
    }

    public static ItemStack createBow(String name, int power) {
        return new ItemBuilder(Material.BOW)
            .setName(Component.text(name, NamedTextColor.GREEN))
            .setLore(
                Component.empty(),
                Component.text("Power: " + power, NamedTextColor.GRAY),
                Component.text("Infinity: Enabled", NamedTextColor.GREEN),
                Component.empty(),
                Component.text("LEGENDARY BOW", NamedTextColor.DARK_PURPLE)
            )
            .addEnchant(Enchantment.POWER, power)
            .addEnchant(Enchantment.INFINITY, 1)
            .addEnchant(Enchantment.UNBREAKING, 3)
            .setEnchantGlint(true)
            .build();
    }
}

// Usage
ItemStack excalibur = WeaponFactory.createSword("Excalibur", 5);
ItemStack artemis = WeaponFactory.createBow("Artemis", 5);
```

### Configuration-Based Items

```java
public class ConfigurableItem {

    public static ItemStack fromConfig(ConfigurationSection config) {
        Material material = Material.valueOf(config.getString("material", "STONE"));

        ItemBuilder builder = new ItemBuilder(material)
            .setAmount(config.getInt("amount", 1));

        // Name
        if (config.contains("name")) {
            builder.setName(Component.text(config.getString("name")));
        }

        // Lore
        if (config.contains("lore")) {
            List<Component> lore = config.getStringList("lore").stream()
                .map(line -> Component.text(line))
                .collect(Collectors.toList());
            builder.setLore(lore);
        }

        // Enchantments
        if (config.contains("enchantments")) {
            ConfigurationSection enchants = config.getConfigurationSection("enchantments");
            for (String key : enchants.getKeys(false)) {
                Enchantment enchant = Enchantment.getByName(key);
                int level = enchants.getInt(key);
                builder.addEnchant(enchant, level);
            }
        }

        // Custom model data
        if (config.contains("custom-model-data")) {
            builder.setCustomModelData(config.getInt("custom-model-data"));
        }

        // Unbreakable
        if (config.getBoolean("unbreakable", false)) {
            builder.setUnbreakable(true);
        }

        return builder.build();
    }
}

// config.yml
// custom-sword:
//   material: DIAMOND_SWORD
//   name: "Legendary Sword"
//   lore:
//     - "A powerful weapon"
//     - "Forged in dragon fire"
//   enchantments:
//     SHARPNESS: 5
//     UNBREAKING: 3
//   unbreakable: true
```

---

## Best Practices

### ✅ Do's

- **Use Adventure Components** for modern text formatting
- **Cache frequently used items** to avoid rebuilding
- **Add helpful lore** explaining item functionality
- **Hide irrelevant attributes** for cleaner tooltips
- **Use consistent color schemes** across your plugin
- **Add empty lines** in lore for better readability
- **Use descriptive names** that match your theme

### ❌ Don'ts

- **Don't create items in tight loops** without caching
- **Don't forget to hide attributes** when not needed
- **Don't use too many enchantments** (clutters tooltip)
- **Don't make lore too long** (25+ lines is excessive)
- **Don't hardcode all text** (use config files)
- **Don't ignore the builder pattern** (it's cleaner!)

---

### Clone for Multiple Uses

```java
// Create template once
ItemStack template = new ItemBuilder(Material.DIAMOND)
    .setName(Component.text("Diamond"))
    .build();

// Clone for each player
for (Player player : players) {
    ItemStack copy = template.clone();
    player.getInventory().addItem(copy);
}
```

---

## Next Steps

- 📦 **[Item Registry](Item-Registry)** — Register items with custom behaviors
- 🖼️ **[GUI](GUI)** — Use items in custom GUIs
- 🎒 **[Inventory](Inventory)** — Manage item storage
- ⚙️ **[Config](Config)** — Load items from config files
