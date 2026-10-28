# 🍳 Recipe Module (`dreamapi-recipe`)

The `recipe` module provides a comprehensive crafting engine for registering custom shaped, shapeless, furnace, and smithing recipes with conditional requirements (permissions, level, region) and UI preview integration.

---

## 📦 JitPack Coordinates

```kotlin
implementation("com.github.Dreamin-MC.DreamAPI:dreamapi-recipe:0.6.0")
```

---

## 📚 Specialized Deep Dives

- **[Recipe Builders Guide](Recipe-Builders)** — Comprehensive builder documentation for shaped, shapeless, furnace, and smithing recipes.
- **[Recipe Registry Guide](Recipe-Registry)** — Details on recipe discovery, tags, categories, and dynamic condition predicates.

---

## 🔨 Custom Recipe Builders

### 1. Shaped Recipe (`ShapedBuilder`)

```java
import fr.dreamin.dreamapi.api.recipe.builder.ShapedBuilder;
import fr.dreamin.dreamapi.api.item.ItemBuilder;
import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.inventory.ItemStack;

final ItemStack superPickaxe = new ItemBuilder(Material.NETHERITE_PICKAXE)
    .setName(Component.text("Super Pickaxe"))
    .build();

final var recipe = ShapedBuilder.of(new NamespacedKey("myplugin", "super_pickaxe"), superPickaxe)
    .shape("DDD", " S ", " S ")
    .ingredient('D', Material.DIAMOND_BLOCK)
    .ingredient('S', Material.NETHERITE_INGOT)
    .build();
```

### 2. Shapeless Recipe (`ShapelessBuilder`)

```java
import fr.dreamin.dreamapi.api.recipe.builder.ShapelessBuilder;

final var recipe = ShapelessBuilder.of(new NamespacedKey("myplugin", "magic_dust"), magicDust)
    .addIngredient(Material.GLOWSTONE_DUST)
    .addIngredient(Material.REDSTONE)
    .addIngredient(Material.SUGAR)
    .build();
```

### 3. Furnace & Smelting Recipe (`FurnaceBuilder`)

```java
import fr.dreamin.dreamapi.api.recipe.builder.FurnaceBuilder;

final var smelting = FurnaceBuilder.smelting(new NamespacedKey("myplugin", "steel_ingot"), steelIngot)
    .source(Material.IRON_BLOCK)
    .experience(2.5f)
    .cookingTime(200 /* 10 seconds */)
    .build();
```

---

## 🛡️ Recipe Conditions

Enforce custom validation predicates before allowing crafting:

```java
recipe.addCondition((player, inventory) -> {
    if (!player.hasPermission("crafting.expert")) {
        player.sendMessage(Component.text("You require Expert Crafting rank to forge this item."));
        return false;
    }
    return true;
});
```

---

## 🗄️ `RecipeRegistryService` & `RecipeCategoryRegistryService`

The recipe services register custom recipes with Bukkit's recipe manager upon plugin activation:

```java
import fr.dreamin.dreamapi.api.recipe.service.RecipeRegistryService;
import fr.dreamin.dreamapi.plugin.DreamPlugin;

final var registry = DreamPlugin.getService(RecipeRegistryService.class);
registry.register(recipe);
```

### `RecipeViewerService`
Exposes contracts for opening an in-game GUI showing the required ingredients, shape, and conditions for a specific custom recipe.
