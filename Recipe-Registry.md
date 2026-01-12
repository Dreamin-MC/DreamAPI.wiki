# 📦 Recipe Registry

Manage, query, and organize custom recipes with the Recipe Registry Service.

---

## Overview

The **RecipeRegistryService** provides centralized management for all custom recipes:
- Register and unregister recipes
- Query recipes by ID or tag
- Built-in GUI for recipe browsing
- Storage and persistence support
- Category organization
- **Auto-registration with @DreamRecipe**

---

## Table of Contents

- [Getting Started](#getting-started)
- [Auto-Registration with @DreamRecipe](#auto-registration-with-dreamrecipe)
- [Manual Registration](#manual-registration)
- [Querying Recipes](#querying-recipes)
- [Recipe Categories](#recipe-categories)
- [Recipe Viewer GUI](#recipe-viewer-gui)
- [Storage System](#storage-system)
- [Complete Plugin Example](#complete-plugin-example)
- [Best Practices](#best-practices)

---

## Getting Started

### Accessing the Service

```java
import fr.dreamin.dreamapi.api.recipe.service.RecipeRegistryService;

public class MyPlugin extends DreamPlugin {

  private RecipeRegistryService recipeRegistry;

  @Override
  public void onDreamEnable() {
    recipeRegistry = getService(RecipeRegistryService.class);

    // Recipes with @DreamRecipe are auto-registered
    // Manual registration can also be done here
  }
}
```

---

## Auto-Registration with @DreamRecipe

The **@DreamRecipe** annotation automatically scans and registers recipes at startup.

### Method-Level Registration

Annotate individual methods that return `CustomRecipe`:

```java
import fr.dreamin.dreamapi.api.recipe.annotation.DreamRecipe;

public class WeaponRecipes {

  @DreamRecipe
  public CustomRecipe magicSword() {
    return ShapedBuilder.builder("magic_sword")
      .shape("D", "D", "S")
      .ingredient('D', Material.DIAMOND)
      .ingredient('S', Material.STICK)
      .result(new ItemBuilder(Material.DIAMOND_SWORD)
        .setName(Component.text("Magic Sword", NamedTextColor.AQUA))
        .addEnchant(Enchantment.SHARPNESS, 5)
        .build())
      .tag(RecipeTag.SHAPED)
      .tag("weapons")
      .build();
  }

  @DreamRecipe
  public CustomRecipe powerBow() {
    return ShapedBuilder.builder("power_bow")
      .shape(" DS", "D S", " DS")
      .ingredient('D', Material.DIAMOND)
      .ingredient('S', Material.STRING)
      .result(new ItemBuilder(Material.BOW)
        .setName(Component.text("Power Bow", NamedTextColor.GREEN))
        .addEnchant(Enchantment.POWER, 5)
        .build())
      .tag(RecipeTag.SHAPED)
      .tag("weapons")
      .build();
  }
}
```

### Class-Level Registration

Annotate the entire class to register all methods:

```java
@DreamRecipe
public class ArmorRecipes {

  // All methods are automatically registered
  public CustomRecipe enchantedHelmet() {
    return SmithingBuilder.builder("enchanted_helmet")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_HELMET)
      .addition(Material.ENCHANTED_BOOK)
      .result(new ItemBuilder(Material.DIAMOND_HELMET)
        .setName(Component.text("Enchanted Helmet", NamedTextColor.GOLD))
        .addEnchant(Enchantment.PROTECTION, 4)
        .build())
      .tag(RecipeTag.SMITHING)
      .tag("armor")
      .build();
  }

  public CustomRecipe enchantedChestplate() {
    return SmithingBuilder.builder("enchanted_chestplate")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_CHESTPLATE)
      .addition(Material.ENCHANTED_BOOK)
      .result(new ItemBuilder(Material.DIAMOND_CHESTPLATE)
        .setName(Component.text("Enchanted Chestplate", NamedTextColor.GOLD))
        .addEnchant(Enchantment.PROTECTION, 4)
        .build())
      .tag(RecipeTag.SMITHING)
      .tag("armor")
      .build();
  }

  // All other armor pieces...
}
```

### Organized Recipe Classes

```java
// Weapons
@DreamRecipe
public class WeaponRecipes {

  public CustomRecipe magicSword() { /* ... */ }
  public CustomRecipe powerBow() { /* ... */ }
  public CustomRecipe lightningTrident() { /* ... */ }
}

// Armor
@DreamRecipe
public class ArmorRecipes {

  public CustomRecipe enchantedHelmet() { /* ... */ }
  public CustomRecipe enchantedChestplate() { /* ... */ }
  public CustomRecipe enchantedLeggings() { /* ... */ }
  public CustomRecipe enchantedBoots() { /* ... */ }
}

// Tools
@DreamRecipe
public class ToolRecipes {

  public CustomRecipe efficiencyPickaxe() { /* ... */ }
  public CustomRecipe fortunePickaxe() { /* ... */ }
  public CustomRecipe hasteAxe() { /* ... */ }
}

// Consumables
@DreamRecipe
public class ConsumableRecipes {

  public CustomRecipe healthPotion() { /* ... */ }
  public CustomRecipe manaPotion() { /* ... */ }
  public CustomRecipe speedPotion() { /* ... */ }
}
```

### With Dependency Injection

Use constructor injection for services:

```java
@Inject
@DreamRecipe
public class AdvancedRecipes {

  private final ItemRegistryService itemRegistry;
  private final ConfigService config;

  // Constructor injection
  public AdvancedRecipes(ItemRegistryService itemRegistry, ConfigService config) {
    this.itemRegistry = itemRegistry;
    this.config = config;
  }

  public CustomRecipe customItemRecipe() {
    ItemDefinition magicGem = itemRegistry.getItem("magic_gem");

    return ShapedBuilder.builder("legendary_sword")
      .shape("G", "G", "S")
      .ingredient('G', magicGem)  // Use registered custom item
      .ingredient('S', Material.STICK)
      .result(new ItemBuilder(Material.NETHERITE_SWORD)
        .setName(Component.text("Legendary Sword", NamedTextColor.LIGHT_PURPLE))
        .build())
      .tag(RecipeTag.SHAPED)
      .tag("legendary")
      .build();
  }
}
```

### How Auto-Registration Works

1. **Plugin Startup** — DreamAPI scans all classes in your plugin
2. **Annotation Detection** — Finds classes/methods with `@DreamRecipe`
3. **Instance Creation** — Creates instances with dependency injection
4. **Method Invocation** — Calls methods and gets `CustomRecipe` objects
5. **Registration** — Automatically registers recipes to the service

**Console Output:**
```
[DreamRecipe] Loaded 42 recipes (0 failed) in 15ms
```

---

## Manual Registration

You can also register recipes manually if you prefer.

### Register Single Recipe

```java
CustomRecipe recipe = ShapedBuilder.builder("magic_sword")
  .shape("D", "D", "S")
  .ingredient('D', Material.DIAMOND)
  .ingredient('S', Material.STICK)
  .result(magicSword)
  .tag(RecipeTag.SHAPED)
  .build();

recipeRegistry.registerRecipe(recipe);
```

### Register Multiple Recipes

```java
private void registerAll() {
  List.of(
    createSwordRecipe(),
    createArmorRecipe(),
    createToolRecipe(),
    createPotionRecipe()
  ).forEach(recipeRegistry::registerRecipe);
}
```

### Unregister Recipe

```java
boolean success = recipeRegistry.unregisterRecipe("magic_sword");

if (success) {
  getLogger().info("Recipe unregistered!");
} else {
  getLogger().warning("Recipe not found!");
}
```

---

## Querying Recipes

### Get Recipe by ID

```java
CustomRecipe recipe = recipeRegistry.getRecipe("magic_sword");

if (recipe != null) {
  ItemStack result = recipe.result();
  player.sendMessage(
    Component.text("Found recipe for: ")
      .append(result.displayName())
  );
} else {
  player.sendMessage(
    Component.text("Recipe not found!", NamedTextColor.RED)
  );
}
```

### Get All Recipes

```java
Collection<CustomRecipe> allRecipes = recipeRegistry.getAllRecipes();

player.sendMessage(
  Component.text("Total recipes: " + allRecipes.size(), NamedTextColor.GREEN)
);

for (CustomRecipe recipe : allRecipes) {
  player.sendMessage(
    Component.text("- " + recipe.key(), NamedTextColor.GRAY)
  );
}
```

### Get Recipes by Tag

```java
import fr.dreamin.dreamapi.api.recipe.RecipeTag;

// Get all weapon recipes
List<CustomRecipe> weapons = recipeRegistry.getRecipesByTag(
  RecipeTag.of("weapons")
);

// Get all shaped recipes
List<CustomRecipe> shaped = recipeRegistry.getRecipesByTag(
  RecipeTag.SHAPED
);

// Get all legendary items
List<CustomRecipe> legendary = recipeRegistry.getRecipesByTag(
  RecipeTag.of("myplugin", "legendary")
);
```

### Filter Recipes

```java
Collection<CustomRecipe> allRecipes = recipeRegistry.getAllRecipes();

// Filter by result material
List<CustomRecipe> swordRecipes = allRecipes.stream()
  .filter(recipe -> recipe.result().getType() == Material.DIAMOND_SWORD)
  .toList();

// Filter by custom condition
List<CustomRecipe> highLevelRecipes = allRecipes.stream()
  .filter(recipe -> requiresHighLevel(recipe))
  .toList();
```

---

## Recipe Categories

Organize recipes into categories for better navigation.

### Built-in Categories

```java
import fr.dreamin.dreamapi.api.recipe.RecipeCategory;

// Categories are automatically determined by RecipeType:
// - SHAPED → Crafting Table
// - SHAPELESS → Crafting Table  
// - FURNACE → Furnace/Blast Furnace/Smoker
// - SMITHING → Smithing Table
```

### Register Category Service

```java
import fr.dreamin.dreamapi.api.recipe.service.RecipeCategoryRegistryService;

RecipeCategoryRegistryService categoryRegistry = 
  getService(RecipeCategoryRegistryService.class);

// Categories are automatically populated from registered recipes
```

### Query by Category

```java
// Get all crafting recipes
List<CustomRecipe> craftingRecipes = recipeRegistry.getAllRecipes().stream()
  .filter(r -> r.type() == RecipeType.SHAPED || r.type() == RecipeType.SHAPELESS)
  .toList();

// Get all furnace recipes
List<CustomRecipe> furnaceRecipes = recipeRegistry.getAllRecipes().stream()
  .filter(r -> r.type() == RecipeType.FURNACE)
  .toList();
```

---

## Recipe Viewer GUI

Built-in GUI for browsing recipes.

### Open Recipe Browser

```java
import fr.dreamin.dreamapi.core.recipe.ui.RecipeCategoryGUI;

// Open the main recipe category browser
new RecipeCategoryGUI().open(player);
```

### Command Example

```java
import fr.dreamin.dreamapi.api.cmd.DreamCmd;
import cloud.commandframework.annotations.CommandMethod;
import cloud.commandframework.annotations.CommandDescription;

@DreamCmd
public class RecipeCommand {

  @CommandMethod("recipes")
  @CommandDescription("Open the recipe browser")
  private void openRecipes(Player player) {
    new RecipeCategoryGUI().open(player);
  }

  @CommandMethod("recipe <id>")
  @CommandDescription("View a specific recipe")
  private void viewRecipe(
    Player player,
    @Argument("id") String recipeId
  ) {
    RecipeRegistryService registry = getService(RecipeRegistryService.class);
    CustomRecipe recipe = registry.getRecipe(recipeId);

    if (recipe == null) {
      player.sendMessage(
        Component.text("Recipe not found: " + recipeId, NamedTextColor.RED)
      );
      return;
    }

    // Show recipe details
    player.sendMessage(
      Component.text("Recipe: " + recipe.key(), NamedTextColor.GOLD)
    );
    player.sendMessage(
      Component.text("Result: ")
        .append(recipe.result().displayName())
    );
  }
}
```

---

## Complete Plugin Example

```java
public class RecipePlugin extends DreamPlugin {

  @Override
  public void onDreamEnable() {
    RecipeRegistryService registry = getService(RecipeRegistryService.class);

    // @DreamRecipe classes are auto-registered
    // No need to manually register if using annotations

    getLogger().info("Registered " + 
      registry.getAllRecipes().size() + " recipes");
  }
}

// Auto-registered weapon recipes
@DreamRecipe
public class WeaponRecipes {

  public CustomRecipe magicSword() {
    return ShapedBuilder.builder("magic_sword")
      .shape("M", "M", "S")
      .ingredient('M', Material.DIAMOND)
      .ingredient('S', Material.STICK)
      .result(new ItemBuilder(Material.DIAMOND_SWORD)
        .setName(Component.text("Magic Sword", NamedTextColor.AQUA))
        .addEnchant(Enchantment.SHARPNESS, 5)
        .setEnchantGlint(true)
        .build())
      .tag(RecipeTag.SHAPED)
      .tag("weapons")
      .tag("legendary")
      .condition(ctx -> {
        if (ctx.player().hasPermission("recipes.legendary")) {
          return RecipeConditionResult.allow();
        } else {
          ctx.player().sendMessage(
            Component.text("No permission!", NamedTextColor.RED)
          );
          return RecipeConditionResult.deny();
        }
      })
      .build();
  }

  public CustomRecipe powerBow() {
    return ShapedBuilder.builder("power_bow")
      .shape(" DS", "D S", " DS")
      .ingredient('D', Material.DIAMOND)
      .ingredient('S', Material.STRING)
      .result(new ItemBuilder(Material.BOW)
        .setName(Component.text("Power Bow", NamedTextColor.GREEN))
        .addEnchant(Enchantment.POWER, 5)
        .addEnchant(Enchantment.INFINITY, 1)
        .build())
      .tag(RecipeTag.SHAPED)
      .tag("weapons")
      .build();
  }
}

// Auto-registered armor recipes
@DreamRecipe
public class ArmorRecipes {

  public CustomRecipe enchantedHelmet() {
    return SmithingBuilder.builder("enchanted_helmet")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_HELMET)
      .addition(Material.ENCHANTED_BOOK)
      .result(new ItemBuilder(Material.DIAMOND_HELMET)
        .setName(Component.text("Enchanted Helmet"))
        .addEnchant(Enchantment.PROTECTION, 4)
        .addEnchant(Enchantment.UNBREAKING, 3)
        .build())
      .tag(RecipeTag.SMITHING)
      .tag("armor")
      .build();
  }

  public CustomRecipe enchantedChestplate() {
    return SmithingBuilder.builder("enchanted_chestplate")
      .template(Material.NETHERITE_UPGRADE_SMITHING_TEMPLATE)
      .base(Material.DIAMOND_CHESTPLATE)
      .addition(Material.ENCHANTED_BOOK)
      .result(new ItemBuilder(Material.DIAMOND_CHESTPLATE)
        .setName(Component.text("Enchanted Chestplate"))
        .addEnchant(Enchantment.PROTECTION, 4)
        .addEnchant(Enchantment.UNBREAKING, 3)
        .build())
      .tag(RecipeTag.SMITHING)
      .tag("armor")
      .build();
  }
}

// Commands
@DreamCmd
public class RecipeCommands {

  private final RecipeRegistryService registry;

  public RecipeCommands(RecipeRegistryService registry) {
    this.registry = registry;
  }

  @CommandMethod("recipes")
  @CommandDescription("Open recipe browser")
  private void openBrowser(Player player) {
    new RecipeCategoryGUI().open(player);
  }

  @CommandMethod("recipes list")
  @CommandDescription("List all recipes")
  private void listRecipes(Player player) {
    Collection<CustomRecipe> recipes = registry.getAllRecipes();

    player.sendMessage(
      Component.text("=== Recipes (" + recipes.size() + ") ===", 
        NamedTextColor.GOLD)
    );

    for (CustomRecipe recipe : recipes) {
      player.sendMessage(
        Component.text("- " + recipe.key(), NamedTextColor.GRAY)
          .append(Component.text(" → ", NamedTextColor.DARK_GRAY))
          .append(recipe.result().displayName())
      );
    }
  }

  @CommandMethod("recipes reload")
  @CommandPermission("recipes.admin")
  @CommandDescription("Reload all recipes")
  private void reload(CommandSender sender) {
    registry.reload();
    sender.sendMessage(
      Component.text("Recipes reloaded!", NamedTextColor.GREEN)
    );
  }
}
```

---

## Best Practices

### ✅ Do's

- **Use @DreamRecipe** — Simplifies registration and organization
- **Organize by category** — Create separate classes (Weapons, Armor, Tools, etc.)
- **Use unique IDs** — Prefix with plugin name: `"myplugin_magic_sword"`
- **Add descriptive tags** — Makes querying easier
- **Use dependency injection** — Access services in recipe classes
- **Use Components** — Always use `Component.text()` for messages
- **Document recipes** — Add comments explaining complex recipes

### ❌ Don'ts

- **Don't use generic IDs** — Avoid conflicts with other plugins
- **Don't manually register @DreamRecipe classes** — They're auto-registered
- **Don't forget return type** — Methods must return `CustomRecipe`
- **Don't ignore null checks** — Always validate `getRecipe()` results
- **Don't use legacy color codes** — Use `Component.text()` and `NamedTextColor`
- **Don't mix registration methods** — Choose auto or manual, not both
- **Don't skip error handling** — Check console for failed recipe loads

---

## Comparison: Auto vs Manual Registration

### Auto-Registration (@DreamRecipe)

**Advantages:**
- ✅ Clean and organized
- ✅ No boilerplate code
- ✅ Automatic scanning
- ✅ Dependency injection support
- ✅ Easy to maintain

**Best for:**
- Large recipe collections
- Multiple recipe categories
- Team projects

**Example:**
```java
@DreamRecipe
public class WeaponRecipes {
  public CustomRecipe magicSword() { /* ... */ }
  public CustomRecipe powerBow() { /* ... */ }
}
```

### Manual Registration

**Advantages:**
- ✅ Full control over timing
- ✅ Conditional registration
- ✅ Dynamic recipe creation
- ✅ Runtime modifications

**Best for:**
- Dynamic recipes
- Config-based recipes
- Conditional loading

**Example:**
```java
@Override
public void onDreamEnable() {
  if (config.getBoolean("enable_magic_recipes")) {
    registry.registerRecipe(createMagicSword());
  }
}
```

---

## Next Steps

- 🍳 **[Recipe Builders](Recipe-Builders)** — Create custom recipes
- 🔧 **[Item Builders](Item-Builders)** — Build result items
- 📦 **[Item Registry](Item-Registry)** — Use custom items in recipes
- 🖼️ **[GUI](GUI)** — Create recipe display GUIs
