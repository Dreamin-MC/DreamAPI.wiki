# 🍳 Recipe Builders

Create custom crafting recipes with powerful builder classes.

---

## Overview

The **Recipe Builder** system provides fluent builders for creating custom recipes:
- **Shaped Recipes** — Grid-based patterns (like crafting tables)
- **Shapeless Recipes** — Order-independent ingredients
- **Furnace Recipes** — Smelting, blasting, smoking, campfire
- **Smithing Recipes** — Smithing table upgrades

All recipes support conditions, tags, and custom result items.

---

## Table of Contents

- [ShapedBuilder](#shapedbuilder)
- [ShapelessBuilder](#shapelessbuilder)
- [FurnaceBuilder](#furnacebuilder)
- [SmithingBuilder](#smithingbuilder)
- [Recipe Conditions](#recipe-conditions)
- [Recipe Tags](#recipe-tags)
- [Advanced Examples](#advanced-examples)
- [Best Practices](#best-practices)

---

## ShapedBuilder

Create recipes with specific patterns, like vanilla crafting recipes.

### Basic Shaped Recipe

```java
import fr.dreamin.dreamapi.core.recipe.builder.ShapedBuilder;
import fr.dreamin.dreamapi.api.recipe.RecipeTag;
import net.kyori.adventure.text.Component;

CustomRecipe recipe = ShapedBuilder.builder("custom_sword")
  .shape("D", "D", "S")
  .ingredient('D', Material.DIAMOND)
  .ingredient('S', Material.STICK)
  .result(new ItemStack(Material.DIAMOND_SWORD))
  .tag(RecipeTag.SHAPED)
  .build();

recipeRegistry.registerRecipe(recipe);
```

### Complex Pattern

```java
CustomRecipe recipe = ShapedBuilder.builder("custom_chestplate")
  .shape(
    "D D",
    "DDD",
    "DDD"
  )
  .ingredient('D', Material.DIAMOND)
  .result(new ItemStack(Material.DIAMOND_CHESTPLATE))
  .tag(RecipeTag.SHAPED)
  .build();
```

### Using Custom Items

```java
// With ItemDefinition
ItemDefinition magicIngot = ItemDefinition.builder()
  .id("magic_ingot")
  .item(new ItemBuilder(Material.IRON_INGOT)
    .setName(Component.text("Magic Ingot", NamedTextColor.AQUA))
    .build())
  .build();

CustomRecipe recipe = ShapedBuilder.builder("magic_sword")
  .shape("M", "M", "S")
  .ingredient('M', magicIngot)  // Uses ItemDefinition
  .ingredient('S', Material.STICK)
  .result(new ItemBuilder(Material.DIAMOND_SWORD)
    .setName(Component.text("Magic Sword", NamedTextColor.GOLD))
    .build())
  .tag(RecipeTag.SHAPED)
  .build();
```

### Pattern Syntax

```java
// Symbols can be any character
.shape(
  "AAA",
  "ABA",
  "AAA"
)
.ingredient('A', Material.DIAMOND)
.ingredient('B', Material.EMERALD)

// Space = empty slot
.shape(
  "A A",
  " B ",
  "A A"
)

// Single row
.shape("ABC")

// Vertical
.shape("A", "B", "C")
```

---

## ShapelessBuilder

Create recipes where ingredient order doesn't matter.

### Basic Shapeless Recipe

```java
import fr.dreamin.dreamapi.core.recipe.builder.ShapelessBuilder;

CustomRecipe recipe = ShapelessBuilder.builder("mixed_potion")
  .add(Material.POTION)
  .add(Material.GLOWSTONE_DUST)
  .add(Material.REDSTONE)
  .result(new ItemStack(Material.SPLASH_POTION))
  .tag(RecipeTag.SHAPELESS)
  .build();

recipeRegistry.registerRecipe(recipe);
```

### Multiple of Same Ingredient

```java
CustomRecipe recipe = ShapelessBuilder.builder("diamond_block")
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .add(Material.DIAMOND)
  .result(new ItemStack(Material.DIAMOND_BLOCK))
  .tag(RecipeTag.SHAPELESS)
  .build();
```

### With Custom Items

```java
CustomRecipe recipe = ShapelessBuilder.builder("magic_dust")
  .add(Material.GLOWSTONE_DUST)
  .add(Material.REDSTONE)
  .add(customMagicItem)  // ItemDefinition
  .result(new ItemBuilder(Material.SUGAR)
    .setName(Component.text("Magic Dust", NamedTextColor.LIGHT_PURPLE))
    .build())
  .tag(RecipeTag.SHAPELESS)
  .build();
```

---

## FurnaceBuilder

Create smelting recipes for furnaces, blast furnaces, smokers, and campfires.

### Basic Furnace Recipe

```java
import fr.dreamin.dreamapi.core.recipe.builder.FurnaceBuilder;

CustomRecipe recipe = FurnaceBuilder.builder("cooked_mutton")
  .input(Material.MUTTON)
  .result(new ItemStack(Material.COOKED_MUTTON))
  .experience(0.35f)
  .cookTime(200)  // 200 ticks = 10 seconds
  .tag(RecipeTag.FURNACE)
  .build();

recipeRegistry.registerRecipe(recipe);
```

### Custom Result Item

```java
CustomRecipe recipe = FurnaceBuilder.builder("refined_gold")
  .input(Material.GOLD_INGOT)
  .result(new ItemBuilder(Material.GOLD_INGOT)
    .setName(Component.text("Refined Gold", NamedTextColor.GOLD))
    .setEnchantGlint(true)
    .build())
  .experience(1.0f)
  .cookTime(400)  // 20 seconds
  .tag(RecipeTag.FURNACE)
  .build();
```

### Fast Smelting

```java
CustomRecipe recipe = FurnaceBuilder.builder("quick_iron")
  .input(Material.RAW_IRON)
  .result(new ItemStack(Material.IRON_INGOT))
  .experience(0.7f)
  .cookTime(50)  // 2.5 seconds (very fast!)
  .tag(RecipeTag.FURNACE)
  .build();
```

---

## SmithingBuilder

Create smithing table upgrade recipes.

### Basic Smithing Recipe

```java
import fr.dreamin.dreamapi.core.recipe.builder.SmithingBuilder;

CustomRecipe recipe = SmithingBuilder.builder("netherite_upgrade")
  .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
  .base(Material.DIAMOND_SWORD)
  .addition(Material.NETHERITE_INGOT)
  .result(new ItemStack(Material.NETHERITE_SWORD))
  .tag(RecipeTag.SMITHING)
  .build();

recipeRegistry.registerRecipe(recipe);
```

### Custom Upgrade

```java
CustomRecipe recipe = SmithingBuilder.builder("enchanted_upgrade")
  .template(Material.COAST_ARMOR_TRIM_SMITHING_TEMPLATE)
  .base(Material.IRON_CHESTPLATE)
  .addition(Material.DIAMOND)
  .result(new ItemBuilder(Material.DIAMOND_CHESTPLATE)
    .setName(Component.text("Enchanted Chestplate", NamedTextColor.AQUA))
    .addEnchant(Enchantment.PROTECTION, 4)
    .build())
  .tag(RecipeTag.SMITHING)
  .build();
```

### Using Custom Items

```java
ItemDefinition magicCore = ItemDefinition.builder()
  .id("magic_core")
  .item(new ItemBuilder(Material.NETHER_STAR)
    .setName(Component.text("Magic Core", NamedTextColor.LIGHT_PURPLE))
    .build())
  .build();

CustomRecipe recipe = SmithingBuilder.builder("magic_tool_upgrade")
  .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
  .base(Material.DIAMOND_PICKAXE)
  .addition(magicCore)  // Custom ItemDefinition
  .result(new ItemBuilder(Material.NETHERITE_PICKAXE)
    .setName(Component.text("Magic Pickaxe", NamedTextColor.GOLD))
    .addEnchant(Enchantment.EFFICIENCY, 5)
    .addEnchant(Enchantment.FORTUNE, 3)
    .build())
  .tag(RecipeTag.SMITHING)
  .build();
```

---

## Recipe Conditions

Add conditions to control when recipes can be crafted.

### Permission Condition

```java
import fr.dreamin.dreamapi.api.recipe.condition.RecipeConditionResult;

CustomRecipe recipe = ShapedBuilder.builder("admin_item")
  .shape("DDD", "DED", "DDD")
  .ingredient('D', Material.DIAMOND)
  .ingredient('E', Material.EMERALD)
  .result(specialItem)
  .condition(ctx -> {
    if (ctx.player().hasPermission("recipes.admin")) {
      return RecipeConditionResult.allow();
    } else {
      return RecipeConditionResult.deny();
    }
  })
  .build();
```

### Level Requirement

```java
CustomRecipe recipe = ShapedBuilder.builder("high_level_item")
  .shape("GGG", "GDG", "GGG")
  .ingredient('G', Material.GOLD_INGOT)
  .ingredient('D', Material.DIAMOND)
  .result(advancedItem)
  .condition(ctx -> {
    if (ctx.player().getLevel() >= 30) {
      return RecipeConditionResult.allow();
    } else {
      ctx.player().sendMessage(
        Component.text("Requires level 30+", NamedTextColor.RED)
      );
      return RecipeConditionResult.deny();
    }
  })
  .build();
```

### Crafting Type Restriction

```java
import fr.dreamin.dreamapi.api.recipe.RecipeCraftingType;

CustomRecipe recipe = ShapedBuilder.builder("workbench_only")
  .shape("A", "B", "C")
  .ingredient('A', Material.DIAMOND)
  .ingredient('B', Material.EMERALD)
  .ingredient('C', Material.GOLD_INGOT)
  .result(specialItem)
  .condition(ctx -> {
    if (ctx.craftingType() == RecipeCraftingType.CRAFTING_TABLE) {
      return RecipeConditionResult.allow();
    } else {
      return RecipeConditionResult.deny();
    }
  })
  .build();
```

### World-Based Condition

```java
CustomRecipe recipe = ShapelessBuilder.builder("nether_recipe")
  .add(Material.NETHERRACK)
  .add(Material.BLAZE_ROD)
  .result(netherItem)
  .condition(ctx -> {
    if (ctx.player().getWorld().getEnvironment() == World.Environment.NETHER) {
      return RecipeConditionResult.allow();
    } else {
      ctx.player().sendMessage(
        Component.text("Can only be crafted in the Nether!", NamedTextColor.RED)
      );
      return RecipeConditionResult.deny();
    }
  })
  .build();
```

### Time-Based Condition

```java
CustomRecipe recipe = ShapedBuilder.builder("night_recipe")
  .shape("AB", "BA")
  .ingredient('A', Material.ENDER_PEARL)
  .ingredient('B', Material.PHANTOM_MEMBRANE)
  .result(nightItem)
  .condition(ctx -> {
    long time = ctx.player().getWorld().getTime();
    boolean isNight = time >= 13000 && time <= 23000;

    if (isNight) {
      return RecipeConditionResult.allow();
    } else {
      ctx.player().sendMessage(
        Component.text("Can only be crafted at night!", NamedTextColor.DARK_PURPLE)
      );
      return RecipeConditionResult.deny();
    }
  })
  .build();
```

### Multiple Conditions

```java
CustomRecipe recipe = ShapedBuilder.builder("complex_recipe")
  .shape("DDD", "DED", "DDD")
  .ingredient('D', Material.DIAMOND)
  .ingredient('E', Material.EMERALD)
  .result(rareItem)
  .condition(ctx -> {
    Player player = ctx.player();

    // Check permission
    if (!player.hasPermission("recipes.rare")) {
      player.sendMessage(
        Component.text("No permission!", NamedTextColor.RED)
      );
      return RecipeConditionResult.deny();
    }

    // Check level
    if (player.getLevel() < 50) {
      player.sendMessage(
        Component.text("Requires level 50!", NamedTextColor.RED)
      );
      return RecipeConditionResult.deny();
    }

    // Check world
    if (!player.getWorld().getName().equals("world_the_end")) {
      player.sendMessage(
        Component.text("Can only be crafted in The End!", NamedTextColor.RED)
      );
      return RecipeConditionResult.deny();
    }

    return RecipeConditionResult.allow();
  })
  .build();
```

---

## Recipe Tags

Organize recipes with tags for easy filtering and management.

### Built-in Tags

```java
import fr.dreamin.dreamapi.api.recipe.RecipeTag;

// Use predefined tags
.tag(RecipeTag.SHAPED)
.tag(RecipeTag.SHAPELESS)
.tag(RecipeTag.FURNACE)
.tag(RecipeTag.SMITHING)
```

### Custom Tags

```java
// Create custom tags
.tag("weapons")
.tag("armor")
.tag("tools")
.tag("consumables")

// Namespaced tags
.tag("myplugin", "legendary")
.tag("myplugin", "rare")
```

### Multiple Tags

```java
CustomRecipe recipe = ShapedBuilder.builder("legendary_sword")
  .shape("D", "D", "S")
  .ingredient('D', Material.DIAMOND)
  .ingredient('S', Material.STICK)
  .result(legendarySword)
  .tag(RecipeTag.SHAPED)
  .tag("weapons")
  .tag("legendary")
  .tag("myplugin", "special")
  .build();
```

### Query by Tag

```java
RecipeRegistryService registry = getService(RecipeRegistryService.class);

// Get all recipes with a tag
List<CustomRecipe> weapons = registry.getRecipesByTag(RecipeTag.of("weapons"));
List<CustomRecipe> shaped = registry.getRecipesByTag(RecipeTag.SHAPED);
```

---

## Advanced Examples

### Progressive Crafting System

```java
public class ProgressiveRecipes {

  public static void register(RecipeRegistryService registry) {
    // Tier 1: Basic
    registry.registerRecipe(ShapedBuilder.builder("basic_sword")
      .shape("I", "I", "S")
      .ingredient('I', Material.IRON_INGOT)
      .ingredient('S', Material.STICK)
      .result(new ItemBuilder(Material.IRON_SWORD)
        .setName(Component.text("Basic Sword", NamedTextColor.WHITE))
        .build())
      .tag("weapons")
      .tag("tier_1")
      .build());

    // Tier 2: Intermediate (requires tier 1)
    registry.registerRecipe(ShapedBuilder.builder("improved_sword")
      .shape("D", "B", "S")
      .ingredient('D', Material.DIAMOND)
      .ingredient('B', getRegisteredItem("basic_sword"))
      .ingredient('S', Material.STICK)
      .result(new ItemBuilder(Material.DIAMOND_SWORD)
        .setName(Component.text("Improved Sword", NamedTextColor.AQUA))
        .build())
      .condition(ctx -> {
        if (hasUnlocked(ctx.player(), "tier_1")) {
          return RecipeConditionResult.allow();
        } else {
          ctx.player().sendMessage(
            Component.text("Unlock tier 1 first!", NamedTextColor.RED)
          );
          return RecipeConditionResult.deny();
        }
      })
      .tag("weapons")
      .tag("tier_2")
      .build());
  }
}
```

### Consumable Recipes

```java
public class ConsumableRecipes {

  public static void registerPotions(RecipeRegistryService registry) {
    // Health Potion
    registry.registerRecipe(ShapelessBuilder.builder("health_potion")
      .add(Material.POTION)
      .add(Material.GLISTERING_MELON_SLICE)
      .add(Material.GOLDEN_APPLE)
      .result(new ItemBuilder(Material.POTION)
        .setName(Component.text("Health Potion", NamedTextColor.RED))
        .setLore(
          Component.empty(),
          Component.text("Restores 10 hearts", NamedTextColor.GRAY)
        )
        .build())
      .tag("consumables")
      .tag("potions")
      .build());

    // Mana Potion
    registry.registerRecipe(ShapelessBuilder.builder("mana_potion")
      .add(Material.POTION)
      .add(Material.LAPIS_LAZULI)
      .add(Material.PHANTOM_MEMBRANE)
      .result(new ItemBuilder(Material.POTION)
        .setName(Component.text("Mana Potion", NamedTextColor.BLUE))
        .setLore(
          Component.empty(),
          Component.text("Restores 50 mana", NamedTextColor.GRAY)
        )
        .build())
      .tag("consumables")
      .tag("potions")
      .build());
  }
}
```

### Tool Upgrade System

```java
public class ToolUpgrades {

  public static void registerUpgrades(RecipeRegistryService registry) {
    // Speed Upgrade
    registry.registerRecipe(SmithingBuilder.builder("speed_pickaxe")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_PICKAXE)
      .addition(Material.SUGAR)
      .result(new ItemBuilder(Material.DIAMOND_PICKAXE)
        .setName(Component.text("Speed Pickaxe", NamedTextColor.YELLOW))
        .addEnchant(Enchantment.EFFICIENCY, 5)
        .build())
      .tag("tools")
      .tag("upgrades")
      .build());

    // Fortune Upgrade
    registry.registerRecipe(SmithingBuilder.builder("fortune_pickaxe")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_PICKAXE)
      .addition(Material.EMERALD)
      .result(new ItemBuilder(Material.DIAMOND_PICKAXE)
        .setName(Component.text("Fortune Pickaxe", NamedTextColor.GREEN))
        .addEnchant(Enchantment.FORTUNE, 3)
        .build())
      .tag("tools")
      .tag("upgrades")
      .build());
  }
}
```

---

## Best Practices

### ✅ Do's

- **Use unique recipe IDs** — `"myplugin_magic_sword"` not `"sword1"`
- **Add descriptive names** — Help players identify recipes
- **Use tags consistently** — Organize recipes by category
- **Add lore to results** — Explain what the item does
- **Cache ItemStacks** — Don't recreate on every craft
- **Test conditions** — Ensure they work as expected
- **Use Components** — Always use `Component.text()` for messages
- **Use 2-space indentation** — Keep code consistent

### ❌ Don'ts

- **Don't use generic IDs** — Avoid conflicts
- **Don't forget to register** — Call `registerRecipe()`
- **Don't use legacy color codes** — Use `Component.text()` and `NamedTextColor`
- **Don't use `player.sendMessage("§cText")`** — Use Components
- **Don't create without conditions** — Consider balance
- **Don't ignore return values** — Always return proper `RecipeConditionResult`

---

## Next Steps

- 📦 **[Recipe Registry](Recipe-Registry)** — Manage and query recipes
- 🔧 **[Item Builders](Item-Builders)** — Create custom result items
- 📦 **[Item Registry](Item-Registry)** — Use custom items in recipes
- 🖼️ **[GUI API](GUI-API)** — Display recipes in custom GUIs
